# Especificación de Arquitectura

## 1. Visión General

Esta especificación define la arquitectura estándar para aplicaciones web basadas en el siguiente stack tecnológico:

- **Frontend:** Vue 3 + Quasar Framework
- **Backend:** Python 3.11+ + FastAPI
- **Base de datos:** PostgreSQL 15+

El sistema adopta un enfoque de **Monolito Modular orientado a Dominios**. Cada dominio de negocio encapsula sus propias rutas, validaciones, lógica de negocio, modelos de persistencia y repositorios, evitando el acoplamiento cruzado y manteniendo una clara separación de responsabilidades.

---

## 2. Principios de Diseño

1. **Separación por Dominio (Vertical Slicing):** El código se organiza primero por dominio de negocio (`auth`, `users`, `orders`, `billing`, etc.) y luego por capa técnica.
2. **Separación de Responsabilidades por Capa:**
   - **Capa API / Routes:** Recibe peticiones HTTP mediante funciones sobre `APIRouter`, valida entrada/salida con Pydantic, delega al servicio y retorna respuestas HTTP. No contiene lógica de negocio ni consultas SQL.
   - **Capa de Servicio (Application / Domain Service):** Orquesta casos de uso, reglas de negocio, validaciones de dominio y coordinación de transacciones.
   - **Capa de Repositorio (Infrastructure):** Encapsula el acceso a PostgreSQL mediante SQLAlchemy.
   - **Capa de Modelos y Esquemas:** Separa explícitamente los modelos ORM de SQLAlchemy (persistencia) de los esquemas Pydantic (contratos de entrada/salida).
3. **Contratos Explícitos:** Toda entrada y salida de la API se valida y serializa con Pydantic v2.
4. **Convención sobre Configuración:** Estructura uniforme por dominios usando `APIRouter` componible de forma idiomática en FastAPI, manteniendo módulos y recursos desacoplados.

---

## 3. Estructura del Proyecto

La arquitectura se organiza en **dos repositorios independientes** (polyrepo) que mantienen la misma taxonomía de dominios:

#### Repositorio Backend (`<proyecto>-backend/`)

```text
<proyecto>-backend/
├── alembic/                      # Migraciones de base de datos
├── alembic.ini
├── pyproject.toml
└── app/
    ├── main.py                   # Entrypoint FastAPI y registro de routers
    ├── core/                     # Configuración transversal (no pertenece a un dominio)
    │   ├── config.py             # Settings con pydantic-settings
    │   ├── database.py           # Engine, SessionLocal / AsyncSession, Base
    │   ├── security.py           # JWT, hashing, dependencias de autenticación
    │   └── exceptions.py         # Excepciones base y handlers globales
    ├── shared/                   # Utilidades y esquemas compartidos (paginación, respuestas)
    │   ├── schemas.py
    │   └── repository.py         # BaseRepository genérico
    ├── api/
    │   └── v1/
    │       └── router.py         # Agregador de routers de dominio de la versión v1
    └── domains/                  # Módulos por dominio de negocio
        ├── users/
        │   ├── routes/           # Sub-routers por recurso (o router.py si es pequeño)
        │   │   ├── __init__.py   # APIRouter raíz del dominio (/users)
        │   │   ├── users.py      # CRUD principal del recurso
        │   │   └── roles.py      # Sub-recurso (ej. /{user_id}/roles)
        │   ├── schemas.py        # Modelos Pydantic (Input/Output)
        │   ├── models.py         # Modelos SQLAlchemy (Tablas Postgres)
        │   ├── repository.py     # Consultas a BD para el dominio
        │   ├── service.py        # Lógica de negocio del dominio
        │   └── exceptions.py     # Excepciones específicas del dominio
        └── <otro_dominio>/
            └── ...
```

#### Repositorio Frontend (`<proyecto>-frontend/`)

```text
<proyecto>-frontend/
├── quasar.config.js / .ts
├── package.json
└── src/
    ├── boot/                     # Inicialización (axios, pinia, auth guards)
    │   └── api.ts
    ├── layouts/
    ├── router/
    ├── shared/                   # Componentes UI reutilizables, tipos y helpers
    └── modules/                  # Módulos espejo de los dominios del backend
        ├── users/
        │   ├── routes.ts
        │   ├── pages/
        │   ├── components/
        │   ├── services/         # Llamadas HTTP al router /api/v1/users
        │   ├── stores/           # Store Pinia del dominio
        │   └── types.ts          # Interfaces TypeScript alineadas a Pydantic
        └── <otro_dominio>/
            └── ...
```

---

## 4. Arquitectura del Backend (Python + FastAPI)

### 4.1. Routers por Dominio (`APIRouter` componible)

En FastAPI, la modularización de rutas por dominio se realiza mediante `APIRouter`. Cada dominio expone un único router raíz (en `routes/__init__.py`, o en `router.py` si el dominio es pequeño) que agrupa los sub-routers de sus recursos:

```python
# app/domains/users/routes/__init__.py
from fastapi import APIRouter
from . import roles, users

router = APIRouter(prefix="/users", tags=["Users"])
router.include_router(users.router)
router.include_router(roles.router)
```

Todos los routers de dominio se registran de forma centralizada en el router de la versión de API. Como cada dominio expone un solo router raíz, este archivo se mantiene compacto:

```python
# app/api/v1/router.py
from fastapi import APIRouter
from app.domains.users.routes import router as users_router
# Importar otros dominios...

api_v1_router = APIRouter(prefix="/api/v1")
api_v1_router.include_router(users_router)
```

> [!TIP]
> Si el sistema supera los ~25–30 dominios, `api/v1/router.py` puede usar auto-descubrimiento con `pkgutil.iter_modules` e `importlib` sobre `app/domains/` para registrar automáticamente cada dominio que exporte `routes.router`, evitando mantener una lista manual extensa.

### 4.2. Organización de Endpoints Idiomática en FastAPI

FastAPI está diseñado en torno a **funciones decoradas directamente sobre `APIRouter`** (*Function-Based Views*), lo que garantiza soporte nativo de `status_code`, metadatos OpenAPI, `Annotated` + `Depends` y chequeo estático de tipos (`mypy`/`pyright`) sin metaprogramación adicional.

#### Escalabilidad dentro del dominio (evitar archivos gigantes)

- **Dominio pequeño (≤ 5–7 endpoints):** Un único archivo `router.py` dentro del dominio.
- **Dominio mediano o grande:** Carpeta `routes/` con **un archivo por recurso** (`users.py`, `profile.py`, `roles.py`), agrupados en `routes/__init__.py`.

```python
# app/domains/users/routes/users.py
from typing import Annotated
from uuid import UUID
from fastapi import APIRouter, Depends, status
from app.domains.users.schemas import UserCreate, UserResponse, UserUpdate
from app.domains.users.service import UserService

router = APIRouter()
UserServiceDep = Annotated[UserService, Depends()]

@router.get("", response_model=list[UserResponse])
async def list_users(
    service: UserServiceDep,
    limit: int = 20,
    offset: int = 0,
):
    return await service.list_users(limit=limit, offset=offset)

@router.post("", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(payload: UserCreate, service: UserServiceDep):
    return await service.create_user(payload)

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(user_id: UUID, service: UserServiceDep):
    return await service.get_user(user_id)

@router.patch("/{user_id}", response_model=UserResponse)
async def update_user(user_id: UUID, payload: UserUpdate, service: UserServiceDep):
    return await service.update_user(user_id, payload)

@router.delete("/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: UUID, service: UserServiceDep) -> None:
    await service.delete_user(user_id)
```

### 4.3. Validación de Datos con Pydantic

Se utiliza **Pydantic v2** exclusivamente como frontera de entrada/salida:

- **Separación de esquemas:**
  - `<Entidad>Create`: Campos obligatorios y opcionales para creación.
  - `<Entidad>Update`: Campos opcionales para actualización parcial (`PATCH`).
  - `<Entidad>Filter` / Query params: Validación de filtros, paginación y ordenamiento.
  - `<Entidad>Response`: DTO de salida con `model_config = ConfigDict(from_attributes=True)`.
- **Reglas estrictas:**
  - Usar `extra="forbid"` en esquemas de entrada cuando se requiera rechazar campos desconocidos.
  - Validar formatos (`EmailStr`, `Field(min_length=..., max_length=..., gt=0)`), enums y `@field_validator` / `@model_validator` para invariantes de formato.
  - Nunca exponer modelos ORM de SQLAlchemy directamente en las respuestas de los endpoints.

```python
# app/domains/users/schemas.py
from datetime import datetime
from uuid import UUID
from pydantic import BaseModel, ConfigDict, EmailStr, Field

class UserCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    email: EmailStr
    full_name: str = Field(min_length=2, max_length=120)
    password: str = Field(min_length=8, max_length=128)

class UserUpdate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    full_name: str | None = Field(default=None, min_length=2, max_length=120)
    is_active: bool | None = None

class UserResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    email: EmailStr
    full_name: str
    is_active: bool
    created_at: datetime
```

### 4.4. Persistencia con SQLAlchemy 2.0 + PostgreSQL

Se recomienda **SQLAlchemy 2.0** (estilo tipado con `Mapped` y `mapped_column`) junto con **Alembic** para migraciones.

- **Driver recomendado:** `asyncpg` (modo asíncrono con `AsyncSession`) o `psycopg` v3 (síncrono/asíncrono). El modo asíncrono es el estándar recomendado para aprovechar la concurrencia de FastAPI.
- **Convenciones de PostgreSQL:**
  - Claves primarias `UUID` (o `BIGINT` autoincremental según necesidad del negocio).
  - `naming_convention` en `MetaData` para que índices, `UNIQUE`, `FK` y `PK` tengan nombres deterministas en Alembic.
  - Timestamps `created_at` y `updated_at` con zona horaria (`TIMESTAMPTZ`).

```python
# app/domains/users/models.py
from datetime import datetime
from uuid import UUID, uuid4
from sqlalchemy import Boolean, DateTime, String, func
from sqlalchemy.dialects.postgresql import UUID as PG_UUID
from sqlalchemy.orm import Mapped, mapped_column
from app.core.database import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    full_name: Mapped[str] = mapped_column(String(120), nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )
```

- **Patrón Repository y Manejo de Transacciones:**
  - `UserRepository` recibe la sesión (`AsyncSession`) y expone métodos orientados al dominio (`get_by_id`, `get_by_email`, `create`, `list`).
  - `UserService` coordina uno o más repositorios y lanza excepciones de dominio (`UserAlreadyExistsError`, `UserNotFoundError`), las cuales se traducen a códigos HTTP en un exception handler global.
  - La dependencia `get_db()` gestiona el ciclo de vida de la sesión por petición HTTP (`commit` al finalizar sin errores, `rollback` ante excepciones).

### 4.5. Comunicación entre Dominios

Para evitar dependencias circulares y acoplamiento fuerte:
- Un dominio **no debe importar modelos ni repositorios internos** de otro dominio directamente.
- Si el dominio A necesita datos del dominio B, debe consumir la interfaz pública del **Service** de B (o eventos internos en memoria si se requiere desacoplamiento asíncrono).
- En base de datos, las llaves foráneas entre tablas de distintos dominios están permitidas si viven en la misma instancia PostgreSQL, pero las consultas deben pasar por el repositorio dueño de cada tabla.

---

## 5. Arquitectura del Frontend (Vue 3 + Quasar)

El frontend refleja la misma división por dominios bajo `src/modules/` para facilitar la trazabilidad entre UI y API.

### 5.1. Capas por Módulo de Dominio

1. **`services/` (Cliente HTTP):** Encapsula llamadas a los endpoints del dominio correspondiente usando la instancia configurada de Axios (`src/boot/api.ts`).
2. **`stores/` (Pinia):** Maneja el estado reactivo del dominio, caché local de listas/ítems, estados de carga y errores.
3. **`types.ts`:** Interfaces TypeScript alineadas con los esquemas Pydantic (`UserCreate`, `UserResponse`).
4. **`pages/` y `components/`:** Vistas y componentes Quasar (`q-table`, `q-form`, `q-input`, `q-dialog`).

### 5.2. Integración Frontend-Backend

- **Cliente API (`src/boot/api.ts`):**
  - `baseURL` apuntando a `/api/v1` (mediante proxy en `quasar.config` durante desarrollo o variable de entorno `VITE_API_URL` en producción).
  - Interceptores para inyectar el token `Authorization: Bearer <token>` y manejar respuestas `401 Unauthorized` (refresh o redirección a login) y errores de validación `422`.
- **Sincronización de contratos entre repositorios:**
  - Al vivir en repositorios separados, se recomienda generar o validar los tipos TypeScript del frontend a partir del esquema OpenAPI que expone FastAPI (`/openapi.json`, por ejemplo con `openapi-typescript`), manteniendo `types.ts` sincronizado con los esquemas Pydantic sin acoplar los repositorios.
- **Validación en Quasar:**
  - Los formularios (`q-form`) implementan reglas locales (`:rules="[...]"`) para feedback inmediato, complementando (sin reemplazar) la validación autoritativa de Pydantic en el backend.

---

## 6. Convenciones Transversales de la API

### 6.1. Versionado y Rutas
- Todas las rutas expuestas siguen el patrón: `/api/v1/<dominio>/<recurso>`.
- Endpoints de observabilidad fuera de versionado: `/health` (liveness) y `/ready` (readiness verificando conexión a PostgreSQL).

### 6.2. Formato Estándar de Errores
Todos los errores (validación Pydantic `422`, errores de dominio `400/404/409`, autenticación `401/403` y errores internos `500`) se normalizan mediante exception handlers globales en FastAPI:

```json
{
  "error": {
    "code": "USER_ALREADY_EXISTS",
    "message": "El correo electrónico ya se encuentra registrado.",
    "details": []
  }
}
```

### 6.3. Paginación y Filtrado
Los endpoints de colección (`GET /api/v1/<recurso>`) utilizan un esquema estándar compartido (`PaginationParams` y `PaginatedResponse[T]`):

```json
{
  "items": [],
  "total": 100,
  "limit": 20,
  "offset": 0
}
```

### 6.4. Seguridad Base
- Autenticación stateless mediante **JWT** (Access + Refresh tokens) o integración OAuth2/OIDC según requerimientos.
- Inyección del usuario actual y verificación de permisos mediante dependencias de FastAPI (`Depends(get_current_user)`, `Depends(require_role(...))`) aplicables a nivel de `APIRouter` de dominio o de endpoint individual.
- CORS configurado explícitamente en `core/config.py` restringido a los orígenes del frontend Quasar.

---

## 7. Calidad, Testing y Despliegue

| Aspecto | Backend (FastAPI) | Frontend (Vue + Quasar) |
| :--- | :--- | :--- |
| **Testing** | `pytest` + `httpx.AsyncClient` (pruebas de dominio y endpoints contra BD de test) | `vitest` (stores/servicios) + Playwright/Cypress (E2E) |
| **Linter / Formatter** | `ruff` (lint + format) + `mypy` o `pyright` | `eslint` + `prettier` + `vue-tsc` |
| **Migraciones** | `alembic upgrade head` en pipeline de despliegue | N/A |
| **Contenerización** | Docker multi-stage (`uvicorn` / `gunicorn` con workers Uvicorn) | Build SPA/SSR servido por Nginx o CDN |
