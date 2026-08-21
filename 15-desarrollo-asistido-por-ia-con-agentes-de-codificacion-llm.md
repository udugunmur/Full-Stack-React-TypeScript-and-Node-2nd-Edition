# Parte 4: Desarrollo de la Aplicación Full-Stack

## Capítulo 15: Desarrollo asistido por IA con agentes de codificación LLM

### Sección: Introducción

Si este libro se hubiera escrito hace unos años, el capítulo anterior probablemente habría sido el último. Pero hoy tenemos una nueva realidad: los modelos de lenguaje grande (**LLMs**). Desplegar una aplicación full-stack con monitorización y observabilidad habría sido un final satisfactorio. El mundo ha cambiado. Los modelos de lenguaje grande se han convertido en una herramienta práctica en los flujos de trabajo de muchos desarrolladores, y un nuevo término, *"vibe coding"*, describe la práctica de lanzar una descripción a un LLM y aceptar cualquier código que devuelva.

No vamos a tener un debate filosófico sobre la IA en este capítulo. Lo que vamos a hacer es algo práctico: tomaremos todo el proyecto que construimos a lo largo de los Capítulos 8 al 14 y lo **reconstruiremos desde cero utilizando un agente de codificación de LLM**. Cada ruta de Express, cada modelo de Prisma, cada componente de React, cada Dockerfile, cada configuración de OpenTelemetry. Todo ello impulsado por prompts en lugar de escritura manual.

Los 14 capítulos anteriores son lo que hace que esto funcione. Un desarrollador que comprende el sistema de tipos y sabe por qué elegimos Argon2 sobre bcrypt escribirá prompts más precisos y detectará los errores que cometa el modelo, incluidos los momentos en los que esté confiadamente equivocado. Esos capítulos no quedan obsoletos por la IA; son lo que le permite dirigirla de forma experta.

En este capítulo, vamos a cubrir los siguientes temas principales:

- El panorama del desarrollo asistido por IA
- Configuración de Claude Code para un proyecto Full-Stack
- El flujo de trabajo basado en especificaciones (*specification-first*)
- Reconstrucción de la base del backend
- Reconstrucción de la autenticación
- Reconstrucción del frontend
- Preparación para producción
- Patrones avanzados de Claude Code
- Lecciones aprendidas: dónde brilla la IA y dónde se queda corta

---

### Sección: Requisitos técnicos

Para seguir este capítulo, necesitará tener instalados en su máquina **Node.js 24 LTS**, **npm** y **Git**. También necesitará **Docker Desktop** o **Podman Desktop** para las secciones de contenerización y observabilidad. Se requiere una cuenta de **GitHub** para la canalización de CI/CD.

Para el agente de codificación de IA, utilizaremos **Claude Code**, que requiere una clave de API de Anthropic o un plan de suscripción de Claude que incluya acceso a Claude Code. Instálelo utilizando el instalador nativo para su plataforma:

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash
# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

En macOS, también puede instalarlo mediante Homebrew con `brew install --cask claude-code`.

Debe estar familiarizado con el proyecto que construimos en los Capítulos 8 al 14. No necesita que el código de esos capítulos esté ejecutándose, ya que reconstruiremos todo desde un directorio vacío, pero comprender los conceptos es esencial.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código de la carpeta `Chap15`.

---

### Sección 1: El panorama del desarrollo asistido por IA

Antes de escribir ningún prompt, vale la pena echar un vistazo rápido al panorama de herramientas y por qué nos decantamos por Claude Code.

#### Del autocompletado a los agentes autónomos

El desarrollo asistido por IA ha pasado aproximadamente por tres etapas hasta ahora:

1. **Autocompletado de código**: Herramientas como GitHub Copilot y TabNine observan lo que escribe y sugieren las siguientes líneas. Funciona mejor para código repetitivo (*boilerplate*) y relleno de cuerpos de funciones.
2. **Codificación basada en chat**: La edición en línea de Cursor, Copilot Chat y funciones similares le permiten describir lo que desea en lenguaje natural y obtener un bloque de código que usted copia, pega y ajusta.
3. **Codificación agéntica**: Herramientas como Claude Code, los agentes en segundo plano de Cursor y Aider no se limitan a sugerir código. Leen su proyecto, ejecutan comandos, crean archivos, ejecutan pruebas e iteran ante fallos. Usted describe lo que desea a un nivel superior (*"Agrega autenticación JWT con rotación de tokens de actualización"*), y el agente averigua qué archivos crear, qué paquetes instalar y cómo se conecta todo.

| Herramienta | Entorno | Enfoque |
| :--- | :--- | :--- |
| **GitHub Copilot** | VS Code, JetBrains, Neovim | Extensión (completado + chat + agente) |
| **Cursor** | Fork de VS Code | Nativo de IDE (edición en línea + agentes en segundo plano) |
| **Windsurf** | Fork de VS Code | Nativo de IDE (Cascade + Codemaps) |
| **Aider** | Terminal | Agente de código abierto (nativo de Git, traiga su propia clave de API) |
| **Claude Code** | Terminal | CLI agéntico (MCP + multi-agente) |

*Tabla 15.1 – Comparación de las principales herramientas disponibles*

#### ¿Por qué Claude Code?

Claude Code es una herramienta orientada a la terminal (*terminal-first*), lo que significa que funciona junto con el editor que prefiera en lugar de reemplazarlo. Puede leer su base de código, crear y editar archivos, ejecutar comandos de shell e iterar sobre fallos de pruebas sin cambiar de contexto.

Características clave para nuestro proyecto:
- **`CLAUDE.md`**: Un archivo de instrucciones a nivel de proyecto que persiste entre conversaciones (un README para la IA).
- **MCP (Model Context Protocol)**: Un estándar abierto que permite a Claude Code conectarse a herramientas externas, bases de datos y APIs (lo usaremos para conectarlo directamente a PostgreSQL).
- **Hooks**: Scripts de shell que se ejecutan automáticamente en puntos específicos del flujo de trabajo de Claude (por ejemplo, ejecutar Prettier tras cada edición).
- **Orquestación multi-agente**: Para tareas grandes, Claude Code puede generar sub-agentes que trabajan en ventanas de contexto separadas e informan resúmenes.

#### No determinismo, elección del modelo y conocimiento desactualizado

A diferencia de otros capítulos, los ejemplos de código generados por IA aquí no son deterministas. Si escribe el mismo prompt dos veces, obtendrá resultados diferentes. En este capítulo se utiliza el modelo **Claude Opus 4.8** (o Sonnet) para tareas complejas de múltiples archivos.

Además, el conocimiento de los LLMs puede estar desactualizado (por ejemplo, Prisma 7 introdujo `prisma.config.ts`, pero modelos más antiguos aún generan sintaxis de Prisma 5; React Router 7 cambió respecto a v6). Una buena práctica es comenzar cada sesión pidiéndole al LLM que investigue las versiones actuales de las bibliotecas que planea usar.

#### Vibe coding frente a desarrollo basado en especificaciones

El término *"vibe coding"* (acuñado por Andrej Karpathy en 2025) describe el acto de pedir código a la IA y aceptar lo que devuelva. Para prototipos rápidos puede bastar, pero los estudios demuestran que el código generado sin supervisión contiene significativamente más fallos lógicos y vulnerabilidades de seguridad (hasta un 45% de enfoques inseguros según Veracode).

El enfoque profesional actual es la **ingeniería agéntica** (*agentic engineering*): orquestar agentes de IA contra especificaciones detalladas con supervisión humana en cada paso crítico. La IA es un asistente rápido, pero usted sigue siendo el arquitecto.

---

### Sección 2: Configuración de Claude Code para un proyecto Full-Stack

#### Instalación e inicialización

Cree un directorio de proyecto vacío e inicie Claude Code dentro de él:

```bash
mkdir fullstack-ai && cd fullstack-ai
claude
```

#### Escribir un `CLAUDE.md` efectivo

`CLAUDE.md` es leído por Claude Code al comienzo de cada conversación y proporciona contexto persistente que no se puede inferir solo del código.

Guía recomendada: manténgalo por debajo de 200 líneas. Cada línea debe responder a la pregunta: *"Si elimino esto, ¿Claude cometerá un error?"*.

Cree `CLAUDE.md`:

```text
# Full-Stack React/TypeScript/Node Project

## Tech Stack
- Node 24 LTS, Express 5.x, TypeScript 6.x (strict mode)
- React 19, Vite 8, Redux Toolkit 2.x
- PostgreSQL 17, Prisma 7
- Vitest for testing
- ESM throughout ("type": "module" in package.json)

## Architecture
- Monorepo: api/ (backend) + frontend/ (React app)
- Versioned API routes: /api/v1/...
- JWT auth with refresh token rotation
- Docker multi-stage builds

## Code Conventions
- IMPORTANT: Always use curly braces for single-line if/for/else
- IMPORTANT: Use early return pattern
- Zod for all request validation
- Prisma error codes mapped to HTTP responses
- No default exports except for React components

## Common Commands
- cd api && npm run dev (start backend)
- cd frontend && npm run dev (start frontend)
- cd api && npx prisma migrate dev (run migrations)
- cd api && npx prisma db seed (seed database)
- npm test (Vitest, in either directory)
- docker compose up --build (full stack)

## Testing
- Unit tests: *.test.ts next to source files
- Integration tests: __tests__/ directory
- Use Vitest with @faker-js/faker for test data
```

#### Configuración de servidores MCP

Cree un archivo `.claude/settings.json` en la raíz del proyecto para conectar Claude Code con PostgreSQL:

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://postgres:postgres@localhost:5432/fullstack_dev"
      }
    }
  }
}
```

Verifíquelo ejecutando `claude mcp list`.

#### Configuración de hooks para la calidad del código

Agregue un hook `PostToolUse` en `.claude/settings.json` para formatear automáticamente los archivos modificados con Prettier:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs -r npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

---

### Sección 3: El flujo de trabajo basado en especificaciones

#### Por qué la especificación importa más que los trucos de prompts

Cuando le pide a un LLM *"crea una API de Express con autenticación"*, el modelo toma docenas de decisiones por usted (versión de Express, algoritmo de hash, almacenamiento de tokens, roles, rotación de tokens de actualización). Si la especificación es vaga, la IA tomará decisiones genéricas o inseguras.

En cambio, una especificación detallada (*"Express 5.x con JWT usando jose, Argon2, roles USER/ADMIN en enum de Prisma, tokens de acceso de 15 min, tokens de actualización de 7 días con rotación"*), permite que la IA escriba el código exacto respetando sus decisiones de diseño y seguridad.

#### Redacción de las especificaciones del proyecto

Cree `SPEC.md`:

```text
# Full-Stack Project Specification

## Overview
A user management and blog post API with a React frontend. Users can register, log in, create/edit/delete posts, and manage categories. Admins have elevated access to manage all resources.

## Data Models
- User: id, email (unique), password (hashed), role (USER/ADMIN), createdAt
- Post: id, title, content, published, authorId (FK to User, cascade delete), createdAt, updatedAt
- Profile: id, bio, avatarUrl, userId (unique FK to User, cascade delete)
- Category: id, name (unique) - many-to-many with Post
- RefreshToken: id, token (unique), userId (FK), expiresAt, createdAt

## API Endpoints
- Auth: POST register, POST login, POST refresh, POST logout
- Users: GET list (admin), GET by id, PUT update own, DELETE (admin)
- Posts: GET list (public, paginated), GET by id, POST create (auth), PUT update (owner/admin), DELETE (owner/admin)

## Auth Flow
- Register: validate with Zod, hash with Argon2, create user, return tokens
- Login: verify credentials, create access + refresh tokens
- Refresh: validate refresh token, rotate (delete old, create new)
- Logout: delete refresh token

## Frontend Pages
- /login, /register (public)
- /posts (protected, list with pagination)
- /posts/new (protected, create form)
- /admin (admin only, user management)

## Deployment
- Docker multi-stage builds for API and frontend
- docker-compose with api, frontend, postgres services
- GitHub Actions CI/CD pipeline
- OpenTelemetry instrumentation with Grafana LGTM stack
```

#### División del proyecto en secuencias de prompts

1. **Investigación de versiones actuales**: Verificar versiones estables.
2. **Andamiaje del proyecto**: Proyecto Express con TypeScript y ESM.
3. **Rutas y middleware**: Endpoints REST con almacenamiento en memoria inicial.
4. **Configuración de Prisma**: Esquema, modelos, migración, singleton del cliente.
5. **Consultas avanzadas, siembra y TypedSQL**: Paginación por cursor, filtros, seed y TypedSQL.
6. **Infraestructura de autenticación**: Utilidades JWT (`jose`), Argon2, esquemas Zod.
7. **Rutas y middleware de autenticación**: Registro, login, refresh con rotación, protección de rutas.
8. **Andamiaje del frontend**: Vite + React 19 + Redux Toolkit + cliente API.
9. **Componentes de UI y enrutamiento**: Páginas, rutas protegidas, formularios.
10. **Contenerización**: Docker multi-etapa y Docker Compose.
11. **CI/CD y comprobaciones de estado**: GitHub Actions, `/healthz`, `/readyz`, apagado elegante, Helmet y rate limiting.
12. **OpenTelemetry**: Instrumentación y pila Grafana LGTM.
13. **Revisión y refactorización**: Auditoría de seguridad y pruebas completas.

---

### Sección 4: Reconstrucción de la base del backend

#### Breve repaso: lo que construimos en los Capítulos 8 a 10

- Express 5.x con manejo nativo de errores asíncronos.
- Módulos ESM en todo el proyecto (`"type": "module"` en `package.json`).
- Rutas versionadas bajo `/api/v1/`.
- Prisma 7 con `prisma.config.ts`.
- Paginación basada en cursor.
- Singleton de Prisma Client en `src/db.ts`.

#### Prompt 1: Investigar versiones actuales

```text
Research the current stable versions of: Express, Prisma, React, React Router, Redux Toolkit, Vite, Vitest, TypeScript, jose, argon2, and zod. Check npm for each package. I want to use the latest stable versions, not release candidates or betas.
```

#### Prompt 2: Andamiaje del proyecto

```text
Create a TypeScript Express 5.x API project in an "api" directory with:
- ESM modules (type: module in package.json)
- TypeScript strict mode
- tsconfig.json targeting ES2023 with NodeNext module resolution
- Express with @types/express
- A src/app.ts that creates the Express app with JSON body parser
- A src/index.ts entry point that starts the server on PORT from env (default 3000)
- npm scripts: "dev" (tsx watch --env-file=.env), "build" (tsc), "start" (node --env-file=.env), "test" (vitest run)
- Vitest as a dev dependency with a minimal vitest.config.ts and one smoke test, so "npm test" passes from the start
- A .env file with PORT=3000
- Use the latest stable versions we just researched
```

Estructura generada esperada:

```text
api/
  src/
    app.ts
    index.ts
  package.json
  tsconfig.json
  .env
```

#### Prompt 3: Rutas y middleware

```text
Add the following to the API:

Routes (all under /api/v1):
- GET /users - list all users
- GET /users/:id - get user by ID
- POST /users - create user (email, name required)
- PUT /users/:id - update user
- DELETE /users/:id - delete user
- GET /posts - list all posts
- GET /posts/:id - get post by ID
- POST /posts - create post (title, content required)
- PUT /posts/:id - update post
- DELETE /posts/:id - delete post

Use separate route files: src/routes/userRoutes.ts and src/routes/postRoutes.ts
Use in-memory arrays for now (we will add the database next)
Add helmet middleware for security headers
Add cors middleware (allow all origins for now)
Add a request logging middleware that logs method, URL, and response time
Add error handling middleware that catches errors and returns JSON
```

Prompt de refinamiento en caso necesario:

```text
The error handling middleware should catch both sync and async errors. Express 5.x handles async errors automatically, so we do not need express-async-errors. Make sure the error handler returns a JSON response with status code and message, and logs the error stack in development.
```

#### Prompt 4: Configuración de Prisma y modelos de datos

```text
Replace the in-memory storage with PostgreSQL using Prisma 7.

1. Initialize Prisma with prisma.config.ts (not the old .prismarc format). The generated prisma.config.ts imports "dotenv/config", so install dotenv as a dev dependency for the Prisma CLI to read DATABASE_URL
2. Create the schema with these models:
   User:
   - id: auto-increment integer primary key
   - email: unique string
   - name: string
   - createdAt: default now
   Post:
   - id: auto-increment integer primary key
   - title: string
   - content: string
   - published: boolean, default false
   - authorId: foreign key to User, cascade delete
   - createdAt: default now
   - updatedAt: auto-update
   Profile:
   - id: auto-increment integer primary key
   - bio: optional string
   - avatarUrl: optional string
   - userId: unique foreign key to User (one-to-one), cascade delete
   Category:
   - id: auto-increment integer primary key
   - name: unique string
   - Implicit many-to-many with Post
3. Create a src/db.ts singleton that exports the PrismaClient instance. Use the Prisma 7 prisma-client generator with output ../src/generated/prisma. That generator is engine-less, so the client needs a driver adapter. Install @prisma/adapter-pg and build the client as new PrismaClient({ adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }) }). The schema datasource only needs provider = "postgresql", since the connection string reaches the client through the adapter at runtime and through prisma.config.ts for the CLI
4. Rewrite userRoutes.ts and postRoutes.ts to use Prisma instead of arrays
5. Include the "include" option for related data where appropriate
6. The DATABASE_URL should come from .env
```

Ejecute la migración inicial:

```bash
cd api
npx prisma migrate dev --name init
```

#### Prompt 5: Consultas avanzadas, siembra y TypedSQL

```text
Enhance the API routes with:

1. Cursor-based pagination on GET /users and GET /posts
   - Accept "cursor" and "take" query parameters
   - Return { data: [...], nextCursor: number | null }
2. Filtering on GET /posts
   - Filter by published status: ?published=true
   - Search in title: ?search=keyword (case-insensitive contains)
   - Filter by author: ?authorId=1
3. Sorting on GET /posts
   - Accept "sortBy" (title, createdAt) and "order" (asc, desc)
4. Create a seed script at prisma/seed.ts
   - Use @faker-js/faker for realistic data
   - Create 10 users, each with 3-5 posts and a profile
   - Create 5 categories and assign them randomly to posts
   - Register the seed command in prisma.config.ts under migrations.seed (this is where Prisma 7 looks for it, not the old package.json block)
5. Create a TypedSQL query at prisma/sql/postStats.sql
   - Return: userId, userName, postCount, publishedCount, latestPostDate
   - Group by user
   - Run npx prisma generate --sql after creating the file
```

---

### Sección 5: Reconstrucción de la autenticación

#### Breve repaso: lo que construimos en el Capítulo 11

- Tokens de acceso JWT (15 minutos) con `jose`.
- Tokens de actualización (7 días) almacenados en BD con rotación atómica en cada uso.
- Hash de contraseñas con Argon2id.
- Control de acceso basado en roles (`USER` y `ADMIN`).
- Exclusión global de contraseñas (`globalOmit` o constructor `omit` en `db.ts`).

#### Prompt 6: Infraestructura de autenticación

```text
Add authentication infrastructure to the API:

1. Update the Prisma schema:
   - Add "password" (String) field to User
   - Add "role" field using a Role enum (USER, ADMIN), default USER
   - Configure a global omit for the password field so it is never returned by default. In Prisma 7 this is the PrismaClient omit constructor option in db.ts (omit: { user: { password: true } }), not a schema directive
   - Create a RefreshToken model: id, token (unique), expiresAt, createdAt, userId (FK to User with cascade delete)
   - Run migration named "add-auth"
2. Create src/utils/jwt.ts:
   - Use the "jose" library (NOT jsonwebtoken)
   - createAccessToken(userId, role) - returns signed JWT, 15min expiry
   - createRefreshToken() - returns a random token string (crypto.randomUUID)
   - verifyAccessToken(token) - verifies and returns payload
   - Secrets come from env: ACCESS_TOKEN_SECRET, REFRESH_TOKEN_SECRET
3. Create src/schemas/auth.ts:
   - Zod schema for registration: email, password (min 8 chars), name
   - Zod schema for login: email, password
4. Create src/middleware/validate.ts:
   - Generic Zod validation middleware factory
   - Returns 400 with structured error messages on validation failure
5. Update .env with token secrets (use random strings for development)
```

> [!WARNING]
> Dado que la base de datos ya contenía usuarios sembrados sin contraseña, limpie los registros (`TRUNCATE`) antes de aplicar la migración `add-auth`, y actualice `prisma/seed.ts` para que incluya contraseñas hasheadas con Argon2.

#### Prompt 7: Rutas y middleware de autenticación

```text
Add auth routes and protection middleware:

1. Create src/services/authService.ts:
   - registerUser: validate uniqueness, hash password with argon2, create user
   - loginUser: find user (include password with omit override), verify with argon2.verify, create access + refresh tokens, store refresh in DB, then return the user (without the password) together with the tokens
   - refreshTokens: rotate atomically. Delete the old token by its unique value and check the delete count; if nothing was deleted, return a 401 instead of letting Prisma P2025 surface as a 500. This keeps two concurrent refresh calls (same token) safe. Return the user with the rotated tokens as well
   - logoutUser: delete the refresh token from DB
2. Create src/routes/authRoutes.ts:
   - POST /api/v1/auth/register
   - POST /api/v1/auth/login (return the user and tokens in the response body)
   - POST /api/v1/auth/refresh (return the user too, so a page reload can restore the role without a fresh login)
   - POST /api/v1/auth/logout
3. Create src/middleware/authenticate.ts:
   - Extract Bearer token from Authorization header
   - Verify with jose, attach user info to req object
   - Extend Express Request type with user property
4. Create src/middleware/authorize.ts:
   - Factory function: authorize(...roles: Role[])
   - Check req.user.role against allowed roles
   - Return 403 if not authorized
5. Apply middleware:
   - POST/PUT/DELETE on users and posts require authentication
   - GET list of users requires ADMIN role; the public posts list stays open
   - PUT a user is allowed only for that user or an ADMIN (update own), 403 otherwise
   - DELETE users requires ADMIN role
   - PUT/DELETE posts allowed for post owner or ADMIN
```

#### El punto crítico de revisión

Revise exhaustivamente el código de autenticación:
- **Rotación de refresh tokens**: Eliminación atómica del token anterior y verificación de concurrencia.
- **Validación de contraseñas**: Longitud mínima en Zod y parámetros robustos en `argon2.hash`.
- **Mensajes de error genéricos**: Mismo mensaje para "usuario no encontrado" y "contraseña incorrecta" para evitar enumeración de cuentas.
- **Verificación de expiración**: `verifyAccessToken` debe verificar el claim de expiración.
- **Exclusión de contraseña**: Ningún endpoint debe devolver el hash de contraseña en la respuesta JSON.

---

### Sección 6: Reconstrucción del frontend

#### Breve repaso: lo que construimos en el Capítulo 12

- React 19 con Vite y Redux Toolkit.
- Almacenamiento del token de acceso en memoria (variable a nivel de módulo, no `localStorage`).
- Persistencia del refresh token para sobrevivir a recargas de página.
- Interceptor en el cliente API para refrescar automáticamente el token ante respuestas `401`.
- Enrutamiento con React Router y componentes de guarda `ProtectedRoute` y `AdminRoute`.

#### Prompt 8: Andamiaje del frontend y cliente de API

```text
Create a React 19 + TypeScript frontend in a "frontend" directory:

1. Initialize with Vite (react-ts template)
   - Add a Vite proxy: /api -> http://localhost:3000
2. Set up Redux Toolkit in src/store/:
   - store.ts with configureStore
   - authSlice.ts with: user, accessToken, isAuthenticated, isLoading
   - Async thunks: login, register, logout, refreshToken. The login and refreshToken responses both include the user, so store it in the slice; that is what lets the role survive a page reload (the AppInitializer refresh in Prompt 9 repopulates the user from the refresh response)
   - Type the RootState and AppDispatch, export useAppSelector/useAppDispatch
3. Create src/api/client.ts:
   - Base fetch wrapper with JSON handling
   - Store access token in a module-level variable (NOT localStorage)
   - Persist the refresh token in localStorage so it survives a page reload (the in-memory access token does not). The stricter alternative is an httpOnly cookie set by the login/refresh endpoints.
   - Automatically attach Authorization header
   - On 401 response: attempt token refresh, retry original request once
   - If refresh fails, clear the tokens and redirect to /login. To run a Redux logout here without importing the store (which creates a cycle from store to slice to endpoints to client), expose a small auth-failure callback that AppInitializer registers on startup, and invoke it from the client
4. Create typed API functions in src/api/endpoints.ts (every path targets the versioned API, for example /api/v1/auth/login and /api/v1/posts, since the backend mounts everything under /api/v1):
   - login(email, password), register(email, password, name)
   - refreshToken(), logout()
   - getUsers(), getPosts(cursor?, take?), createPost(title, content)
   - deletePost(id)
5. Configure environment variables:
   - VITE_API_URL for production (empty string for dev proxy)
6. Set up testing:
   - Add Vitest with jsdom and @testing-library/react, a vitest.config.ts that reuses the Vite React plugin (otherwise JSX in component tests is not transformed), a "test" script ("vitest run"), and one smoke test so "npm test" works here too
```

#### Prompt 9: Componentes de interfaz de usuario y enrutamiento

```text
Add pages and routing to the frontend:

1. React Router v7 setup in src/App.tsx with these routes:
   - /login -> LoginPage (public)
   - /register -> RegisterPage (public)
   - /posts -> PostsListPage (protected)
   - /posts/new -> CreatePostPage (protected)
   - /admin -> AdminPage (protected, admin only)
2. Create src/components/ProtectedRoute.tsx:
   - Check isAuthenticated from Redux store
   - Redirect to /login if not authenticated
   - Pass through if authenticated
3. Create src/components/AdminRoute.tsx:
   - Extends ProtectedRoute, also checks user.role === "ADMIN"
   - Redirect to /posts if not admin
4. Create these pages in src/pages/:
   - LoginPage: email/password form, dispatches login thunk, redirects on success
   - RegisterPage: email/password/name form, dispatches register thunk
   - PostsListPage: fetches posts with cursor pagination, delete button for own posts
   - CreatePostPage: title/content form, creates post, redirects to list
   - AdminPage: lists all users, shows roles
5. Create src/components/Navbar.tsx:
   - Show Login/Register links when not authenticated
   - Show Posts/New Post/Logout when authenticated
   - Show Admin link when user is admin
6. Add an AppInitializer component that attempts token refresh on mount (handles page reload with existing refresh token).
   - Guard the mount effect with a useRef flag so the refresh fires only once. React 19 StrictMode runs effects twice in dev, and two concurrent refreshes with the same rotating token would race.
```

Inicie ambos servidores y verifique el flujo completo:

```bash
# Terminal 1
cd api && npm run dev
# Terminal 2
cd frontend && npm run dev
```

---

### Sección 7: Preparación para producción

#### Prompt 10: Contenerización

```text
Add Docker support to the project:

1. Create api/Dockerfile:
   - Multi-stage build (builder + production)
   - Node 24 alpine base
   - Copy package files first, install dependencies, then copy source
   - Run prisma generate in the build stage
   - Production stage: copy the built files and production node_modules, plus prisma/ and prisma.config.ts. Keep prisma and dotenv as production dependencies, since migrations run through the Prisma CLI and the url-less datasource reads DATABASE_URL from prisma.config.ts
   - Run as non-root user
   - EXPOSE 3000 and start the app with node using the package.json start command
2. Create frontend/Dockerfile:
   - Multi-stage build (builder + nginx)
   - Node 24 alpine for building, nginx:alpine for serving
   - Build the Vite project
   - Copy dist to nginx html directory
   - Add nginx.conf that handles SPA routing (try_files to index.html)
   - EXPOSE 80
3. Create docker-compose.yml at the project root:
   - postgres service: PostgreSQL 17, volume for persistence, health check (pg_isready)
   - migration service: reuses the api image, runs prisma migrate deploy, then exits, and depends on postgres being healthy
   - api service: depends on postgres (healthy) and the migration service (completed), environment variables from .env
   - frontend service: depends on api
4. Create .dockerignore files for both api and frontend
```

#### Prompt 11: CI/CD y comprobaciones de estado

```text
Add CI/CD and production hardening:

1. Create .github/workflows/ci.yml:
   - Trigger on push to main and pull requests
   - Jobs: lint (on the frontend, which ships the Vite eslint config; the api has no lint setup), test (api), test (frontend), build
   - Use Node 24 and PostgreSQL service container for API tests
   - Cache node_modules with actions/cache
2. Add health check endpoints to the API:
   - GET /healthz - basic liveness (returns 200)
   - GET /readyz - readiness (checks database connection)
3. Add graceful shutdown to src/index.ts:
   - Listen for SIGTERM and SIGINT
   - Stop accepting new connections
   - Wait for in-flight requests to complete (5 second timeout)
   - Disconnect Prisma client
   - Exit cleanly
4. Add security hardening:
   - helmet() with sensible defaults
   - Rate limiting on auth routes (10 requests per minute) using express-rate-limit, which needs to be installed
   - CORS configuration reading allowed origin from CORS_ORIGIN env variable
```

#### Prompt 12: Instrumentación de OpenTelemetry

```text
Add OpenTelemetry instrumentation to the API:

1. Install packages: @opentelemetry/sdk-node, @opentelemetry/api, @opentelemetry/sdk-trace-node (for the samplers), @opentelemetry/auto-instrumentations-node, @opentelemetry/exporter-trace-otlp-http, @prisma/instrumentation
2. Create src/instrumentation.ts:
   - Use NodeSDK with the OTLP HTTP trace exporter
   - Configure auto-instrumentations but disable fs instrumentation (too noisy)
   - Add PrismaInstrumentation
   - Use ParentBasedSampler wrapping TraceIdRatioBasedSampler at 0.1 (10%)
   - Filter health check routes (/healthz, /readyz) from traces
   - Service name comes from OTEL_SERVICE_NAME env var
3. Update api/package.json dev and start scripts:
   - dev runs through tsx, so it loads --import ./src/instrumentation.ts directly
   - start runs the compiled output with plain node, so it loads the built file --import ./dist/instrumentation.js (the production image ships the compiled dist, not the .ts source, so the start script must point at the built file)
4. Add otel-lgtm service to docker-compose.yml:
   - Image: grafana/otel-lgtm
   - Ports: 3001:3000 (Grafana), 4318:4318 (OTLP HTTP)
   - API sends telemetry to http://otel-lgtm:4318
5. Add OTEL_EXPORTER_OTLP_ENDPOINT to the API service environment in docker-compose
```

#### Prompt 13: Revisión y refactorización

```text
Review the whole project for production readiness and fix what is safe to fix:

1. Run the full test suite in api and frontend, and fix any failures.
2. Check the auth code. Refresh rotation must delete the old token, login must return one generic error for both a wrong email and a wrong password, no endpoint may return the password hash, and access tokens must verify expiry.
3. Confirm every write route validates input with Zod and enforces an ownership or role check.
4. Run npm audit in both packages and report any high-severity advisories.

Report the findings as a checklist. Fix the mechanical issues yourself, and list anything that needs a human decision instead of changing it.
```

---

### Sección 8: Patrones avanzados de Claude Code

- **Skills y plugins**: Las skills son archivos markdown (`.claude/skills/<name>/SKILL.md`) con instrucciones que Claude invoca bajo demanda o mediante comandos slash. Los plugins agrupan skills, hooks y servidores MCP para compartirlos en equipo.
- **Orquestación multi-agente**: Permite que un agente principal delegue tareas independientes (investigación de código o refactorización paralela en worktrees de Git) a sub-agentes sin saturar la ventana de contexto principal.
- **Claude Agent SDK**: Permite integrar agentes de IA programáticamente en Node.js/TypeScript o flujos de CI/CD para revisiones de código automatizadas:

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk"; const diff = await getDiffFromGitHub(prNumber); const response = query({ prompt: `Review the following diff for: - Security issues in auth code - Missing error handling - Inconsistent naming conventions Report as a markdown checklist. ${diff}`, options: { model: "claude-sonnet-4-6", allowedTools: ["Read", "Grep", "Glob"], }, }); let review = ""; for await (const message of response) { if (message.type === "result" && message.subtype === "success") { review = message.result; } } await postReviewComment(prNumber, review);
```

---

### Sección 9: Lecciones aprendidas: dónde brilla la IA y dónde se queda corta

#### Qué hace bien la IA

- **Código repetitivo y andamiaje**: Configuración inicial, esquemas de Prisma, Dockerfiles multi-etapa, flujos de GitHub Actions.
- **Repetición de patrones**: Rutas CRUD, slices de Redux, pruebas unitarias repetitivas.
- **Documentación y comentarios**: JSDoc, READMEs y explicaciones técnicas.
- **Refactorización mecánica**: Renombrado de variables en múltiples archivos o migraciones de sintaxis.

#### Qué requiere juicio humano

- **Decisiones de seguridad**: Verificación de rotación de tokens, prevención de fugas de información en errores y parámetros de hashing.
- **Decisiones de arquitectura**: Elección entre monorrepositorio o microservicios, REST frente a GraphQL, Redux frente a React Query.
- **Lógica de negocio**: Reglas específicas del dominio y requisitos regulatorios.
- **Compromisos de rendimiento**: Elección entre paginación por cursor o por desplazamiento, indexación de bases de datos.

#### La lista de verificación de revisión de seguridad

- [ ] **Validación de entrada**: ¿Cada endpoint valida sus entradas con Zod antes de procesar?
- [ ] **Autenticación**: ¿Los tokens expiran correctamente? ¿La rotación de refresh tokens elimina el token anterior?
- [ ] **Autorización**: ¿Los usuarios solo pueden acceder a sus propios recursos? ¿Las rutas administrativas están restringidas?
- [ ] **Inyección SQL**: ¿Prisma gestiona todas las consultas sin concatenación manual de cadenas?
- [ ] **XSS**: ¿Las entradas de usuario están saneadas?
- [ ] **CORS**: ¿El origen permitido está configurado estrictamente para producción?
- [ ] **Limitación de tasa**: ¿Los endpoints críticos (`/login`, `/register`) tienen rate limiting?
- [ ] **Mensajes de error**: ¿Las respuestas de error evitan filtrar trazas de pila o existencia de usuarios?
- [ ] **Dependencias**: ¿`npm audit` está libre de vulnerabilidades críticas?
- [ ] **Secretos**: ¿Las claves de API y secretos JWT provienen exclusivamente de variables de entorno?

---

### Sección: Resumen

En este capítulo reconstruimos todo el proyecto de los Capítulos 8 al 14 utilizando un agente de codificación de IA (Claude Code).

Los factores clave de éxito no fueron trucos de prompts, sino la disciplina de ingeniería:
1. Un archivo `CLAUDE.md` conciso con convenciones claras.
2. Un servidor MCP para dar visibilidad directa sobre la base de datos PostgreSQL.
3. Hooks para garantizar formateo determinista con Prettier.
4. Una **especificación técnica completa** (`SPEC.md`) antes de escribir código.
5. Una secuencia de **prompts modulares y enfocados** con puntos de verificación de pruebas y revisión de seguridad en cada etapa.

La IA acelera la escritura mecánica de código, pero el conocimiento fundamental adquirido en los capítulos anteriores es lo que le permite actuar como arquitecto, tomar decisiones de diseño correctas y auditar el código generado para llevarlo a producción con total confianza.
