# Full Stack Guide: React Native (Expo) + FastAPI + PostgreSQL on Digital Ocean

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Part 1 – PostgreSQL on Digital Ocean](#part-1--postgresql-on-digital-ocean)
3. [Part 2 – FastAPI Backend](#part-2--fastapi-backend)
4. [Part 3 – Deploying FastAPI to Digital Ocean](#part-3--deploying-fastapi-to-digital-ocean)
5. [Part 4 – React Native Expo App Setup](#part-4--react-native-expo-app-setup)
6. [Part 5 – API Service Layer in Expo](#part-5--api-service-layer-in-expo)
7. [Part 6 – Authentication (JWT)](#part-6--authentication-jwt)
8. [Part 7 – File Uploads](#part-7--file-uploads)
9. [Part 8 – Real-time with WebSockets](#part-8--real-time-with-websockets)
10. [Part 9 – Error Handling & Offline Support](#part-9--error-handling--offline-support)
11. [Part 10 – Environment Configuration & Security](#part-10--environment-configuration--security)
12. [Part 11 – Testing](#part-11--testing)
13. [Quick Reference Cheatsheet](#quick-reference-cheatsheet)

---

## Architecture Overview

```
┌─────────────────────────────┐
│   React Native Expo App     │
│  (iOS / Android / Web)      │
│                             │
│  axios / fetch → API Layer  │
└────────────┬────────────────┘
             │ HTTPS (REST / WebSocket)
             ▼
┌─────────────────────────────┐
│   FastAPI (Python)          │
│   Digital Ocean Droplet     │
│   or App Platform           │
│                             │
│  Pydantic • SQLAlchemy ORM  │
│  Alembic Migrations         │
│  JWT Auth • CORS            │
└────────────┬────────────────┘
             │ SSL connection (port 25060)
             ▼
┌─────────────────────────────┐
│   PostgreSQL                │
│   Digital Ocean Managed DB  │
│   (automated backups, SSL)  │
└─────────────────────────────┘
```

**Key decisions made in this guide:**
- **SQLAlchemy 2.x** async ORM with **asyncpg** driver
- **Alembic** for database migrations
- **JWT** (access + refresh tokens) for auth
- **Axios** on the Expo side with interceptor-based token refresh
- **Pydantic v2** for request/response validation

---

## Part 1 – PostgreSQL on Digital Ocean

### 1.1 Create a Managed Database

1. Log in to [cloud.digitalocean.com](https://cloud.digitalocean.com)
2. Go to **Databases → Create Database**
3. Choose **PostgreSQL** (latest stable, e.g. 16)
4. Pick a region closest to your app server
5. Choose a plan (Basic $15/mo is fine for starting out)
6. Name it, e.g. `myapp-db`

### 1.2 Configure Access

Once created, go to the **Settings** tab:

- Under **Trusted Sources**, add your Droplet (or App Platform) IP so only your server can connect
- Download the **CA Certificate** — you'll need this for SSL connections

### 1.3 Grab Connection Details

In the **Overview** tab, copy the connection string. It looks like:

```
postgresql://doadmin:<password>@myapp-db-do-user-xxxxx.db.ondigitalocean.com:25060/defaultdb?sslmode=require
```

Save these values:
```
DB_HOST=myapp-db-do-user-xxxxx.db.ondigitalocean.com
DB_PORT=25060
DB_NAME=defaultdb
DB_USER=doadmin
DB_PASSWORD=<your_password>
DB_SSLMODE=require
```

### 1.4 Create Your App Database & User (Recommended)

Connect via the DO console or psql:

```bash
psql "postgresql://doadmin:<password>@<host>:25060/defaultdb?sslmode=require"
```

```sql
-- Create a dedicated database
CREATE DATABASE myapp;

-- Create an app-specific user
CREATE USER myapp_user WITH PASSWORD 'strong_password_here';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE myapp TO myapp_user;

-- Connect to the new db and grant schema access
\c myapp
GRANT ALL ON SCHEMA public TO myapp_user;
```

---

## Part 2 – FastAPI Backend

### 2.1 Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app entry point
│   ├── config.py            # Settings (pydantic-settings)
│   ├── database.py          # Async SQLAlchemy engine & session
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py          # SQLAlchemy ORM models
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── user.py          # Pydantic request/response schemas
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py          # /auth endpoints
│   │   └── users.py         # /users endpoints
│   ├── services/
│   │   └── auth.py          # Business logic, JWT
│   └── dependencies.py      # FastAPI dependency injection
├── alembic/
│   ├── env.py
│   └── versions/
├── alembic.ini
├── requirements.txt
├── .env
└── Dockerfile
```

### 2.2 Dependencies

```txt
# requirements.txt
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy[asyncio]==2.0.35
asyncpg==0.29.0
alembic==1.13.3
pydantic==2.9.2
pydantic-settings==2.5.2
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.12
httpx==0.27.2
```

### 2.3 Configuration (`app/config.py`)

```python
from pydantic_settings import BaseSettings
from functools import lru_cache


class Settings(BaseSettings):
    # Database
    DB_HOST: str
    DB_PORT: int = 25060
    DB_NAME: str
    DB_USER: str
    DB_PASSWORD: str
    DB_SSLMODE: str = "require"

    # JWT
    SECRET_KEY: str              # openssl rand -hex 32
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 30

    # App
    APP_NAME: str = "MyApp API"
    DEBUG: bool = False
    ALLOWED_ORIGINS: list[str] = ["*"]

    @property
    def DATABASE_URL(self) -> str:
        return (
            f"postgresql+asyncpg://{self.DB_USER}:{self.DB_PASSWORD}"
            f"@{self.DB_HOST}:{self.DB_PORT}/{self.DB_NAME}"
            f"?ssl={self.DB_SSLMODE}"
        )

    class Config:
        env_file = ".env"


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### 2.4 Database Setup (`app/database.py`)

```python
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase

from app.config import get_settings

settings = get_settings()

# Create async engine
# pool_pre_ping=True handles dropped connections gracefully
engine = create_async_engine(
    settings.DATABASE_URL,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
    echo=settings.DEBUG,
)

AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


class Base(DeclarativeBase):
    pass


async def get_db() -> AsyncSession:
    """FastAPI dependency that provides a database session."""
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

### 2.5 Models (`app/models/user.py`)

```python
from datetime import datetime, timezone
from sqlalchemy import String, Boolean, DateTime, func
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    username: Mapped[str] = mapped_column(String(100), unique=True, index=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    is_verified: Mapped[bool] = mapped_column(Boolean, default=False)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )
```

### 2.6 Schemas (`app/schemas/user.py`)

```python
from datetime import datetime
from pydantic import BaseModel, EmailStr, Field


class UserCreate(BaseModel):
    email: EmailStr
    username: str = Field(min_length=3, max_length=50)
    password: str = Field(min_length=8)


class UserResponse(BaseModel):
    id: int
    email: str
    username: str
    is_active: bool
    created_at: datetime

    model_config = {"from_attributes": True}


class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"


class LoginRequest(BaseModel):
    email: EmailStr
    password: str


class RefreshRequest(BaseModel):
    refresh_token: str
```

### 2.7 Auth Service (`app/services/auth.py`)

```python
from datetime import datetime, timedelta, timezone
from typing import Optional

from jose import JWTError, jwt
from passlib.context import CryptContext
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.config import get_settings
from app.models.user import User

settings = get_settings()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)


def create_token(data: dict, expires_delta: timedelta) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + expires_delta
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)


def create_access_token(user_id: int) -> str:
    return create_token(
        {"sub": str(user_id), "type": "access"},
        timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES),
    )


def create_refresh_token(user_id: int) -> str:
    return create_token(
        {"sub": str(user_id), "type": "refresh"},
        timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS),
    )


def decode_token(token: str) -> Optional[dict]:
    try:
        return jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
    except JWTError:
        return None


async def get_user_by_email(db: AsyncSession, email: str) -> Optional[User]:
    result = await db.execute(select(User).where(User.email == email))
    return result.scalar_one_or_none()


async def get_user_by_id(db: AsyncSession, user_id: int) -> Optional[User]:
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()


async def create_user(db: AsyncSession, email: str, username: str, password: str) -> User:
    user = User(
        email=email,
        username=username,
        hashed_password=hash_password(password),
    )
    db.add(user)
    await db.flush()  # Get the ID without committing
    await db.refresh(user)
    return user
```

### 2.8 Dependencies (`app/dependencies.py`)

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.services.auth import decode_token, get_user_by_id

bearer_scheme = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    token = credentials.credentials
    payload = decode_token(token)

    if not payload or payload.get("type") != "access":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )

    user = await get_user_by_id(db, int(payload["sub"]))

    if not user or not user.is_active:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found or inactive",
        )

    return user
```

### 2.9 Auth Router (`app/routers/auth.py`)

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.user import LoginRequest, RefreshRequest, TokenResponse, UserCreate, UserResponse
from app.services import auth as auth_service

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/register", response_model=UserResponse, status_code=201)
async def register(payload: UserCreate, db: AsyncSession = Depends(get_db)):
    existing = await auth_service.get_user_by_email(db, payload.email)
    if existing:
        raise HTTPException(status_code=400, detail="Email already registered")

    user = await auth_service.create_user(db, payload.email, payload.username, payload.password)
    return user


@router.post("/login", response_model=TokenResponse)
async def login(payload: LoginRequest, db: AsyncSession = Depends(get_db)):
    user = await auth_service.get_user_by_email(db, payload.email)

    if not user or not auth_service.verify_password(payload.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="Invalid credentials")

    if not user.is_active:
        raise HTTPException(status_code=403, detail="Account is deactivated")

    return TokenResponse(
        access_token=auth_service.create_access_token(user.id),
        refresh_token=auth_service.create_refresh_token(user.id),
    )


@router.post("/refresh", response_model=TokenResponse)
async def refresh_tokens(payload: RefreshRequest, db: AsyncSession = Depends(get_db)):
    decoded = auth_service.decode_token(payload.refresh_token)

    if not decoded or decoded.get("type") != "refresh":
        raise HTTPException(status_code=401, detail="Invalid refresh token")

    user = await auth_service.get_user_by_id(db, int(decoded["sub"]))
    if not user or not user.is_active:
        raise HTTPException(status_code=401, detail="User not found")

    return TokenResponse(
        access_token=auth_service.create_access_token(user.id),
        refresh_token=auth_service.create_refresh_token(user.id),
    )
```

### 2.10 Main App (`app/main.py`)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import get_settings
from app.database import engine, Base
from app.routers import auth, users

settings = get_settings()


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: create tables (use Alembic in production)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    # Shutdown: dispose engine
    await engine.dispose()


app = FastAPI(
    title=settings.APP_NAME,
    lifespan=lifespan,
    docs_url="/docs" if settings.DEBUG else None,  # Hide docs in prod
)

# CORS — tighten origins in production
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth.router, prefix="/api/v1")
app.include_router(users.router, prefix="/api/v1")


@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

### 2.11 Alembic Setup

```bash
# Install and initialize
pip install alembic
alembic init alembic
```

Edit `alembic/env.py` to use your async engine:

```python
# alembic/env.py
import asyncio
from logging.config import fileConfig
from sqlalchemy.ext.asyncio import create_async_engine
from alembic import context
from app.config import get_settings
from app.database import Base

# Import all models so Alembic can detect them
from app.models import user  # noqa

settings = get_settings()
config = context.config
fileConfig(config.config_file_name)
target_metadata = Base.metadata


def run_migrations_online():
    connectable = create_async_engine(settings.DATABASE_URL)

    async def run_async_migrations():
        async with connectable.connect() as connection:
            await connection.run_sync(do_run_migrations)
        await connectable.dispose()

    def do_run_migrations(connection):
        context.configure(connection=connection, target_metadata=target_metadata)
        with context.begin_transaction():
            context.run_migrations()

    asyncio.run(run_async_migrations())


run_migrations_online()
```

```bash
# Generate first migration
alembic revision --autogenerate -m "initial tables"

# Apply migrations
alembic upgrade head
```

---

## Part 3 – Deploying FastAPI to Digital Ocean

### Option A: App Platform (Easier)

1. Push your code to GitHub
2. In DO Console → **App Platform → Create App**
3. Connect your GitHub repo
4. Set environment variables (see `.env` below)
5. Set the run command: `uvicorn app.main:app --host 0.0.0.0 --port 8080`
6. Add your Managed DB as an attached resource — DO auto-injects connection env vars

### Option B: Droplet + Nginx (More Control)

#### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

#### Nginx Configuration (`/etc/nginx/sites-available/myapp`)

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name api.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/api.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # For WebSockets
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

```bash
# SSL with Certbot
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d api.yourdomain.com
```

#### `.env` File (Backend)

```env
DB_HOST=your-db-host.db.ondigitalocean.com
DB_PORT=25060
DB_NAME=myapp
DB_USER=myapp_user
DB_PASSWORD=your_strong_password
DB_SSLMODE=require
SECRET_KEY=your_64_char_hex_secret
DEBUG=false
ALLOWED_ORIGINS=["https://yourapp.com"]
```

---

## Part 4 – React Native Expo App Setup

### 4.1 Initialize the Project

```bash
npx create-expo-app MyApp --template blank-typescript
cd MyApp
```

### 4.2 Install Core Dependencies

```bash
# Navigation
npx expo install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context

# HTTP & Storage
npx expo install axios
npx expo install expo-secure-store      # For securely storing tokens

# Forms
npm install react-hook-form
npm install @hookform/resolvers zod

# State management
npm install zustand

# Environment variables
npm install react-native-dotenv
# OR use expo-constants with app.config.js
```

### 4.3 Project Structure

```
MyApp/
├── app/                    # Expo Router (or use src/)
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── (app)/
│   │   ├── _layout.tsx
│   │   └── home.tsx
│   └── _layout.tsx
├── src/
│   ├── api/
│   │   ├── client.ts       # Axios instance + interceptors
│   │   └── endpoints/
│   │       ├── auth.ts
│   │       └── users.ts
│   ├── stores/
│   │   └── authStore.ts    # Zustand auth state
│   ├── hooks/
│   │   └── useAuth.ts
│   └── types/
│       └── api.ts
├── .env
└── app.config.js
```

### 4.4 Environment Variables (`app.config.js`)

```js
// app.config.js
export default {
  expo: {
    name: "MyApp",
    slug: "myapp",
    extra: {
      apiUrl: process.env.API_URL || "https://api.yourdomain.com/api/v1",
    },
  },
};
```

```env
# .env
API_URL=https://api.yourdomain.com/api/v1
```

---

## Part 5 – API Service Layer in Expo

### 5.1 Token Storage (`src/api/tokenStorage.ts`)

```typescript
import * as SecureStore from "expo-secure-store";

const ACCESS_TOKEN_KEY = "access_token";
const REFRESH_TOKEN_KEY = "refresh_token";

export const tokenStorage = {
  async getAccessToken(): Promise<string | null> {
    return SecureStore.getItemAsync(ACCESS_TOKEN_KEY);
  },

  async getRefreshToken(): Promise<string | null> {
    return SecureStore.getItemAsync(REFRESH_TOKEN_KEY);
  },

  async setTokens(access: string, refresh: string): Promise<void> {
    await Promise.all([
      SecureStore.setItemAsync(ACCESS_TOKEN_KEY, access),
      SecureStore.setItemAsync(REFRESH_TOKEN_KEY, refresh),
    ]);
  },

  async clearTokens(): Promise<void> {
    await Promise.all([
      SecureStore.deleteItemAsync(ACCESS_TOKEN_KEY),
      SecureStore.deleteItemAsync(REFRESH_TOKEN_KEY),
    ]);
  },
};
```

### 5.2 Axios Client (`src/api/client.ts`)

```typescript
import axios, { AxiosInstance, InternalAxiosRequestConfig } from "axios";
import Constants from "expo-constants";
import { tokenStorage } from "./tokenStorage";

const BASE_URL = Constants.expoConfig?.extra?.apiUrl as string;

const apiClient: AxiosInstance = axios.create({
  baseURL: BASE_URL,
  timeout: 15000,
  headers: {
    "Content-Type": "application/json",
  },
});

// ─── Request Interceptor ─────────────────────────────────────────────────────
// Automatically attach the access token to every request
apiClient.interceptors.request.use(
  async (config: InternalAxiosRequestConfig) => {
    const token = await tokenStorage.getAccessToken();
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// ─── Response Interceptor ────────────────────────────────────────────────────
// Handle 401s by refreshing the token automatically
let isRefreshing = false;
let failedQueue: Array<{
  resolve: (value: string) => void;
  reject: (reason?: unknown) => void;
}> = [];

const processQueue = (error: unknown, token: string | null = null) => {
  failedQueue.forEach((prom) => {
    if (error) {
      prom.reject(error);
    } else {
      prom.resolve(token!);
    }
  });
  failedQueue = [];
};

apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        // Queue subsequent 401 requests while refresh is in progress
        return new Promise((resolve, reject) => {
          failedQueue.push({ resolve, reject });
        }).then((token) => {
          originalRequest.headers.Authorization = `Bearer ${token}`;
          return apiClient(originalRequest);
        });
      }

      originalRequest._retry = true;
      isRefreshing = true;

      try {
        const refreshToken = await tokenStorage.getRefreshToken();
        if (!refreshToken) throw new Error("No refresh token");

        const { data } = await axios.post(`${BASE_URL}/auth/refresh`, {
          refresh_token: refreshToken,
        });

        await tokenStorage.setTokens(data.access_token, data.refresh_token);
        processQueue(null, data.access_token);

        originalRequest.headers.Authorization = `Bearer ${data.access_token}`;
        return apiClient(originalRequest);
      } catch (refreshError) {
        processQueue(refreshError, null);
        await tokenStorage.clearTokens();
        // Navigate to login — handled in your auth store
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

### 5.3 Auth Endpoints (`src/api/endpoints/auth.ts`)

```typescript
import apiClient from "../client";

export interface RegisterPayload {
  email: string;
  username: string;
  password: string;
}

export interface LoginPayload {
  email: string;
  password: string;
}

export interface TokenResponse {
  access_token: string;
  refresh_token: string;
  token_type: string;
}

export interface UserResponse {
  id: number;
  email: string;
  username: string;
  is_active: boolean;
  created_at: string;
}

export const authApi = {
  register: (payload: RegisterPayload) =>
    apiClient.post<UserResponse>("/auth/register", payload),

  login: (payload: LoginPayload) =>
    apiClient.post<TokenResponse>("/auth/login", payload),

  refresh: (refresh_token: string) =>
    apiClient.post<TokenResponse>("/auth/refresh", { refresh_token }),

  me: () => apiClient.get<UserResponse>("/users/me"),
};
```

---

## Part 6 – Authentication (JWT)

### 6.1 Auth Store (`src/stores/authStore.ts`)

```typescript
import { create } from "zustand";
import { tokenStorage } from "../api/tokenStorage";
import { authApi, UserResponse } from "../api/endpoints/auth";

interface AuthState {
  user: UserResponse | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  error: string | null;
  login: (email: string, password: string) => Promise<void>;
  register: (email: string, username: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  initialize: () => Promise<void>;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,
  isLoading: false,
  error: null,

  initialize: async () => {
    set({ isLoading: true });
    try {
      const token = await tokenStorage.getAccessToken();
      if (token) {
        const { data } = await authApi.me();
        set({ user: data, isAuthenticated: true });
      }
    } catch {
      await tokenStorage.clearTokens();
      set({ user: null, isAuthenticated: false });
    } finally {
      set({ isLoading: false });
    }
  },

  login: async (email, password) => {
    set({ isLoading: true, error: null });
    try {
      const { data: tokens } = await authApi.login({ email, password });
      await tokenStorage.setTokens(tokens.access_token, tokens.refresh_token);

      const { data: user } = await authApi.me();
      set({ user, isAuthenticated: true });
    } catch (err: any) {
      const message = err.response?.data?.detail || "Login failed";
      set({ error: message });
      throw new Error(message);
    } finally {
      set({ isLoading: false });
    }
  },

  register: async (email, username, password) => {
    set({ isLoading: true, error: null });
    try {
      await authApi.register({ email, username, password });
      // Auto-login after registration
      const { data: tokens } = await authApi.login({ email, password });
      await tokenStorage.setTokens(tokens.access_token, tokens.refresh_token);

      const { data: user } = await authApi.me();
      set({ user, isAuthenticated: true });
    } catch (err: any) {
      const message = err.response?.data?.detail || "Registration failed";
      set({ error: message });
      throw new Error(message);
    } finally {
      set({ isLoading: false });
    }
  },

  logout: async () => {
    await tokenStorage.clearTokens();
    set({ user: null, isAuthenticated: false, error: null });
  },
}));
```

### 6.2 Login Screen (`app/(auth)/login.tsx`)

```typescript
import React, { useState } from "react";
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Alert,
  ActivityIndicator,
} from "react-native";
import { useRouter } from "expo-router";
import { useAuthStore } from "../../src/stores/authStore";

export default function LoginScreen() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const { login, isLoading } = useAuthStore();
  const router = useRouter();

  const handleLogin = async () => {
    try {
      await login(email, password);
      router.replace("/(app)/home");
    } catch (err: any) {
      Alert.alert("Login Failed", err.message);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Welcome Back</Text>

      <TextInput
        style={styles.input}
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />

      <TextInput
        style={styles.input}
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />

      <TouchableOpacity
        style={styles.button}
        onPress={handleLogin}
        disabled={isLoading}
      >
        {isLoading ? (
          <ActivityIndicator color="#fff" />
        ) : (
          <Text style={styles.buttonText}>Login</Text>
        )}
      </TouchableOpacity>

      <TouchableOpacity onPress={() => router.push("/(auth)/register")}>
        <Text style={styles.link}>Don't have an account? Register</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: "center", padding: 24, backgroundColor: "#fff" },
  title: { fontSize: 28, fontWeight: "bold", marginBottom: 32, textAlign: "center" },
  input: {
    borderWidth: 1, borderColor: "#ddd", borderRadius: 12,
    padding: 16, marginBottom: 16, fontSize: 16,
  },
  button: {
    backgroundColor: "#6366f1", borderRadius: 12,
    padding: 16, alignItems: "center", marginTop: 8,
  },
  buttonText: { color: "#fff", fontSize: 16, fontWeight: "600" },
  link: { textAlign: "center", color: "#6366f1", marginTop: 16 },
});
```

### 6.3 Root Layout with Auth Guard (`app/_layout.tsx`)

```typescript
import { useEffect } from "react";
import { Stack, useRouter, useSegments } from "expo-router";
import { useAuthStore } from "../src/stores/authStore";
import { ActivityIndicator, View } from "react-native";

export default function RootLayout() {
  const { isAuthenticated, isLoading, initialize } = useAuthStore();
  const segments = useSegments();
  const router = useRouter();

  useEffect(() => {
    initialize();
  }, []);

  useEffect(() => {
    if (isLoading) return;

    const inAuthGroup = segments[0] === "(auth)";

    if (!isAuthenticated && !inAuthGroup) {
      router.replace("/(auth)/login");
    } else if (isAuthenticated && inAuthGroup) {
      router.replace("/(app)/home");
    }
  }, [isAuthenticated, isLoading, segments]);

  if (isLoading) {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <ActivityIndicator size="large" />
      </View>
    );
  }

  return <Stack screenOptions={{ headerShown: false }} />;
}
```

---

## Part 7 – File Uploads

### 7.1 FastAPI Upload Endpoint

```python
# app/routers/uploads.py
from fastapi import APIRouter, Depends, File, UploadFile, HTTPException
import aiofiles
import os
import uuid

router = APIRouter(prefix="/uploads", tags=["uploads"])

UPLOAD_DIR = "/tmp/uploads"
os.makedirs(UPLOAD_DIR, exist_ok=True)
MAX_FILE_SIZE = 10 * 1024 * 1024  # 10MB


@router.post("/image")
async def upload_image(
    file: UploadFile = File(...),
    current_user=Depends(get_current_user),
):
    if file.content_type not in ["image/jpeg", "image/png", "image/webp"]:
        raise HTTPException(400, "Only JPEG, PNG, WebP images are allowed")

    content = await file.read()
    if len(content) > MAX_FILE_SIZE:
        raise HTTPException(413, "File too large (max 10MB)")

    filename = f"{uuid.uuid4()}.{file.filename.rsplit('.', 1)[-1]}"
    filepath = os.path.join(UPLOAD_DIR, filename)

    async with aiofiles.open(filepath, "wb") as f:
        await f.write(content)

    # In production, upload to DO Spaces (S3-compatible)
    url = f"https://api.yourdomain.com/static/{filename}"
    return {"url": url, "filename": filename}
```

### 7.2 Expo File Upload

```typescript
import * as ImagePicker from "expo-image-picker";
import apiClient from "../api/client";

export async function pickAndUploadImage(): Promise<string | null> {
  const permission = await ImagePicker.requestMediaLibraryPermissionsAsync();
  if (!permission.granted) {
    throw new Error("Permission to access photos was denied");
  }

  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    quality: 0.8,
    allowsEditing: true,
    aspect: [1, 1],
  });

  if (result.canceled) return null;

  const asset = result.assets[0];
  const formData = new FormData();

  formData.append("file", {
    uri: asset.uri,
    type: asset.mimeType || "image/jpeg",
    name: asset.fileName || "upload.jpg",
  } as any);

  const { data } = await apiClient.post("/uploads/image", formData, {
    headers: {
      "Content-Type": "multipart/form-data",
    },
  });

  return data.url;
}
```

---

## Part 8 – Real-time with WebSockets

### 8.1 FastAPI WebSocket Endpoint

```python
# app/routers/ws.py
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from typing import Dict
import json

router = APIRouter()


class ConnectionManager:
    def __init__(self):
        self.active_connections: Dict[int, WebSocket] = {}

    async def connect(self, user_id: int, websocket: WebSocket):
        await websocket.accept()
        self.active_connections[user_id] = websocket

    def disconnect(self, user_id: int):
        self.active_connections.pop(user_id, None)

    async def send_personal(self, user_id: int, message: dict):
        ws = self.active_connections.get(user_id)
        if ws:
            await ws.send_text(json.dumps(message))

    async def broadcast(self, message: dict):
        for ws in self.active_connections.values():
            await ws.send_text(json.dumps(message))


manager = ConnectionManager()


@router.websocket("/ws/{user_id}")
async def websocket_endpoint(websocket: WebSocket, user_id: int, token: str):
    # Validate token
    payload = decode_token(token)
    if not payload or int(payload["sub"]) != user_id:
        await websocket.close(code=4001)
        return

    await manager.connect(user_id, websocket)
    try:
        while True:
            data = await websocket.receive_text()
            message = json.loads(data)
            # Echo back or process
            await manager.send_personal(user_id, {"echo": message})
    except WebSocketDisconnect:
        manager.disconnect(user_id)
```

### 8.2 Expo WebSocket Hook

```typescript
import { useEffect, useRef, useCallback } from "react";
import { tokenStorage } from "../api/tokenStorage";
import Constants from "expo-constants";

const WS_URL = Constants.expoConfig?.extra?.apiUrl
  ?.replace("https://", "wss://")
  ?.replace("http://", "ws://")
  ?.replace("/api/v1", "");

export function useWebSocket(userId: number, onMessage: (data: any) => void) {
  const ws = useRef<WebSocket | null>(null);

  const connect = useCallback(async () => {
    const token = await tokenStorage.getAccessToken();
    ws.current = new WebSocket(`${WS_URL}/ws/${userId}?token=${token}`);

    ws.current.onopen = () => console.log("WebSocket connected");

    ws.current.onmessage = (event) => {
      try {
        const data = JSON.parse(event.data);
        onMessage(data);
      } catch (e) {
        console.error("WS parse error", e);
      }
    };

    ws.current.onerror = (e) => console.error("WS error", e);

    ws.current.onclose = () => {
      console.log("WS closed, reconnecting in 3s...");
      setTimeout(connect, 3000); // Auto-reconnect
    };
  }, [userId, onMessage]);

  useEffect(() => {
    connect();
    return () => {
      ws.current?.close();
    };
  }, [connect]);

  const send = useCallback((data: object) => {
    if (ws.current?.readyState === WebSocket.OPEN) {
      ws.current.send(JSON.stringify(data));
    }
  }, []);

  return { send };
}
```

---

## Part 9 – Error Handling & Offline Support

### 9.1 Standardized API Error Handler (`src/api/errorHandler.ts`)

```typescript
import { AxiosError } from "axios";

export interface ApiError {
  message: string;
  statusCode?: number;
  field?: string; // For validation errors
}

export function parseApiError(error: unknown): ApiError {
  if (error instanceof AxiosError) {
    const status = error.response?.status;
    const detail = error.response?.data?.detail;

    if (status === 422 && Array.isArray(detail)) {
      // FastAPI validation errors
      const first = detail[0];
      return {
        message: first.msg || "Validation error",
        field: first.loc?.slice(-1)[0],
        statusCode: 422,
      };
    }

    if (typeof detail === "string") {
      return { message: detail, statusCode: status };
    }

    if (error.code === "ECONNABORTED" || !error.response) {
      return { message: "Network error — check your connection", statusCode: 0 };
    }

    return { message: "Something went wrong", statusCode: status };
  }

  return { message: "An unexpected error occurred" };
}
```

### 9.2 Network Status Hook

```typescript
import NetInfo from "@react-native-community/netinfo";
import { useEffect, useState } from "react";

export function useNetworkStatus() {
  const [isConnected, setIsConnected] = useState<boolean | null>(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsConnected(state.isConnected);
    });
    return unsubscribe;
  }, []);

  return { isConnected };
}
```

```bash
npx expo install @react-native-community/netinfo
```

---

## Part 10 – Environment Configuration & Security

### Backend Security Checklist

```python
# Always validate CORS origins in production
ALLOWED_ORIGINS = ["https://yourapp.com"]  # Never use ["*"] in prod

# Rate limiting — install: pip install slowapi
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@router.post("/auth/login")
@limiter.limit("5/minute")
async def login(request: Request, ...):
    ...

# Password hashing — bcrypt with cost factor 12
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto", bcrypt__rounds=12)
```

### Expo Security Checklist

```typescript
// NEVER store tokens in AsyncStorage (unencrypted)
// ALWAYS use expo-secure-store ✓

// Validate SSL certificates — Axios does this by default ✓

// Obfuscate sensitive config
// Never put API keys directly in code
// Use app.config.js with environment variables ✓

// Certificate pinning (advanced)
import { fetch } from "expo";
// expo-modules-core supports cert pinning on iOS/Android
```

### `.env` Files Summary

```bash
# Backend .env
DB_HOST=...
DB_PORT=25060
DB_NAME=myapp
DB_USER=myapp_user
DB_PASSWORD=...
DB_SSLMODE=require
SECRET_KEY=...          # openssl rand -hex 32
DEBUG=false
ALLOWED_ORIGINS=["https://yourapp.com"]

# Frontend .env
API_URL=https://api.yourdomain.com/api/v1
```

---

## Part 11 – Testing

### FastAPI Tests (`tests/test_auth.py`)

```python
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app


@pytest.fixture
async def client():
    async with AsyncClient(
        transport=ASGITransport(app=app), base_url="http://test"
    ) as ac:
        yield ac


@pytest.mark.asyncio
async def test_register(client):
    response = await client.post("/api/v1/auth/register", json={
        "email": "test@example.com",
        "username": "testuser",
        "password": "securepass123",
    })
    assert response.status_code == 201
    assert response.json()["email"] == "test@example.com"


@pytest.mark.asyncio
async def test_login(client):
    # Register first
    await client.post("/api/v1/auth/register", json={
        "email": "login@example.com",
        "username": "loginuser",
        "password": "securepass123",
    })

    # Then login
    response = await client.post("/api/v1/auth/login", json={
        "email": "login@example.com",
        "password": "securepass123",
    })
    assert response.status_code == 200
    data = response.json()
    assert "access_token" in data
    assert "refresh_token" in data
```

```bash
# Run tests
pip install pytest pytest-asyncio httpx
pytest tests/ -v
```

### Expo Tests

```typescript
// src/__tests__/authStore.test.ts
import { renderHook, act } from "@testing-library/react-hooks";
import { useAuthStore } from "../stores/authStore";

jest.mock("../api/endpoints/auth", () => ({
  authApi: {
    login: jest.fn().mockResolvedValue({
      data: { access_token: "fake_access", refresh_token: "fake_refresh" },
    }),
    me: jest.fn().mockResolvedValue({
      data: { id: 1, email: "test@test.com", username: "test" },
    }),
  },
}));

test("login sets authenticated state", async () => {
  const { result } = renderHook(() => useAuthStore());
  await act(async () => {
    await result.current.login("test@test.com", "password");
  });
  expect(result.current.isAuthenticated).toBe(true);
  expect(result.current.user?.email).toBe("test@test.com");
});
```

---

## Quick Reference Cheatsheet

| Concern | Tool | Location |
|---|---|---|
| DB Driver | `asyncpg` | Backend |
| ORM | `SQLAlchemy 2.x async` | Backend |
| Migrations | `Alembic` | Backend |
| Validation | `Pydantic v2` | Backend |
| Auth | `JWT via python-jose` | Backend |
| Password hash | `passlib bcrypt` | Backend |
| Rate limiting | `slowapi` | Backend |
| HTTP client | `Axios` | Expo |
| Token storage | `expo-secure-store` | Expo |
| State | `Zustand` | Expo |
| Forms | `react-hook-form + zod` | Expo |
| File pick | `expo-image-picker` | Expo |
| Network | `@react-native-community/netinfo` | Expo |

### Common Gotchas

**Digital Ocean DB always requires SSL** — include `?sslmode=require` in all connection strings and `?ssl=require` in asyncpg URLs.

**CORS on mobile** — React Native doesn't enforce CORS (the OS does the requests, not a browser), but you still need CORS configured for web builds and for tools like Postman.

**Token refresh race condition** — the queue mechanism in `client.ts` prevents multiple simultaneous refresh calls when several requests 401 at once.

**Expo SecureStore limits** — values are limited to ~2KB. Store tokens (which are small JWTs), not large payloads.

**asyncpg vs psycopg2** — use `asyncpg` for async FastAPI apps. It's significantly faster and non-blocking.

**Alembic with async** — Alembic runs migrations synchronously by default; the `env.py` workaround above wraps it in `asyncio.run()` to support the async engine.
