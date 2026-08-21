# Parte 4: Desarrollo de la Aplicación Full-Stack

## Capítulo 14: Monitoreo y observabilidad

### Sección: Introducción

En el capítulo anterior, desplegamos nuestra aplicación en producción. Agregamos puntos de conexión de verificación de estado (*health check endpoints*), registro estructurado y apagado elegante (*graceful shutdown*). La aplicación está activa, los usuarios se están conectando y todo parece estar bien. Pero, ¿cómo sabe realmente que está bien?

En este momento, la única forma de saber si algo anda mal es cuando un usuario se queja o cuando falla una comprobación de estado. Para entonces, el daño ya está hecho. ¿Qué pasaría si pudiera ver el interior de su aplicación en ejecución, seguir una sola solicitud a medida que viaja desde el navegador a través de Express hacia Prisma y hasta PostgreSQL, y detectar una consulta lenta antes de que se convierta en un tiempo de espera agotado (*timeout*)?

De eso se trata este capítulo. Comenzaremos entendiendo la diferencia entre monitoreo y observabilidad, dos términos que a menudo se usan indistintamente pero significan cosas muy diferentes. Luego configuraremos **OpenTelemetry**, un marco de observabilidad neutral respecto al proveedor y ampliamente adoptado para recopilar datos de telemetría, y lo conectaremos a una pila local de **Grafana** donde podremos ver en tiempo real lo que hace nuestra aplicación.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de monitoreo frente a observabilidad
- Los tres pilares de la observabilidad
- Introducción a OpenTelemetry
- Adición de OpenTelemetry a nuestro proyecto
- Exploración de trazas en Grafana
- Consideraciones de producción

---

### Sección: Requisitos técnicos

Para seguir este capítulo, debe haber completado la configuración de despliegue del [Capítulo 13](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/13-despliegue-de-aplicaciones-full-stack.md). Necesitará tener instalado y en ejecución **Docker Desktop** o **Podman Desktop**, ya que utilizaremos Docker Compose para ejecutar la pila de observabilidad junto con nuestra aplicación.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código de la carpeta `Chap14`.

---

### Sección 1: Comprensión de monitoreo frente a observabilidad

Antes de configurar nada, resulta útil aclarar dos términos que se utilizan con frecuencia.

#### Monitoreo

El monitoreo responde a una pregunta sencilla: **si el sistema está funcionando**. Comprueba condiciones conocidas y le alerta cuando algo cruza un umbral. Los puntos de conexión de comprobación de estado que creamos en el [Capítulo 13](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/13-despliegue-de-aplicaciones-full-stack.md) son un ejemplo perfecto de monitoreo: `/healthz` indica si el proceso está activo y `/readyz` indica si la base de datos es accesible. Un panel que muestra el uso de la CPU, el consumo de memoria y los tiempos de respuesta es monitoreo. Una alerta que se activa cuando la tasa de error supera el 5% es monitoreo.

El monitoreo funciona bien para problemas conocidos. Usted decide de antemano qué medir y qué umbrales deben activar una alerta. Si su base de datos se cae, la comprobación de preparación falla, la alerta se activa y usted sabe exactamente qué sucedió.

Pero, ¿qué pasa con los problemas que no anticipó?

#### Observabilidad

La observabilidad es la capacidad de **comprender el estado interno de su aplicación examinando los datos que produce**, sin tener que desplegar código nuevo ni agregar comprobaciones nuevas.

En la práctica, la diferencia es la siguiente:
- El monitoreo le dice: *"el tiempo de respuesta de la API saltó de 50 ms a 800 ms a las 14:32"*.
- La observabilidad le permite preguntar: *"¿qué endpoint se volvió más lento y qué consulta de base de datos específica es responsable de ello?"*.

No necesitó predecir ese escenario de fallo específico. Los datos de telemetría ya estaban allí, esperando a que hiciera la pregunta correcta.

| Aspecto | Monitoreo | Observabilidad |
| :--- | :--- | :--- |
| **Pregunta** | ¿Está funcionando? | ¿Por qué no está funcionando? |
| **Enfoque** | Comprobaciones y umbrales predefinidos | Explorar datos para encontrar problemas desconocidos |
| **Datos** | Métricas, tiempo de actividad, comprobaciones de estado | Registros, métricas y trazas combinados |
| **Cuándo ayuda** | Modos de fallo conocidos | Fallos desconocidos o inesperados |
| **Ejemplo** | La tasa de error supera el 5% | Los errores provienen de un endpoint, causados por el timeout de una consulta específica en filas creadas tras la migración |

*Tabla 14.1 – Monitoreo frente a observabilidad*

Se necesitan ambos: el monitoreo detecta los problemas que puede predecir y la observabilidad le ayuda a depurar los que no puede.

---

### Sección 2: Los tres pilares de la observabilidad

La observabilidad se basa en tres tipos de datos de telemetría, comúnmente llamados los **tres pilares**.

#### Registros (Logs)

Los registros son registros de eventos. Cada vez que sucede algo digno de mención en su aplicación, escribe una entrada de registro. Ya sentamos las bases para esto en el [Capítulo 13](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/13-despliegue-de-aplicaciones-full-stack.md) con el registro estructurado JSON.

Una entrada de registro estructurada tiene este aspecto:

```json
{ "level": "error", "timestamp": "2026-05-13T14:32:01.234Z", "message": "Failed to create order", "service": "api", "userId": "usr_abc123", "orderId": "ord_xyz789", "error": "Connection timeout after 5000ms", "traceId": "4bf92f3577b34da6a3ce929d0e0e4736" }
```

El campo `traceId` conecta esta entrada de registro con una traza de solicitud específica. Función auxiliar para extraer campos de traza del contexto activo:

```typescript
import { context, trace } from '@opentelemetry/api'; function getTraceFields() { const span = trace.getSpan(context.active()); const ctx = span?.spanContext(); return ctx ? { traceId: ctx.traceId, spanId: ctx.spanId } : {}; }
```

Uso con el registrador:

```typescript
logger.error({ ...getTraceFields(), err: error, orderCreated: false, }, 'Failed to create order');
```

> [!TIP]
> Incluya suficiente contexto para reconstruir lo sucedido sin filtrar datos confidenciales (evite contraseñas, correos electrónicos, tokens, datos de pago o cuerpos completos de solicitudes).

#### Métricas: ¿cuánto y qué tan rápido?

Las métricas son medidas numéricas recopiladas a lo largo del tiempo. A diferencia de los registros, que capturan eventos individuales, las métricas agregan datos en números que muestran tendencias y patrones (recuento de solicitudes, tasa de errores, distribución de latencia en los percentiles p50, p95 y p99).

El marco **RED**:
- **Rate**: Tasa (solicitudes por segundo).
- **Errors**: Errores (solicitudes fallidas por segundo).
- **Duration**: Duración (tiempo que tardan las solicitudes).

#### Trazas (Traces)

Una traza sigue una sola solicitud a medida que se mueve a través de su sistema, capturando el recorrido como una serie de **spans** (intervalos). Cada span representa una operación:

```text
[Trace: 4bf92f3577b34da6] | |-- HTTP POST /api/orders (245ms) | |-- express.middleware (2ms) | |-- prisma:client:operation - order.create (198ms) | | | |-- prisma:engine:query - INSERT INTO "Order"... (185ms) | |-- express.response (3ms)
```

Cada span tiene una hora de inicio, una duración, un span padre (creando la estructura de árbol) y atributos (método HTTP, URL, código de estado, consulta SQL). El `traceId` vincula todos los spans, incluso a través de límites de servicios.

#### El poder de la correlación

Cuando un registro incluye un `traceId`, puede hacer clic en ese ID y ver la traza completa de la solicitud. Cuando una traza muestra un span lento, puede saltar a las métricas de esa ventana de tiempo para ver si fue un evento aislado o parte de un patrón mayor.

---

### Sección 3: Introducción a OpenTelemetry

#### ¿Qué es OpenTelemetry?

**OpenTelemetry** (**OTel**) es un marco de observabilidad de código abierto mantenido bajo la **CNCF** (Cloud Native Computing Foundation) que proporciona un conjunto único de APIs, SDKs y herramientas para generar datos de telemetría sin depender de un proveedor específico (*vendor-neutral*).

#### Cómo funciona OTel

La arquitectura tiene tres capas:
1. **La aplicación**: Utiliza el SDK de OTel con auto-instrumentación para capturar solicitudes HTTP, rutas de Express y consultas de base de datos.
2. **El OTel Collector**: Proceso independiente que recibe datos de telemetría de su aplicación, los procesa (agrupación por lotes, filtrado, muestreo) y los reenvía a los backends de almacenamiento.
3. **El backend**: Almacena y visualiza los datos (pila Grafana con Loki, Grafana, Tempo y Mimir; o servicios en la nube como Honeycomb o Datadog).

Para el desarrollo local, utilizaremos la imagen Docker `grafana/otel-lgtm`, que agrupa Loki (logs), Grafana (paneles), Tempo (trazas), Prometheus (métricas) y un OTel Collector en un solo contenedor.

#### El ecosistema OTel para Node.js

| Paquete | Propósito |
| :--- | :--- |
| `@opentelemetry/api` | API principal, dependencia para Prisma y spans personalizados |
| `@opentelemetry/sdk-node` | Punto de entrada principal del SDK |
| `@opentelemetry/sdk-metrics` | Proveedor de métricas utilizado por el lector periódico de métricas |
| `@opentelemetry/sdk-trace-base` | Muestreadores (*samplers*) |
| `@opentelemetry/instrumentation` | Proporciona el hook del cargador ESM utilizado por la auto-instrumentación |
| `@opentelemetry/auto-instrumentations-node` | Auto-instrumenta Express, HTTP, `pg` y más |
| `@opentelemetry/exporter-trace-otlp-proto` | Envía trazas a un Collector a través de OTLP |
| `@opentelemetry/exporter-metrics-otlp-proto` | Envía métricas a un Collector a través de OTLP |
| `@prisma/instrumentation` | Agrega spans de consultas de Prisma a las trazas |

*Tabla 14.2 – Paquetes de OpenTelemetry utilizados en este capítulo*

---

### Sección 4: Adición de OpenTelemetry a nuestro proyecto

#### Instalación de los paquetes

Instale los paquetes en el proyecto API:

```bash
npm install @opentelemetry/api \ @opentelemetry/sdk-node \ @opentelemetry/sdk-metrics \ @opentelemetry/sdk-trace-base \ @opentelemetry/instrumentation \ @opentelemetry/auto-instrumentations-node \ @opentelemetry/exporter-trace-otlp-proto \ @opentelemetry/exporter-metrics-otlp-proto \ @prisma/instrumentation
```

#### Creación del archivo de instrumentación

Cree `src/instrumentation.ts` en el proyecto API:

```typescript
import { NodeSDK } from '@opentelemetry/sdk-node'; import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node'; import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto'; import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-proto'; import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics'; import { PrismaInstrumentation } from '@prisma/instrumentation'; const sdk = new NodeSDK({ traceExporter: new OTLPTraceExporter(), metricReader: new PeriodicExportingMetricReader({ exporter: new OTLPMetricExporter(), }),
```

Configuración de instrumentaciones y filtros de comprobaciones de estado:

```typescript
instrumentations: [ getNodeAutoInstrumentations({ '@opentelemetry/instrumentation-fs': { enabled: false }, '@opentelemetry/instrumentation-http': { ignoreIncomingRequestHook: (req) => { const url = req.url ?? ''; return url.startsWith('/healthz') || url.startsWith('/readyz'); }, }, }), new PrismaInstrumentation(), ], }); sdk.start();
```

Manejadores de apagado:

```typescript
process.once('SIGTERM', async () => { try { await sdk.shutdown(); } catch (error) { console.error('Error shutting down OpenTelemetry', error); } }); process.once('SIGINT', async () => { try { await sdk.shutdown(); } catch (error) { console.error('Error shutting down OpenTelemetry', error); } });
```

#### Carga de la instrumentación antes de que se ejecute la aplicación

> [!IMPORTANT]
> El archivo de instrumentación debe cargarse **antes** que el código de su aplicación para que OTel pueda parchear los módulos de las bibliotecas (`express`, `pg`) en el momento de la importación.

Actualice los scripts en `package.json`:

```json
{ "scripts": { "dev": "tsx --import ./src/instrumentation.ts watch src/index.ts", "build": "tsc", "start": "node --experimental-loader=@opentelemetry/instrumentation/hook.mjs --import ./dist/instrumentation.js dist/index.js", "test": "vitest run" } }
```

Alternativa en CommonJS:

```json
{ "scripts": { "start": "node --require ./dist/instrumentation.js dist/index.js" } }
```

Actualice `scripts/start.sh`:

```bash
#!/bin/sh set -e echo "Running database migrations..." ./node_modules/.bin/prisma migrate deploy echo "Starting application..." exec node \ --experimental-loader=@opentelemetry/instrumentation/hook.mjs \ --import ./dist/instrumentation.js \ dist/index.js
```

#### Adición de la pila de observabilidad a Docker Compose

Actualice `docker-compose.yml`:

```yaml
services: otel-stack: image: grafana/otel-lgtm:0.28.0 ports: - "3001:3000" # Grafana UI expose: - "4317" # OTLP gRPC (internal only) - "4318" # OTLP HTTP (internal only) volumes: - grafana_data:/data db: # same as [Chapter 13](https://subscription.packtpub.com/book/web-development/9781803235776/13) (healthcheck included) api: build: context: ./api dockerfile: Dockerfile environment: DATABASE_URL: postgresql://myapp:secret@db:5432/myapp NODE_ENV: production PORT: 3000 CORS_ORIGIN: http://localhost OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-stack:4318 OTEL_SERVICE_NAME: api ports: - "3000:3000" depends_on: db: condition: service_healthy frontend: # same as [Chapter 13](https://subscription.packtpub.com/book/web-development/9781803235776/13) volumes: postgres_data: grafana_data:
```

Si ejecuta la API fuera de Docker durante el desarrollo local:

```yaml
ports: - "3001:3000" - "127.0.0.1:4318:4318"
```

Inicie la pila y genere tráfico:

```bash
docker compose up --build
```

```bash
curl http://localhost:3000/healthz curl http://localhost:3000/api/users curl http://localhost:3000/api/users curl http://localhost:3000/api/users
```

Abra `http://localhost:3001` en su navegador (credenciales por defecto: `admin` / `admin`).

---

### Sección 5: Exploración de trazas en Grafana

#### Encontrar su primera traza

1. En Grafana, haga clic en el menú y seleccione **Explore**.
2. Seleccione **Tempo** como fuente de datos.
3. En el modo de consulta **Search**, haga clic en **Run query**.

> **Figura 14.1** – La lista de trazas en Grafana Tempo. Cada fila muestra una traza con el nombre del servicio, la operación, la marca de tiempo y la duración.

#### Lectura de la cascada de trazas (Trace Waterfall)

> **Figura 14.2** – La cascada de trazas para una solicitud normal `GET /api/users`. El span raíz cubre 52 ms, con los middleware `helmet` y `cors` completándose en 2 ms cada uno. El controlador de solicitudes delega en Prisma, cuya consulta a la base de datos consume la mayor parte del tiempo. El anidamiento muestra exactamente qué operación llamó a cuál.

#### Detección de un cuello de botella con inyección de fallos

Agregue un retraso artificial en la ruta de usuarios:

```typescript
router.get('/users', async (req, res) => { await new Promise(resolve => setTimeout(resolve, 800)); const users = await prisma.user.findMany(); res.json(users); });
```

Genere solicitudes:

```bash
curl http://localhost:3000/api/users curl http://localhost:3000/api/users
```

> **Figura 14.3** – El mismo endpoint tras inyectar un retraso de 800 ms. El span del controlador se extiende a 843 ms, pero los spans de Prisma se desplazan hacia la derecha y siguen tomando solo 40 ms. La gran brecha revela exactamente dónde se pierde el tiempo.

#### Contexto de traza entre servicios

Cuando la API realiza una solicitud HTTP saliente, OTel inyecta automáticamente un encabezado `traceparent` (estándar W3C Trace Context).

Para permitir la propagación de trazas desde el navegador en solicitudes CORS:

```typescript
app.use(cors({ origin: config.corsOrigin, credentials: true, allowedHeaders: [ 'Content-Type', 'Authorization', 'traceparent', 'tracestate', 'baggage', ], }));
```

---

### Sección 6: Consideraciones de producción

#### Muestreo: no rastree todo (Sampling)

En producción, el muestreo basado en la cabeza (*head-based sampling*) evita sobrecargar el almacenamiento:

```typescript
import { ParentBasedSampler, TraceIdRatioBasedSampler, } from '@opentelemetry/sdk-trace-base'; const sdk = new NodeSDK({ sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(0.1), }), // ... rest of config });
```

Configuración equivalente mediante variables de entorno:
`OTEL_TRACES_SAMPLER=parentbased_traceidratio` y `OTEL_TRACES_SAMPLER_ARG=0.1`.

#### Observabilidad del frontend

Instale los paquetes web:

```bash
npm install @opentelemetry/sdk-trace-web \ @opentelemetry/exporter-trace-otlp-http \ @opentelemetry/auto-instrumentations-web \ @opentelemetry/instrumentation \ @opentelemetry/context-zone
```

Cree `src/tracing.ts` en el frontend:

```typescript
// src/tracing.ts import { WebTracerProvider, BatchSpanProcessor } from '@opentelemetry/sdk-trace-web'; import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http'; import { ZoneContextManager } from '@opentelemetry/context-zone'; import { registerInstrumentations } from '@opentelemetry/instrumentation'; import { getWebAutoInstrumentations } from '@opentelemetry/auto-instrumentations-web'; const provider = new WebTracerProvider({ spanProcessors: [ new BatchSpanProcessor( new OTLPTraceExporter({ url: 'http://localhost:4318/v1/traces' }) ), ], }); provider.register({ contextManager: new ZoneContextManager() }); registerInstrumentations({ instrumentations: [ getWebAutoInstrumentations({ '@opentelemetry/instrumentation-fetch': { propagateTraceHeaderCorsUrls: [/http:\/\/localhost:3000/], }, }), ], });
```

#### Adición de un span personalizado

```typescript
import { SpanStatusCode, trace } from '@opentelemetry/api'; const tracer = trace.getTracer('api'); async function createOrder(input: CreateOrderInput) { return tracer.startActiveSpan('order.create', async (span) => { try { span.setAttribute('order.item_count', input.items.length); span.setAttribute('order.has_discount', Boolean(input.discountCode)); const order = await prisma.order.create({ data: input }); span.setAttribute('order.created', true); return order; } catch (error) { span.recordException(error as Error); span.setStatus({ code: SpanStatusCode.ERROR, message: 'Failed to create order', }); throw error; } finally { span.end(); } }); }
```

#### Verificación de la configuración

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| **No hay trazas en Tempo** | Instrumentación cargada después de Express | Verifique que el flag `--import` esté presente en los scripts `dev` y `start` |
| **Trazas en producción pero no en dev** | Falta `--import` en el script `dev` | Agregue `tsx --import ./src/instrumentation.ts` antes de `watch` |
| **Solo spans HTTP, sin spans de Prisma** | `@prisma/instrumentation` no registrado | Verifique que el paquete esté instalado y agregado al array `instrumentations` |
| **Errores de conexión del exportador en logs** | Endpoint incorrecto dentro de la red Docker | Use `http://otel-stack:4318` (nombre del servicio, no `localhost`) |
| **Trazas de frontend y backend separadas** | CORS no permite los encabezados de traza | Agregue `traceparent`, `tracestate` y `baggage` a `allowedHeaders` |
| **El servicio aparece como `unknown_service`** | `OTEL_SERVICE_NAME` no configurado | Agregue la variable de entorno a su archivo Compose o `.env` |
| **Spans de base de datos duplicados** | Las instrumentaciones de `pg` y Prisma están activas | Desactive `@opentelemetry/instrumentation-pg` si los spans de Prisma son suficientes |
| **Los IDs de traza no aparecen en logs** | El registrador no está enriquecido con el contexto activo | Lea `traceId` del contexto de `@opentelemetry/api` en su registrador |
| **Grafana muestra "No data"** | El contenedor `otel-stack` no está listo | Revise `docker compose logs otel-stack` y espere a que todos los componentes estén listos |
| **Las métricas no son visibles en Grafana** | Fuente de datos incorrecta o sin tráfico | Seleccione la fuente de datos Prometheus, genere tráfico y espere 60s |
| **La app ESM inicia pero faltan spans de Express** | Hook del cargador ESM no registrado | Agregue `--experimental-loader=@opentelemetry/instrumentation/hook.mjs` al comando `start` |
| **Node no encuentra `hook.mjs`** | El paquete del cargador no está instalado directamente | Instale `@opentelemetry/instrumentation` explícitamente |
| **Los datos desaparecen tras reiniciar el contenedor LGTM** | Ruta de montaje de volumen incorrecta | Monte el volumen nombrado en `/data`, no en `/var/lib/grafana` |

*Tabla 14.3 – Problemas comunes de configuración de observabilidad y cómo solucionarlos*

---

### Sección: Resumen

Comenzamos este capítulo trazando una línea clara entre monitoreo y observabilidad. El monitoreo le indica que algo anda mal. La observabilidad le ayuda a descubrir por qué. Ambos son esenciales y se complementan entre sí.

Los registros, las métricas y las trazas responden a diferentes preguntas:
- Los **registros** le dicen qué sucedió.
- Las **métricas** le dicen cuánto y qué tan rápido.
- Las **trazas** le dicen a dónde fue el tiempo.

El valor se multiplica al correlacionar los tres pilares: saltar desde una entrada de registro a su traza o desde una traza lenta a las métricas de esa ventana temporal.

**OpenTelemetry** nos brindó una instrumentación independiente del proveedor para recopilar datos de telemetría. Con un solo archivo de instrumentación y sin cambios en nuestros controladores de ruta, obtuvimos rastreo automático para rutas de Express, llamadas HTTP y consultas a la base de datos de Prisma, además de la exportación de métricas básicas. La pila **Grafana LGTM** nos permitió visualizar esas trazas localmente y seguir una solicitud desde el punto de entrada de la API hasta la consulta SQL.

Para la producción, el muestreo y la elección del backend adecuado son las decisiones clave. Comenzar con `ParentBasedSampler` al 10% y filtrar el ruido de las comprobaciones de estado permite mantener los costos y el volumen bajo control. Debido a que OTel utiliza el protocolo estándar OTLP, cambiar de backend en el futuro es solo un cambio de configuración, no una reescritura de código.
