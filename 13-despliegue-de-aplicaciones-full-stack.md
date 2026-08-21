# Parte 4: Desarrollo de la Aplicación Full-Stack

## Capítulo 13: Despliegue de aplicaciones Full-Stack

### Sección: Introducción

Hasta ahora, hemos construido una aplicación completa con un frontend de React, una API de Express con TypeScript y una base de datos PostgreSQL gestionada mediante Prisma. Todo funciona perfectamente en nuestra máquina de desarrollo, pero una aplicación que solo se ejecuta en `localhost` sigue siendo solo un prototipo. Ponerla frente a usuarios reales es un problema diferente, y de eso se trata este capítulo.

En este capítulo, llevaremos nuestro proyecto de *"funciona en mi máquina"* a *"funciona para todos"*. Contenerizaremos la aplicación con Docker y Podman, automatizaremos la canalización de compilación y pruebas con GitHub Actions y la desplegaremos en una plataforma en la nube. A lo largo del camino, abordaremos las preocupaciones de producción que separan un proyecto de pasatiempo de uno profesional: gestión del entorno, comprobaciones de estado (*health checks*), apagado elegante (*graceful shutdown*), migraciones de bases de datos y HTTPS.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de la mentalidad de producción
- Preparación de nuestra aplicación para producción
- Contenerización con Docker y Podman
- Orquestación con Docker Compose
- Automatización con CI/CD (GitHub Actions)
- Despliegue en la nube
- Gestión de bases de datos de producción
- Lista de verificación de seguridad de producción
- Escalado con Kubernetes y más allá
- Operaciones posteriores al despliegue

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe haber completado el proyecto de los Capítulos 10 a 12. También necesitará tener instalado y en ejecución **Docker Desktop** o **Podman Desktop**, una cuenta de **GitHub** (el nivel gratuito es suficiente) y una cuenta de **Railway** o **Render**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código de la carpeta `Chap13`.

---

### Sección 1: Comprensión de la mentalidad de producción

Antes de comenzar a desplegar nada, demos un paso atrás y hagamos una pregunta simple: ¿Qué significa realmente "producción"? Podría pensar que solo significa "el servidor donde se conectan los usuarios". Pero la brecha entre un entorno de desarrollo y uno de producción es mucho más amplia que eso.

#### Desarrollo frente a producción

Piense en cómo hemos estado trabajando hasta ahora. Ejecutamos nuestra API de Express con `tsx` para recarga en caliente (*hot reloading*). Iniciamos React con el servidor de desarrollo de Vite. Vemos trazas de pila completas (*stack traces*) en la consola. Tenemos un único usuario (nosotros mismos) y todo se ejecuta en `localhost`.

Ahora imagine la misma aplicación en producción: se bloquea a las 3 de la madrugada y alguien tiene que reiniciarla. Un usuario encuentra un error y ve un seguimiento de pila con las rutas de sus archivos internos. La base de datos que manejaba cómodamente una sola conexión de repente recibe 500.

La producción es un mundo completamente diferente. Servimos paquetes optimizados y minificados, ocultamos detalles de errores internos a los usuarios, manejamos cientos o miles de usuarios concurrentes, requerimos HTTPS (porque los navegadores modernos bloquean muchas características sin él) y, cuando algo sale mal, el sistema debe recuperarse por sí solo.

| Preocupación | Desarrollo | Producción |
| :--- | :--- | :--- |
| **Manejo de errores** | Trazas de pila completas, registro detallado | Mensajes de error genéricos a usuarios, registros detallados internamente |
| **Variables de entorno** | Archivo `.env` con valores predeterminados | Secretos gestionados por la plataforma, nunca en control de código fuente |
| **Conexiones a BD** | Conexión única, reinicios libres | Agrupación de conexiones (*connection pooling*), apagado elegante |
| **Servicio de activos** | Servidor de desarrollo Vite con HMR | Servidor web o CDN que entrega archivos estáticos minificados |
| **Gestión de procesos** | Inicio/parada manual con `tsx` | Reinicio automático, comprobaciones de estado, despliegues sin tiempo de inactividad |
| **Observabilidad** | Registros en consola (`console.log`) | Registros estructurados, métricas, alertas |
| **Manejo de fallos** | Reinicio manual | Recuperación automatizada |
| **HTTPS** | No necesario (`localhost`) | Obligatorio por seguridad, SEO y funciones del navegador |

*Tabla 13.1 – Desarrollo frente a producción*

#### ¿Qué implica realmente el "despliegue"?

El despliegue es una canalización (*pipeline*) con múltiples etapas:
1. **Compilar**: Compilamos TypeScript a JavaScript y empaquetamos el frontend de React.
2. **Probar**: Ejecutamos pruebas para asegurarnos de que nada esté roto.
3. **Empaquetar**: Empaquetamos la aplicación, generalmente como una imagen de Docker.
4. **Enviar**: Enviamos el paquete a un registro de contenedores y lo desplegamos en nuestra plataforma.
5. **Ejecutar**: Iniciamos los contenedores, ejecutamos migraciones de bases de datos y verificamos los puntos de conexión de estado.
6. **Monitorear**: Supervisamos el estado mediante comprobaciones de estado y registros estructurados.

#### El panorama del despliegue moderno

- **PaaS (Plataforma como Servicio)**: Incluye plataformas como Railway, Render, Fly.io y Heroku. Usted envía su código y la plataforma maneja el resto.
- **Plataformas de contenedores en VPS**: Ejecutar Docker en un VPS de DigitalOcean, Hetzner o AWS Lightsail. Ofrece más control pero requiere administrar el servidor, las redes y los certificados SSL.
- **Plataformas Serverless**: Como Vercel para frontends o AWS Lambda para APIs.
- **VPS tradicional**: SSH en un servidor, instalación de Node y ejecución con PM2.

Para el aprendizaje, recomendamos **Docker** como mecanismo de empaquetado y **PaaS** para el despliegue real.

---

### Sección 2: Preparación de nuestra aplicación para producción

#### Configuración del entorno

Cree un módulo de configuración centralizado en `src/config.ts`:

```typescript
const requiredEnvVars = ['DATABASE_URL'] as const; for (const envVar of requiredEnvVars) { if (!process.env[envVar]) { console.error(`Missing required environment variable: ${envVar}`); process.exit(1); } } const port = Number(process.env.PORT ?? 3000); if (!Number.isInteger(port) || port <= 0 || port > 65535) { console.error('PORT must be an integer between 1 and 65535'); process.exit(1); } export const config = { port, nodeEnv: process.env.NODE_ENV || 'development', databaseUrl: process.env.DATABASE_URL!, corsOrigin: process.env.CORS_ORIGIN || 'http://localhost:5173', logLevel: process.env.LOG_LEVEL || 'debug', } as const;
```

Cree un archivo `.env.example` en la raíz del proyecto:

```env
DATABASE_URL=postgresql://myapp:secret@localhost:5432/myapp NODE_ENV=development PORT=3000 CORS_ORIGIN=http://localhost:5173 LOG_LEVEL=debug
```

> [!CAUTION]
> Nunca confirme su archivo `.env` real en Git. Solo confirme `.env.example` con valores de muestra.

#### Puntos de conexión de verificación de estado

Cree `src/routes/healthRoutes.ts`:

```typescript
import { Router } from 'express'; import { prisma } from '../db.js'; const router = Router(); router.get('/healthz', (_req, res) => { res.status(200).json({ status: 'ok' }); }); router.get('/readyz', async (_req, res) => { try { await prisma.$queryRaw`SELECT 1`; res.status(200).json({ status: 'ready' }); } catch { res.status(503).json({ status: 'not ready' }); } }); export default router;
```

- `/healthz` (**liveness**): Comprueba si el proceso está en ejecución (devuelve 200).
- `/readyz` (**readiness**): Comprueba si la instancia puede atender solicitudes ejecutando `SELECT 1` en la base de datos (devuelve 503 si la base de datos no está disponible).

Registre estas rutas en `src/app.ts` antes del middleware de autenticación:

```typescript
import healthRoutes from './routes/healthRoutes.js'; // Health checks first, before any auth middleware app.use(healthRoutes);
```

#### Apagado elegante (Graceful Shutdown)

Actualice `src/index.ts` para manejar las señales `SIGTERM` y `SIGINT`:

```typescript
import { config } from './config.js'; import { app } from './app.js'; import { prisma } from './db.js'; const server = app.listen(config.port, () => { console.log(`Server running on port ${config.port}`); }); let shuttingDown = false; const SHUTDOWN_TIMEOUT_MS = 10_000; async function gracefulShutdown(signal: string) { if (shuttingDown) { return; } shuttingDown = true; console.log(`${signal} received. Starting graceful shutdown...`); const forceExit = setTimeout(() => { console.error('Forced shutdown after timeout.'); process.exit(1); }, SHUTDOWN_TIMEOUT_MS); server.close(async () => { try { await prisma.$disconnect(); console.log('Database connection closed.'); clearTimeout(forceExit); process.exit(0); } catch (error) { console.error('Error during shutdown:', error); process.exit(1); } }); server.closeIdleConnections(); } process.on('SIGTERM', () => gracefulShutdown('SIGTERM')); process.on('SIGINT', () => gracefulShutdown('SIGINT'));
```

#### Registro de logs en producción

Instale `pino` y `pino-http`:

```bash
npm install pino pino-http
```

Cree `src/logger.ts`:

```typescript
// src/logger.ts import { pino } from 'pino'; import { config } from './config.js'; export const logger = pino({ level: config.logLevel, redact: ['req.headers.authorization', 'req.headers.cookie', '*.password'], transport: config.nodeEnv === 'development' ? { target: 'pino-pretty' } : undefined, });
```

Integre el middleware en `src/app.ts`:

```typescript
// src/app.ts import { pinoHttp } from 'pino-http'; import { logger } from './logger.js'; app.use(pinoHttp({ logger }));
```

#### Compilación para producción

Asegúrese de que `tsconfig.json` tenga la configuración de salida correcta:

```json
{ "compilerOptions": { "target": "ES2023", "module": "NodeNext", "moduleResolution": "NodeNext", "outDir": "./dist", "rootDir": "./src", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "sourceMap": true }, "include": ["src/**/*"], "exclude": ["node_modules", "dist", "**/*.test.ts"] }
```

Actualice los scripts en `package.json`:

```json
{ "scripts": { "dev": "tsx watch src/index.ts", "build": "tsc", "start": "node dist/index.js", "test": "vitest run" } }
```

---

### Sección 3: Contenerización con Docker y Podman

#### ¿Qué son los contenedores y por qué usarlos?

Un contenedor empaqueta su aplicación junto con todo lo que necesita para ejecutarse (capa de sistema de archivos mínima, tiempo de ejecución de Node.js, código de la aplicación y dependencias). Los contenedores comparten el kernel del host y utilizan aislamiento a nivel de sistema operativo (*namespaces* y *cgroups*).

- **Imagen**: Plantilla de solo lectura que contiene todo lo necesario para ejecutar una aplicación.
- **Contenedor**: Instancia en ejecución de una imagen.
- **Dockerfile**: Archivo de texto con las instrucciones para construir una imagen.
- **Registro**: Repositorio donde se almacenan y comparten las imágenes (Docker Hub, GitHub Container Registry).

#### Docker frente a Podman

| Característica | Docker | Podman |
| :--- | :--- | :--- |
| **Arquitectura** | Cliente-servidor (*daemon*) | Sin daemon (*daemonless*) |
| **Requiere root** | Predeterminado (*rootless* es opcional) | Sin root por defecto |
| **Compatibilidad CLI** | Original | ~95% compatible |
| **Soporte Compose** | `docker compose` (integrado) | `podman compose` |
| **Aplicación de escritorio**| Docker Desktop | Podman Desktop |
| **Licencia** | De pago para empresas grandes | Totalmente de código abierto |

*Tabla 13.2 – Docker frente a Podman: diferencias clave*

Todos los Dockerfiles y comandos de este capítulo funcionan indistintamente con `docker` o `podman`.

#### Dockerizar la API de Express

Versión inicial simple del `Dockerfile`:

```dockerfile
FROM node:24 WORKDIR /app COPY . . RUN npm install RUN npm run build CMD ["node", "dist/index.js"]
```

Construir la imagen:

```bash
docker build -t myapp-api .
```

Dockerfile multi-etapa optimizado (`Dockerfile`):

```dockerfile
# Build stage FROM node:24-alpine AS builder WORKDIR /app COPY package*.json ./ RUN npm ci COPY prisma ./prisma COPY src ./src COPY tsconfig.json ./ RUN npx prisma generate RUN npm run build # Production stage FROM node:24-alpine AS production WORKDIR /app ENV NODE_ENV=production COPY package*.json ./ RUN npm ci --omit=dev && npm cache clean --force COPY --from=builder --chown=node:node /app/dist ./dist COPY --from=builder --chown=node:node /app/prisma ./prisma USER node EXPOSE 3000 CMD ["node", "dist/index.js"]
```

Alternativa para proyectos con salida predeterminada de Prisma:

```dockerfile
RUN npm ci --omit=dev RUN ./node_modules/.bin/prisma generate RUN npm cache clean --force
```

Cree `.dockerignore`:

```text
node_modules dist .env .env.* .git *.md .vscode coverage docker-compose*.yml .gitignore .DS_Store npm-debug.log
```

#### Dockerizar el frontend de React

Cree el `Dockerfile` en la raíz del proyecto frontend:

```dockerfile
# Build stage FROM node:24-alpine AS builder WORKDIR /app COPY package*.json ./ RUN npm ci COPY . . ARG VITE_API_URL ENV VITE_API_URL=$VITE_API_URL RUN npm run build # Production stage FROM nginx:stable-alpine COPY --from=builder /app/dist /usr/share/nginx/html COPY nginx.conf /etc/nginx/conf.d/default.conf EXPOSE 80
```

Cree `nginx.conf` en la raíz del frontend:

```nginx
server { listen 80; root /usr/share/nginx/html; index index.html; gzip on; gzip_vary on; gzip_types text/css application/javascript application/json image/svg+xml; gzip_min_length 256; add_header X-Content-Type-Options "nosniff" always; add_header X-Frame-Options "DENY" always; add_header Referrer-Policy "strict-origin-when-cross-origin" always; location / { try_files $uri $uri/ /index.html; } location /assets/ { expires 1y; add_header Cache-Control "public, immutable"; } }
```

#### Depuración de compilaciones fallidas

```bash
docker build --progress=plain --no-cache -t myapp-api .
```

Inspeccionar una etapa específica:

```bash
docker build --target builder -t myapp-debug . docker run -it myapp-debug sh
```

#### Comandos esenciales de contenedores

```bash
# Build an image docker build -t myapp-api . # Build frontend with a build argument docker build -t myapp-frontend --build-arg VITE_API_URL=http://localhost:3000 . # Run a container docker run -p 3000:3000 --env-file .env myapp-api # List running containers docker ps # View container logs docker logs <container-id> # Enter a running container docker exec -it <container-id> sh # Stop a container docker stop <container-id> # List images docker images
```

---

### Sección 4: Orquestación con Docker Compose

Cree `docker-compose.yml` en la raíz del proyecto:

```yaml
services: db: image: postgres:18-alpine environment: POSTGRES_USER: myapp POSTGRES_PASSWORD: secret POSTGRES_DB: myapp volumes: - postgres_data:/var/lib/postgresql/data ports: - "5432:5432" healthcheck: test: ["CMD-SHELL", "pg_isready -U myapp -d myapp"] interval: 5s timeout: 3s retries: 5 api: build: context: ./api dockerfile: Dockerfile environment: DATABASE_URL: postgresql://myapp:secret@db:5432/myapp NODE_ENV: production PORT: 3000 CORS_ORIGIN: http://localhost JWT_ACCESS_SECRET: dev-access-secret-change-me-at-least-32-chars JWT_REFRESH_SECRET: dev-refresh-secret-change-me-at-least-32-chars ports: - "3000:3000" depends_on: db: condition: service_healthy healthcheck: test: ["CMD-SHELL", "node -e \"fetch('http://localhost:3000/healthz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))\""] interval: 10s timeout: 3s retries: 5 frontend: build: context: ./frontend dockerfile: Dockerfile args: VITE_API_URL: http://localhost:3000 ports: - "80:80" depends_on: api: condition: service_healthy volumes: postgres_data:
```

#### Ejecutar la pila

```bash
docker compose up --build
```

En segundo plano:

```bash
docker compose up --build -d
```

Comandos útiles:

```bash
# View logs for a specific service docker compose logs -f api # Stop everything docker compose down # Stop and remove volumes (careful, this deletes data) docker compose down -v
```

#### Ejecutar migraciones de Prisma en Docker

Cree `scripts/start.sh` en el proyecto API:

```bash
#!/bin/sh set -e echo "Running database migrations..." ./node_modules/.bin/prisma migrate deploy echo "Starting application..." exec node dist/index.js
```

Actualice el Dockerfile de la API:

```dockerfile
COPY --chown=node:node scripts/start.sh ./scripts/start.sh RUN chmod +x ./scripts/start.sh USER node EXPOSE 3000 CMD ["./scripts/start.sh"]
```

Asegúrese de instalar `prisma` como dependencia de producción:

```bash
npm install prisma
```

```json
{ "dependencies": { "@prisma/client": "...", "prisma": "..." } }
```

Etapa final de producción del Dockerfile de la API:

```dockerfile
# Production stage FROM node:24-alpine AS production WORKDIR /app ENV NODE_ENV=production COPY package*.json ./ RUN npm ci --omit=dev && npm cache clean --force COPY --from=builder --chown=node:node /app/dist ./dist COPY --from=builder --chown=node:node /app/prisma ./prisma COPY --chown=node:node prisma.config.ts ./prisma.config.ts COPY --chown=node:node scripts/start.sh ./scripts/start.sh RUN chmod +x ./scripts/start.sh USER node EXPOSE 3000 CMD ["./scripts/start.sh"]
```

#### Archivos Compose de desarrollo frente a producción

Cree `docker-compose.override.yml`:

```yaml
# docker-compose.override.yml (development overrides) services: api: build: target: builder volumes: - ./api/src:/app/src command: npx tsx watch src/index.ts environment: NODE_ENV: development
```

---

### Sección 5: Automatización con CI/CD (GitHub Actions)

#### Fundamentos de GitHub Actions

Cree `.github/workflows/ci.yml` con el trabajo de linting y verificación de tipos:

```yaml
name: CI on: push: branches: [main] pull_request: branches: [main] jobs: lint-and-typecheck: runs-on: ubuntu-24.04 strategy: matrix: project: [api, frontend] steps: - uses: actions/checkout@v4 - uses: actions/setup-node@v4 with: node-version: 24 cache: 'npm' cache-dependency-path: ${{ matrix.project }}/package-lock.json - run: npm ci working-directory: ${{ matrix.project }} - run: npx prisma generate if: matrix.project == 'api' working-directory: ${{ matrix.project }} - run: npm run typecheck working-directory: ${{ matrix.project }}
```

Agregue el trabajo de prueba de la API (`test-api`):

```yaml
  test-api: runs-on: ubuntu-24.04 needs: lint-and-typecheck services: postgres: image: postgres:18-alpine env: POSTGRES_USER: test POSTGRES_PASSWORD: test POSTGRES_DB: testdb ports: - 5432:5432 options: >- --health-cmd "pg_isready -U test -d testdb" --health-interval 5s --health-timeout 3s --health-retries 5 steps: - uses: actions/checkout@v4 - uses: actions/setup-node@v4 with: node-version: 24 cache: 'npm' cache-dependency-path: api/package-lock.json - run: npm ci working-directory: api - run: npx prisma generate working-directory: api - run: npx prisma migrate deploy working-directory: api env: DATABASE_URL: postgresql://test:test@localhost:5432/testdb - run: npm test working-directory: api env: DATABASE_URL: postgresql://test:test@localhost:5432/testdb
```

Agregue las tareas de prueba de frontend y compilación de Docker:

```yaml
  test-frontend: runs-on: ubuntu-24.04 needs: lint-and-typecheck steps: - uses: actions/checkout@v4 - uses: actions/setup-node@v4 with: node-version: 24 cache: 'npm' cache-dependency-path: frontend/package-lock.json - run: npm ci working-directory: frontend - run: npm run build working-directory: frontend build-docker: runs-on: ubuntu-24.04 needs: [test-api, test-frontend] steps: - uses: actions/checkout@v4 - uses: docker/setup-buildx-action@v3 - name: Build API image uses: docker/build-push-action@v6 with: context: ./api push: false cache-from: type=gha cache-to: type=gha,mode=max - name: Build frontend image uses: docker/build-push-action@v6 with: context: ./frontend push: false build-args: | VITE_API_URL=http://localhost:3000 cache-from: type=gha cache-to: type=gha,mode=max
```

#### Protección de ramas

En la configuración del repositorio de GitHub (**Settings > Branches > Add rule**), active "Require status checks to pass before merging" y agregue sus tareas de CI para evitar que se fusionen cambios que rompan las pruebas.

---

### Sección 6: Despliegue en la nube

#### Elección de una plataforma

| Característica | Railway | Render | Fly.io | VPS + Docker |
| :--- | :--- | :--- | :--- | :--- |
| **Facilidad de uso** | Muy fácil | Fácil | Moderada | Manual |
| **Nivel gratuito** | Sí (créditos de prueba) | Sí (limitado) | Sí (limitado) | Depende del proveedor |
| **PostgreSQL** | Administrado, 1 clic | Administrado | Requiere configuración | Autogestionado |
| **Soporte Docker** | Sí | Sí | Sí (requerido) | Sí |
| **Despliegue automático desde Git** | Sí | Sí | Sí | Vía CI/CD |
| **Ideal para** | Inicio rápido | Costos predecibles | Baja latencia global | Control total |

*Tabla 13.3 – Opciones de plataformas en la nube*

#### Despliegue en Railway

1. Cree una cuenta en [https://railway.app](https://railway.app/) y cree un nuevo proyecto.
2. Agregue una base de datos PostgreSQL (**New Service > Database > PostgreSQL**).
3. Despliegue la API (**New Service > GitHub Repo > api**).
4. Configure las variables de entorno:

```env
DATABASE_URL -> (Railway provides this from the PostgreSQL service) NODE_ENV -> production CORS_ORIGIN -> (your frontend URL, set after deploying frontend)
```

5. Despliegue el frontend vinculando la carpeta `frontend` y pasando `VITE_API_URL`.
6. Actualice `CORS_ORIGIN` en la API con la URL generada del frontend.

#### Despliegue con Docker en un VPS (avanzado)

Ejemplo de archivo `Caddyfile` para gestión automática de SSL con Caddy:

```caddy
api.myapp.com { reverse_proxy api:3000 } app.myapp.com { reverse_proxy frontend:80 }
```

---

### Sección 7: Gestión de bases de datos de producción

#### Ejecución de migraciones en producción

Use **únicamente** `prisma migrate deploy` en producción.

#### Agrupación de conexiones (Connection Pooling)

Límite de conexiones en la cadena de conexión:

```env
DATABASE_URL="postgresql://user:pass@host:5432/db?connection_limit=5"
```

Uso con PgBouncer y migraciones directas:

```env
DATABASE_URL="postgresql://...pooled-connection..." DIRECT_DATABASE_URL="postgresql://...direct-connection..."
```

---

### Sección 8: Lista de verificación de seguridad de producción

#### Encabezados de seguridad HTTP

```bash
npm install helmet
```

```typescript
import helmet from 'helmet'; app.use(helmet());
```

#### Limitación de tasa (Rate Limiting)

```bash
npm install express-rate-limit
```

Configuración con soporte de proxies:

```typescript
app.set('trust proxy', 1);
```

```typescript
import rateLimit from 'express-rate-limit'; const apiLimiter = rateLimit({ windowMs: 15 * 60 * 1000, // 15 minutes max: 100, standardHeaders: true, legacyHeaders: false, }); app.use('/api', apiLimiter);
```

Límite estricto para autenticación:

```typescript
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 10, }); app.use('/api/auth', authLimiter);
```

#### CORS en producción

```typescript
import cors from 'cors'; app.use(cors({ origin: config.corsOrigin, credentials: true, }));
```

#### Unir el middleware de seguridad

```typescript
app.set('trust proxy', 1); app.use(helmet()); app.use(cors({ origin: config.corsOrigin, credentials: true })); // Health checks before rate limiters so platforms can poll them freely app.use(healthRoutes); app.use('/api/auth', authLimiter); app.use('/api', apiLimiter);
```

#### Seguridad de dependencias

Auditoría en GitHub Actions:

```yaml
- name: Audit dependencies run: npm audit --audit-level=high working-directory: api continue-on-error: true
```

Versión estricta:

```yaml
- name: Audit dependencies (strict) run: npm audit --audit-level=critical working-directory: api
```

---

### Sección 9: Escalado con Kubernetes y más allá

#### De Docker Compose a Kubernetes

| Docker Compose | Kubernetes |
| :--- | :--- |
| Bloque `services:` | `Deployment` + `Service` |
| `ports:` | `Service` (ClusterIP, NodePort, LoadBalancer) |
| `volumes:` | `PersistentVolumeClaim` |
| `depends_on:` | Sin equivalente directo (usar *readiness probes*) |
| `docker-compose.yml` | Múltiples manifiestos YAML o un Chart de Helm |
| Máquina única | Clúster de máquinas |

*Tabla 13.4 – Conceptos de Docker Compose y sus equivalentes en Kubernetes*

Manifiesto de Kubernetes para la API (`Deployment`):

```yaml
apiVersion: apps/v1 kind: Deployment metadata: name: api spec: replicas: 2 selector: matchLabels: app: api template: metadata: labels: app: api spec: containers: - name: api image: ghcr.io/yourname/myapp-api:latest ports: - containerPort: 3000 resources: requests: cpu: "100m" memory: "128Mi" limits: cpu: "500m" memory: "512Mi" env: - name: DATABASE_URL valueFrom: secretKeyRef: name: db-credentials key: url readinessProbe: httpGet: path: /readyz port: 3000 initialDelaySeconds: 5 periodSeconds: 10 livenessProbe: httpGet: path: /healthz port: 3000 initialDelaySeconds: 10 periodSeconds: 30
```

Secreto de Kubernetes (`Secret`):

```yaml
apiVersion: v1 kind: Secret metadata: name: db-credentials type: Opaque stringData: url: postgresql://user:password@host:5432/db
```

#### Infraestructura como Código (IaC)

| Herramienta | Lenguaje | Licencia | Característica clave |
| :--- | :--- | :--- | :--- |
| **Terraform** | HCL | BSL | Líder de mercado, mayor ecosistema de proveedores |
| **OpenTofu** | HCL | MPL 2.0 | Fork de código abierto de Terraform bajo la Linux Foundation |
| **Pulumi** | TypeScript, Python, Go, C#, Java | Apache 2.0 | Escriba infraestructura en su lenguaje de desarrollo |

*Tabla 13.5 – Herramientas de Infraestructura como Código*

Ejemplo con **Terraform**:

```hcl
resource "aws_instance" "api" { ami = "ami-xxxxxxxxxxxxxxxxx" instance_type = "t3.micro" tags = { Name = "myapp-api" } }
```

Ejemplo con **Pulumi** en TypeScript:

```typescript
import * as aws from "@pulumi/aws"; const api = new aws.ec2.Instance("api", { ami: "ami-xxxxxxxxxxxxxxxxx", instanceType: "t3.micro", tags: { Name: "myapp-api" }, });
```

---

### Sección 10: Operaciones posteriores al despliegue

#### Problemas comunes de producción

- **La aplicación se bloquea al inicio**: Verifique las variables de entorno (`DATABASE_URL`).
- **Tiempos de espera agotados (*timeouts*)**: Verifique el agotamiento del grupo de conexiones a la base de datos.
- **Página en blanco en el frontend**: `VITE_API_URL` incorrecta al compilar, falta de la regla `try_files` en Nginx o problemas de CORS.

#### Conciencia de costos

| Plataforma | Qué despliega | Costo mensual aproximado |
| :--- | :--- | :--- |
| **Railway (Hobby)** | API + PostgreSQL, basado en uso | Base de $5 más uso (~$10–20) |
| **Render** | API en Starter (512 MB) + Postgres Basic + sitio estático gratuito | Alrededor de $14 |
| **Fly.io** | `shared-cpu-1x` (256–512 MB) API + Postgres, basado en uso | ~$2–6 más base de datos |
| **VPS (Hetzner)** | Toda la pila en un solo servidor con Docker Compose | ~€4–8 (autogestionado) |

*Tabla 13.6 – Costos mensuales aproximados por plataforma para un despliegue siempre activo*

---

### Sección: Resumen

Este capítulo llevó nuestra aplicación de *"funciona en mi máquina"* a *"funciona para todos"*. A lo largo del camino, la aplicación incorporó comprobaciones de estado, apagado elegante, registros estructurados y una configuración de entorno adecuada. Docker y Podman empaquetaron todo en imágenes de contenedor pequeñas y reproducibles. Docker Compose unió la pila completa localmente. GitHub Actions automatizó todo el ciclo de prueba, compilación y despliegue. Un despliegue PaaS nos brindó una aplicación activa con HTTPS en cuestión de minutos.

En el lado de la base de datos, `prisma migrate deploy`, la agrupación de conexiones y el patrón de migración *expand-contract* abordaron los errores más comunes de producción. El refuerzo de la seguridad con Helmet, limitación de tasa y configuración adecuada de CORS cubrió los elementos esenciales. Se presentaron brevemente Kubernetes, Infraestructura como Código y Microsoft Aspire para cuando el proyecto supere un único despliegue PaaS.

Comience de forma simple, automatice temprano y agregue complejidad solo cuando su escala realmente lo requiera.
