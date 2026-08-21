# Parte 3: Desarrollo Backend con Node.js y Express

## Capítulo 11: Autenticación y autorización

### Sección: Introducción

En este capítulo, agregaremos autenticación y autorización a nuestra API de Express. En el [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md), presentamos el encabezado `Authorization` y mencionamos que "contiene información de tokens para permisos" y que lo usaríamos al crear nuestro sistema de autenticación JWT. En el [Capítulo 10](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/10-base-de-datos-y-persistencia-con-postgresql-y-prisma.md), creamos una API CRUD completa con PostgreSQL y Prisma, pero cada punto de conexión (*endpoint*) está completamente abierto. Cualquiera puede crear, leer, actualizar o eliminar cualquier dato sin identificarse. En una aplicación real, esto es un grave problema de seguridad. Necesitamos saber quién realiza cada solicitud (autenticación) y si tiene permiso para realizar la acción solicitada (autorización). Implementaremos ambos conceptos utilizando **JSON Web Tokens (JWT)**.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de la autenticación y la autorización
- Aprendizaje de cómo funcionan los tokens JWT
- Protección de contraseñas con Argon2
- Actualización de nuestro modelo de datos para la autenticación
- Creación de puntos de conexión de registro e inicio de sesión
- Protección de rutas con middleware de autenticación
- Implementación del control de acceso basado en roles
- Gestión de la actualización de tokens y cierre de sesión
- Refuerzo de la seguridad con Helmet, limitación de tasa y estrategias de almacenamiento de tokens
- Pruebas de flujos de autenticación

---

### Sección: Requisitos técnicos

Para seguir este capítulo, necesitará las mismas herramientas que hemos estado utilizando a lo largo del libro: **Node.js 24 o posterior**, **Visual Studio Code** y una **terminal**. También necesitará el proyecto Express + Prisma + PostgreSQL del [Capítulo 10](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/10-base-de-datos-y-persistencia-con-postgresql-y-prisma.md) ejecutándose con Docker o una instancia local de PostgreSQL.

Todo el código de este capítulo está disponible en el repositorio de GitHub del libro en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main) en la carpeta `Chap11`. Nuevos paquetes introducidos en este capítulo: `jose`, `argon2`, `zod`, `helmet`, `express-rate-limit` y `cookie-parser`.

---

### Sección 1: Comprensión de la autenticación y la autorización

Dos términos dominan este capítulo y a menudo se confunden.

#### Brecha de seguridad en nuestra API

Mire la API que construimos en el [Capítulo 10](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/10-base-de-datos-y-persistencia-con-postgresql-y-prisma.md). Tenemos puntos de conexión como `POST /api/v1/users` y `DELETE /api/v1/users/:id`. En este momento, cualquiera que pueda comunicarse con el servidor puede llamar a estos puntos de conexión sin hacer preguntas. Hay tres problemas con esto:

1. **Cualquiera puede leer todos los datos**: Perfiles de usuario, publicaciones privadas, todo es accesible para el mundo entero.
2. **Cualquiera puede modificar los datos**: Un visitante aleatorio puede eliminar cuentas de usuario, editar publicaciones de otras personas o ascenderse a sí mismo a administrador.
3. **No existe el concepto de identidad**: Cuando se crea una publicación, no tenemos una forma confiable de saber quién la creó. El `authorId` es solo un número que envía el cliente, y nada impide que alguien afirme ser un usuario diferente.

Las aplicaciones reales necesitan tres cosas: **verificación de identidad** (¿quién es usted?), **control de acceso** (¿tiene permitido hacer esto?) y **pistas de auditoría** (*audit trails*, ¿quién hizo qué y cuándo?). Este capítulo aborda las dos primeras.

#### Autenticación frente a autorización

- **Autenticación** (*authentication*, abreviado como **authn**): Responde a la pregunta *"¿quién es usted?"*. Es el proceso de verificar la identidad de alguien. Cuando muestra su documento de identidad en la entrada de un edificio, se está autenticando. El guardia mira la foto, mira su rostro y decide si usted es quien dice ser.
- **Autorización** (*authorization*, abreviado como **authz**): Responde a la pregunta *"¿qué puede hacer?"*. Es el proceso de verificar permisos después de que se ha establecido la identidad. Su tarjeta de acceso de empleado puede permitirle entrar al edificio, pero solo ciertos pisos son accesibles para usted. El edificio sabe quién es usted (la autenticación se realizó en la entrada) y ahora comprueba si se le permite estar en el séptimo piso (autorización).

La autenticación siempre es lo primero. No se puede autorizar a alguien a quien no se ha identificado. Si pregunto "¿puede esta persona acceder al panel de administración?", lo primero que necesito saber es quién es "esta persona".

Estos dos conceptos se mapean directamente a los códigos de estado HTTP que ya conocemos del [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md):
- Una respuesta **401 Unauthorized** significa que la autenticación falló; el servidor no sabe quién es usted porque el token falta, ha caducado o no es válido.
- Una respuesta **403 Forbidden** significa que la autorización falló; el servidor sabe exactamente quién es usted, pero no tiene permiso para realizar la acción solicitada.

Los nombres son un poco engañosos (401 dice "No autorizado" pero en realidad significa "No autenticado"), pero estos son los códigos estándar y los verá en todas partes.

> **Figura 11.1** – El flujo de autenticación. El cliente envía credenciales al punto de conexión de inicio de sesión, el servidor las verifica con la base de datos y devuelve un JWT. Las solicitudes posteriores llevan el token en el encabezado Authorization y el servidor verifica la firma sin una búsqueda en la base de datos.

#### Enfoques comunes de autenticación

Existen varias formas de autenticar usuarios en aplicaciones web:

- **Autenticación basada en sesiones** (*Session-based authentication*): Es el enfoque tradicional. El servidor crea una sesión cuando el usuario inicia sesión, almacena los datos de la sesión en la memoria o en una base de datos y le envía al cliente un ID de sesión en una cookie. En cada solicitud posterior, el cliente devuelve la cookie y el servidor busca la sesión. Este enfoque tiene estado (*stateful*), lo que significa que el servidor debe mantener el almacenamiento de sesiones y realizar búsquedas en cada solicitud.
- **Autenticación basada en tokens con JWT** (*Token-based authentication*): Es el enfoque que utilizaremos. El servidor emite un token firmado cuando el usuario inicia sesión. Este token contiene la identidad y los permisos del usuario, codificados y firmados para que no puedan ser alterados. El cliente envía este token con cada solicitud y el servidor lo verifica comprobando la firma. El servidor no necesita almacenar nada ni buscar nada. El token es autónomo (*self-contained*).
- **OAuth 2.0 y OpenID Connect**: Son protocolos para autenticación delegada. Es casi seguro que haya visto botones de "Iniciar sesión con Google" o "Continuar con GitHub" en sitios web. Se trata de OAuth 2.0 en acción. En lugar de crear otro nombre de usuario y contraseña, el usuario se autentica con un proveedor en el que ya confía y su aplicación recibe una identidad verificada de ese proveedor.

> [!NOTE]
> OAuth no reemplaza a JWT en su aplicación. Reemplaza a la contraseña. En lugar de "verificar este correo electrónico/contraseña en mi base de datos", el flujo se convierte en "Google ya verificó a esta persona, aquí está su identidad". Su servidor todavía necesita su propio sistema de tokens para solicitudes posteriores.

#### Servicios de autenticación administrados

Existe una cuarta opción: delegar todo su sistema de autenticación a un servicio administrado como Auth0, Clerk, Firebase Authentication o AWS Cognito. Estas plataformas manejan el registro, inicio de sesión, restablecimiento de contraseña, autenticación multifactor, inicios de sesión sociales y administración de tokens sin código personalizado.

Las ventajas son significativas para los equipos de producción (infraestructura de seguridad probada, certificaciones de cumplimiento como SOC 2/HIPAA y protección contra fuerza bruta sin escribir código de autenticación). Las desventajas son la introducción de una dependencia estricta de un tercero, costos potenciales de escala, menor control detallado y que no se aprende la mecánica subyacente. En este capítulo construiremos nuestro propio sistema para dominar los fundamentos.

Elegimos JWT porque es sin estado (*stateless*), lo que significa que cualquier instancia de servidor puede verificar un token sin compartir el estado de la sesión, funciona de forma nativa con APIs REST mediante el encabezado `Authorization` y es el enfoque más utilizado en el ecosistema TypeScript/Node.js.

> **Figura 11.2** – Árbol de decisiones para respuestas 401 frente a 403. Los tokens faltantes o no válidos dan como resultado un 401 (fallo de autenticación), mientras que los tokens válidos con permisos insuficientes dan como resultado un 403 (fallo de autorización).

---

### Sección 2: Aprendizaje de cómo funcionan los tokens JWT

El enfoque basado en tokens más común en el ecosistema Node.js son los **JSON Web Tokens**.

#### Estructura de un JWT

Un JWT es una cadena compuesta por tres partes separadas por puntos:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjMiLCJyb2xlIjoiVVNFUiIsImlhdCI6MTcxNDAwMDAwMCwiZXhwIjoxNzE0MDAwOTAwfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Son solo tres piezas codificadas en **Base64Url** separadas por puntos: **header** (encabezado), **payload** (carga útil) y **signature** (firma).

1. El **encabezado** declara el algoritmo y el tipo de token:

```json
{ "alg": "HS256", "typ": "JWT" }
```

Esto le indica a cualquiera que lea el token que se firmó utilizando HMAC-SHA256. El encabezado está codificado en Base64Url, no cifrado. Cualquiera puede decodificarlo.

2. La **carga útil** (*payload*) contiene declaraciones (*claims*), que son afirmaciones sobre el usuario:

```json
{ "sub": "123", "role": "USER", "iat": 1714000000, "exp": 1714000900 }
```

- La notificación `sub` (*subject*) identifica al usuario, generalmente con un ID de usuario.
- `iat` (*issued at*) y `exp` (*expiration*) son marcas de tiempo.
- `role` es una notificación personalizada que definimos nosotros mismos.

> [!WARNING]
> Las cargas útiles de JWT están codificadas en Base64Url, **no cifradas**. Cualquiera que intercepte un token puede leer su contenido. Nunca incluya información confidencial como contraseñas, números de tarjetas de crédito o secretos personales en la carga útil de un JWT. Incluya únicamente lo necesario para la identificación y la autorización (ID de usuario, rol y tiempos de expiración). La firma protege contra la manipulación, no contra la lectura.

3. La **firma** se crea tomando el encabezado codificado y la carga útil codificada, uniéndolos con un punto y firmando el resultado con una clave secreta utilizando el algoritmo especificado en el encabezado:

```text
HMACSHA256( base64UrlEncode(header) + "." + base64UrlEncode(payload), secret )
```

Esta firma es lo que hace que los JWT sean seguros. Si alguien modifica un solo carácter en el encabezado o la carga útil, la firma deja de ser válida y el servidor rechazará el token.

> **Figura 11.3** – Las tres partes de un JWT. El encabezado y la carga útil están codificados en Base64Url (legibles por cualquiera), mientras que la firma garantiza que el token no haya sido manipulado.

#### Cómo funciona la verificación

Cuando el servidor recibe una solicitud con un token, toma el encabezado y la carga útil, recalcula la firma usando su clave secreta y verifica si la firma calculada coincide con la del token. Si coinciden, el token es válido. Si no coinciden, alguien lo manipuló.

Esto significa que el servidor no necesita una búsqueda en la base de datos ni almacenamiento de sesiones para verificar un token. La clave secreta es todo lo que necesita. Esto es lo que hace que JWT sea "sin estado" (*stateless*).

#### Tokens de acceso y tokens de actualización

Si emitimos un JWT sin caducidad y es robado, el atacante tendrá acceso permanente. No podemos revocar un JWT individualmente porque no hay ninguna sesión del lado del servidor que destruir. La solución es utilizar dos tokens con diferentes tiempos de vida y propósitos:

- **Token de acceso** (*Access token*): Es de corta duración (típicamente 15 minutos). Es lo que el cliente envía con cada solicitud de API en el encabezado `Authorization: Bearer <token>`.
- **Token de actualización** (*Refresh token*): Es de larga duración (típicamente 7 días). Su único propósito es obtener un nuevo token de acceso cuando el actual caduca. Se almacena en una cookie `httpOnly` (que JavaScript no puede leer, lo que la hace resistente a ataques XSS) y solo se envía a un punto de conexión de actualización dedicado.

| Propiedad | Token de acceso (Access Token) | Token de actualización (Refresh Token) |
| :--- | :--- | :--- |
| **Vida útil** | 15 minutos | 7 días |
| **Enviado con** | Cada solicitud de API | Solo en el endpoint de actualización |
| **Almacenamiento** | Memoria de JavaScript | Cookie `httpOnly` |
| **¿Se puede revocar?** | No (caduca naturalmente) | Sí (eliminado de la base de datos) |
| **Contenido** | ID de usuario, rol | Solo ID de usuario |

*Tabla 11.1 – Diferencias entre tokens de acceso y tokens de actualización en un sistema de autenticación basado en JWT*

Cuando el token de acceso caduca, el cliente llama al endpoint de actualización. El servidor lee el token de actualización de la cookie, lo verifica, comprueba que existe en la base de datos (para que pueda ser revocado), emite un nuevo token de acceso y un nuevo token de actualización, elimina el token de actualización antiguo y devuelve el nuevo token de acceso. Este proceso se llama **rotación de tokens** (*token rotation*).

> **Figura 11.4** – Tiempos de vida del token de acceso y de actualización. Los tokens de acceso de corta duración (15 minutos) se renuevan silenciosamente utilizando el token de actualización de larga duración (7 días). Cada actualización emite un par de tokens completamente nuevo.

#### ¿Por qué jose en lugar de jsonwebtoken?

`jsonwebtoken` es un paquete exclusivo de CommonJS (CJS). Este libro utiliza módulos ESM (`"type": "module"` en `package.json`), e importar una biblioteca CJS en ESM requiere soluciones alternativas que complican el código.

La biblioteca **`jose`** es nativa de ESM, no tiene dependencias externas, incluye definiciones de tipos de TypeScript completas y admite la especificación JOSE completa (JWT, JWS, JWE, JWK, JWKS). Funciona de forma idéntica en Node.js, Deno, Bun y entornos perimetrales (*edge runtimes*).

Uso básico con `jose`:

```typescript
import { SignJWT, jwtVerify } from 'jose'; const secret = new TextEncoder().encode('your-secret-key'); // Creating a token const token = await new SignJWT({ role: 'USER' }) .setProtectedHeader({ alg: 'HS256' }) .setSubject('123') .setIssuedAt() .setExpirationTime('15m') .sign(secret); // Verifying a token const { payload } = await jwtVerify(token, secret); console.log(payload.sub); // "123" console.log(payload.role); // "USER"
```

---

### Sección 3: Protección de contraseñas con Argon2

#### ¿Por qué hashear contraseñas?

No almacenamos contraseñas. Almacenamos **hashes** de contraseñas. Una función hash es una operación matemática unidireccional (*one-way*). Dado un hash, no se puede determinar qué entrada lo creó; solo se pueden adivinar entradas y comprobar si producen un hash coincidente.

- **Salt**: Una sal es una cadena aleatoria generada por usuario y almacenada junto con el hash. Neutraliza las tablas arcoíris (*rainbow tables*), asegurando que dos contraseñas idénticas generen hashes completamente diferentes.
- **Pepper**: Es un secreto único compartido entre todas las contraseñas, almacenado fuera de la base de datos (en variables de entorno o un gestor de secretos).

#### ¿Por qué Argon2 sobre bcrypt?

`bcrypt` fue diseñado en una época en la que las CPUs eran la única opción para el cálculo. El problema es que las GPUs modernas pueden ejecutar miles de hashes `bcrypt` en paralelo.

**Argon2** ganó la *Password Hashing Competition* en 2015 y es la recomendación número uno de OWASP. Su innovación clave es que es **duro en memoria** (*memory-hard*), requiriendo una cantidad significativa de RAM (64 MB por defecto) para cada cálculo de hash. Esto impide que las GPUs y ASICs realicen ataques masivos en paralelo.

Argon2 tiene tres variantes:
- `Argon2d`: Optimizado contra ataques de GPU, vulnerable a ataques de canal lateral.
- `Argon2i`: Optimizado contra ataques de canal lateral.
- `Argon2id`: El híbrido que proporciona lo mejor de ambos (la opción recomendada).

#### Uso de Argon2 en la práctica

Instale el paquete:

```bash
npm install argon2
```

Hashear una contraseña:

```typescript
import * as argon2 from 'argon2'; const hash = await argon2.hash(password, { type: argon2.argon2id, });
```

El resultado tiene una estructura descriptiva:

```text
$argon2id$v=19$m=65536,t=3,p=4$c29tZXNhbHQ$WDrTR...
```

Verificar una contraseña:

```typescript
const isValid = await argon2.verify(storedHash, candidatePassword);
```

`argon2.verify` utiliza una comparación de tiempo constante (*constant-time comparison*), lo que evita ataques de temporización (*timing attacks*).

#### Reglas de validación de contraseñas

Las recomendaciones de OWASP para 2026 establecen: longitud mínima (8 caracteres, 12 recomendados), longitud máxima generosa (64 o 128 caracteres) y sin reglas complejas de caracteres especiales obligatorios.

Definición de esquemas con **Zod**:

```typescript
import { z } from 'zod'; export const registerSchema = z.object({ email: z.string().email('Invalid email address').max(255), username: z.string().min(2, 'Username must be at least 2 characters').max(100), password: z .string() .min(8, 'Password must be at least 8 characters') .max(128, 'Password must be at most 128 characters'), }); export const loginSchema = z.object({ email: z.string().email('Invalid email address'), password: z.string().min(1, 'Password is required'), }); export type RegisterInput = z.infer<typeof registerSchema>; export type LoginInput = z.infer<typeof loginSchema>;
```

Middleware de validación reutilizable:

```typescript
import type { ZodSchema } from 'zod'; import type { Request, Response, NextFunction } from 'express'; export function validate(schema: ZodSchema) { return (req: Request, res: Response, next: NextFunction): void => { const result = schema.safeParse(req.body); if (!result.success) { res.status(400).json({ error: 'VALIDATION_ERROR', details: result.error.issues.map(i => ({ field: i.path.join('.'), message: i.message, })), }); return; } req.body = result.data; next(); }; }
```

> [!NOTE]
> **MIRANDO AL FUTURO: El problema de las contraseñas**: En los sistemas tradicionales, la contraseña en texto plano viaja a través de la red (protegida solo por TLS/HTTPS). La evolución moderna apunta a la autenticación desafío-respuesta (*challenge-response* como SCRAM) y las pruebas de conocimiento cero (*Zero Knowledge Proofs*, ZKP). El protocolo **OPAQUE** (RFC 9807, julio de 2025) permite que el servidor nunca vea la contraseña en texto plano, ni durante el registro ni durante el inicio de sesión, utilizando Argon2id para la derivación de claves.

---

### Sección 4: Actualización de nuestro modelo de datos para la autenticación

#### Adición de contraseña y rol al modelo User

Abra `prisma/schema.prisma` y actualice el modelo `User`:

```prisma
model User { id Int @id @default(autoincrement()) email String @unique username String @db.VarChar(100) password String @db.VarChar(100) role Role @default(USER) createdAt DateTime @default(now()) updatedAt DateTime @updatedAt profile Profile? posts Post[] refreshTokens RefreshToken[] } enum Role { USER ADMIN MODERATOR }
```

#### El modelo RefreshToken

Agregue el modelo `RefreshToken` a `prisma/schema.prisma`:

```prisma
model RefreshToken { id Int @id @default(autoincrement()) token String @unique userId Int user User @relation(fields: [userId], references: [id], onDelete: Cascade) expiresAt DateTime createdAt DateTime @default(now()) @@index([userId]) @@index([expiresAt]) }
```

#### Omisión global de contraseña en Prisma

Actualice `src/db.ts` para omitir globalmente el campo `password`:

```typescript
function createPrismaClient() { const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL!, }); return new PrismaClient({ adapter, omit: { user: { password: true, }, }, }); }
```

Ajuste el tipo global en `src/db.ts`:

```typescript
const globalForPrisma = globalThis as unknown as { prisma: ReturnType<typeof createPrismaClient> | undefined; };
```

Para acceder explícitamente a la contraseña durante el inicio de sesión:

```typescript
const user = await prisma.user.findUnique({ where: { email }, omit: { password: false }, });
```

#### Ejecución de la migración

```bash
npx prisma migrate dev --name add-auth
```

> **Figura 11.5** – El modelo de datos actualizado. El modelo User adquiere los campos password y role, y el nuevo modelo RefreshToken almacena tokens revocables con una relación 1:N con User. El enum Role define los tres niveles de permisos.

---

### Sección 5: Creación de puntos de conexión de registro e inicio de sesión

#### Funciones de utilidad de tokens

Cree `src/utils/jwt.ts`:

```typescript
import { randomUUID } from 'node:crypto'; import { SignJWT, jwtVerify, errors } from 'jose'; const accessSecret = new TextEncoder().encode( process.env.JWT_ACCESS_SECRET ); const refreshSecret = new TextEncoder().encode( process.env.JWT_REFRESH_SECRET ); export async function createAccessToken( userId: number, role: string, ): Promise<string> { return new SignJWT({ role }) .setProtectedHeader({ alg: 'HS256' }) .setSubject(String(userId)) .setJti(randomUUID()) .setIssuedAt() .setExpirationTime('15m') .sign(accessSecret); } export async function createRefreshToken( userId: number, ): Promise<string> { return new SignJWT({}) .setProtectedHeader({ alg: 'HS256' }) .setSubject(String(userId)) .setJti(randomUUID()) .setIssuedAt() .setExpirationTime('7d') .sign(refreshSecret); }
```

Agregue la función auxiliar `daysFromNow`:

```typescript
export function daysFromNow(days: number): Date { return new Date(Date.now() + days * 24 * 60 * 60 * 1000); }
```

Agregue las variables a su archivo `.env`:

```env
JWT_ACCESS_SECRET=your-access-secret-at-least-32-characters-long JWT_REFRESH_SECRET=your-refresh-secret-at-least-32-characters-different
```

#### El servicio de autenticación

Defina la clase de error en `src/errors.ts`:

```typescript
// src/errors.ts export class AuthError extends Error { constructor(message: string) { super(message); this.name = 'AuthError'; } }
```

Cree `src/services/authService.ts`:

```typescript
import * as argon2 from 'argon2'; import { prisma } from '../db.js'; import { createAccessToken, createRefreshToken } from '../utils/jwt.js'; import type { RegisterInput, LoginInput } from '../schemas/auth.js'; export async function registerUser(input: RegisterInput) { const hashedPassword = await argon2.hash(input.password, { type: argon2.argon2id, }); const user = await prisma.user.create({ data: { email: input.email, username: input.username, password: hashedPassword, }, }); const accessToken = await createAccessToken(user.id, user.role); const refreshToken = await createRefreshToken(user.id); await prisma.refreshToken.create({ data: { token: refreshToken, userId: user.id, expiresAt: daysFromNow(7), }, }); return { user, accessToken, refreshToken }; }
```

Función `loginUser` en `src/services/authService.ts`:

```typescript
export async function loginUser(input: LoginInput) { const user = await prisma.user.findUnique({ where: { email: input.email }, omit: { password: false }, }); if (!user) { throw new AuthError('Invalid email or password'); } const validPassword = await argon2.verify(user.password, input.password); if (!validPassword) { throw new AuthError('Invalid email or password'); } const accessToken = await createAccessToken(user.id, user.role); const refreshToken = await createRefreshToken(user.id); await prisma.refreshToken.create({ data: { token: refreshToken, userId: user.id, expiresAt: daysFromNow(7), }, }); const { password: _, ...userWithoutPassword } = user; return { user: userWithoutPassword, accessToken, refreshToken, }; }
```

> [!IMPORTANT]
> Devuelva siempre el mismo mensaje de error ("Invalid email or password") tanto para "correo no encontrado" como para "contraseña incorrecta". De lo contrario, expondrá a su sistema a ataques de **enumeración de usuarios** (*user enumeration*).

#### Las rutas de autenticación

Cree `src/routes/authRoutes.ts`:

```typescript
import { Router, type Request, type Response } from 'express'; import { registerUser, loginUser } from '../services/authService.js'; import { validate } from '../middleware/validate.js'; import { registerSchema, loginSchema } from '../schemas/auth.js'; import { setRefreshTokenCookie } from '../utils/cookies.js'; const router = Router(); router.post( '/api/auth/register', validate(registerSchema), async (req: Request, res: Response) => { const { user, accessToken, refreshToken } = await registerUser( req.body, ); setRefreshTokenCookie(res, refreshToken); res.status(201).json({ user, accessToken }); }, ); export default router;
```

Cree la utilidad de cookies en `src/utils/cookies.ts`:

```typescript
import type { Response } from 'express'; export function setRefreshTokenCookie( res: Response, token: string, ): void { res.cookie('refreshToken', token, { httpOnly: true, secure: process.env.NODE_ENV === 'production', sameSite: 'strict', maxAge: 7 * 24 * 60 * 60 * 1000, path: '/api/auth', }); }
```

#### Manejo de correos electrónicos duplicados

Cuando alguien intenta registrarse con un correo electrónico existente, Prisma genera un error `P2002`. Lo capturamos y lanzamos un `AuthError('An account with this email already exists')`.

---

### Sección 6: Protección de rutas con middleware de autenticación

#### Ampliación del tipo Express Request

Cree `src/types/express.d.ts`:

```typescript
declare global { namespace Express { interface Request { user?: { id: number; role: string; }; } } } export {};
```

#### El middleware authenticate

Cree `src/middleware/authenticate.ts`:

```typescript
import { jwtVerify, errors } from 'jose'; import type { Request, Response, NextFunction } from 'express'; const secret = new TextEncoder().encode( process.env.JWT_ACCESS_SECRET, ); export async function authenticate( req: Request, res: Response, next: NextFunction, ): Promise<void> { const authHeader = req.headers.authorization; if (!authHeader?.startsWith('Bearer ')) { res.status(401).json({ error: 'UNAUTHORIZED', message: 'Missing or invalid authorization header', }); return; } const token = authHeader.split(' ')[1]; try { const { payload } = await jwtVerify(token, secret); req.user = { id: Number(payload.sub), role: payload.role as string, }; next(); } catch (error) { if (error instanceof errors.JWTExpired) { res.status(401).json({ error: 'TOKEN_EXPIRED', message: 'Access token has expired', }); return; } res.status(401).json({ error: 'INVALID_TOKEN', message: 'Invalid access token', }); } }
```

#### Protección de la propiedad (Ownership)

Verificar si el usuario autenticado es dueño del recurso antes de modificarlo:

```typescript
router.put('/api/v1/posts/:id', authenticate, async (req, res) => { const post = await prisma.post.findUnique({ where: { id: Number(req.params.id) }, }); if (!post) { res.status(404).json({ error: 'NOT_FOUND' }); return; } if (post.authorId !== req.user!.id && req.user!.role !== 'ADMIN') { res.status(403).json({ error: 'FORBIDDEN' }); return; } const updated = await prisma.post.update({ where: { id: post.id }, data: req.body, }); res.json(updated); });
```

---

### Sección 7: Implementación del control de acceso basado en roles

#### El middleware de autorización

Cree `src/middleware/authorize.ts`:

```typescript
import type { Request, Response, NextFunction } from 'express'; export function authorize(...allowedRoles: string[]) { return (req: Request, res: Response, next: NextFunction): void => { if (!allowedRoles.includes(req.user!.role)) { res.status(403).json({ error: 'FORBIDDEN' }); return; } next(); }; }
```

#### Aplicación de reglas basadas en roles

```typescript
import { authenticate } from '../middleware/authenticate.js'; import { authorize } from '../middleware/authorize.js'; // Public router.get('/api/v1/posts', postController.getAll); router.get('/api/v1/posts/:id', postController.getById); // Any authenticated user router.get('/api/v1/users/me', authenticate, userController.getProfile); router.put('/api/v1/users/me', authenticate, userController.updateProfile); // Admin only router.get('/api/v1/users', authenticate, authorize('ADMIN'), userController.getAll); router.delete( '/api/v1/users/:id', authenticate, authorize('ADMIN'), userController.delete, ); // Admin or moderator router.put( '/api/v1/posts/:id', authenticate, authorize('ADMIN', 'MODERATOR'), postController.update, );
```

| Ruta | Público | USER | MODERATOR | ADMIN |
| :--- | :--- | :--- | :--- | :--- |
| `GET /posts` | Sí | Sí | Sí | Sí |
| `POST /posts` | No | Sí | Sí | Sí |
| `PUT /posts/:id` | No | Solo propio | Cualquiera | Cualquiera |
| `DELETE /posts/:id`| No | Solo propio | Cualquiera | Cualquiera |
| `GET /users` | No | No | No | Sí |
| `DELETE /users/:id`| No | No | No | Sí |

*Tabla 11.2 – La matriz de permisos. Cada ruta tiene una política de acceso clara definida mediante la combinación de middleware authenticate y authorize.*

---

### Sección 8: Gestión de la actualización de tokens y cierre de sesión

#### Configuración de cookies

```bash
npm install cookie-parser npm install -D @types/cookie-parser
```

Habilitar en Express:

```typescript
import cookieParser from 'cookie-parser'; app.use(cookieParser());
```

#### El punto de conexión de actualización

```typescript
router.post('/api/auth/refresh', async (req: Request, res: Response) => { const oldToken = req.cookies.refreshToken; if (!oldToken) { res.status(401).json({ error: 'UNAUTHORIZED' }); return; } // Verify JWT signature const { payload } = await jwtVerify(oldToken, refreshSecret); // Check the token exists in the database (revocation check) const storedToken = await prisma.refreshToken.findUnique({ where: { token: oldToken }, }); if (!storedToken || storedToken.expiresAt < new Date()) { clearRefreshTokenCookie(res); res.status(401).json({ error: 'TOKEN_REVOKED' }); return; } const user = await prisma.user.findUniqueOrThrow({ where: { id: Number(payload.sub) }, }); // Token rotation: delete old, create new atomically const accessToken = await createAccessToken(user.id, user.role); const newRefreshToken = await createRefreshToken(user.id); await prisma.$transaction(async (tx) => { await tx.refreshToken.delete({ where: { id: storedToken.id } }); await tx.refreshToken.create({ data: { token: newRefreshToken, userId: user.id, expiresAt: daysFromNow(7), }, }); }); setRefreshTokenCookie(res, newRefreshToken); res.json({ accessToken }); });
```

Deduplicación de solicitudes en el cliente (pseudocódigo):

```text
// Pseudo-code: a single shared in-flight refresh let refreshInFlight = null function refreshAccessToken(): if refreshInFlight is not null: return refreshInFlight // reuse the call already running refreshInFlight = doRefresh() // start exactly one network call try: return await refreshInFlight finally: refreshInFlight = null // reset so the next expiry can refresh again
```

#### El punto de conexión de cierre de sesión

```typescript
router.post('/api/auth/logout', async (req: Request, res: Response) => { const token = req.cookies.refreshToken; if (token) { await prisma.refreshToken.deleteMany({ where: { token }, }); } clearRefreshTokenCookie(res); res.status(204).send(); });
```

#### Cerrar sesión en todas las sesiones

```typescript
router.delete( '/api/auth/sessions', authenticate, async (req: Request, res: Response) => { await prisma.refreshToken.deleteMany({ where: { userId: req.user!.id }, }); clearRefreshTokenCookie(res); res.status(204).send(); }, );
```

#### Limpieza de tokens caducados

```typescript
export async function cleanupExpiredTokens() { const result = await prisma.refreshToken.deleteMany({ where: { expiresAt: { lt: new Date() }, }, }); return result.count; }
```

> **Figura 11.6** – El flujo de actualización de tokens. El servidor verifica la firma JWT, comprueba la base de datos para la revocación, elimina el token antiguo (rotación), almacena uno nuevo y devuelve un token de acceso nuevo con una cookie de actualización nueva.

---

### Sección 9: Refuerzo de la seguridad

#### Helmet para encabezados de seguridad

```bash
npm install helmet
```

```typescript
import helmet from 'helmet'; app.use(helmet());
```

Establece encabezados clave como `Content-Security-Policy`, `Strict-Transport-Security` (HSTS) y `X-Content-Type-Options: nosniff`.

#### Limitación de tasa (Rate Limiting)

```bash
npm install express-rate-limit
```

```typescript
import rateLimit from 'express-rate-limit'; const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, limit: 5, standardHeaders: 'draft-8', legacyHeaders: false, skipSuccessfulRequests: true, });
```

#### Estrategias de almacenamiento de tokens

| Propiedad | Híbrida (nuestra) | Ambos en cookies | BFF (Backend for Frontend) |
| :--- | :--- | :--- | :--- |
| **¿XSS puede robar el token de acceso?** | Posible (en memoria) | No (`httpOnly`) | No (lado del servidor) |
| **¿XSS puede robar tokens de actualización?** | No (`httpOnly`) | No (`httpOnly`) | No (lado del servidor) |
| **¿Riesgo de CSRF en la API?** | No (usa encabezado) | Sí (necesita mitigación) | Solo a nivel de sesión |
| **¿Sobrevive al refresco de página?** | No (actualización silenciosa) | Sí | Sí |
| **Complejidad** | Baja | Media | Alta |
| **¿Necesita tokens CSRF?** | No | Sí | CSRF de sesión estándar |

*Tabla 11.3 – Comparación de estrategias de almacenamiento de tokens: híbrida, ambas en cookies y BFF*

#### La pila completa de middleware

```typescript
// 1. Security headers (first, applies to all responses) app.use(helmet()); // 2. Rate limiting (before parsing, reject early) app.use('/api', apiLimiter); app.use('/api/auth/login', authLimiter); app.use('/api/auth/register', authLimiter); app.use('/api/auth/refresh', authLimiter); // 3. Body parsing (with size limit) app.use(express.json({ limit: '10kb' })); app.use(cookieParser()); // 4. Routes (each router defines full paths; auth is applied per route) app.use(authRoutes); app.use(userRoutes); app.use(postRoutes); // 5. Error handling (last) app.use(prismaErrorHandler); app.use(generalErrorHandler);
```

> **Figura 11.7** – La canalización de middleware completa. La solicitud fluye de arriba a abajo a través de cada capa y la respuesta viaja hacia arriba. El orden importa: la limitación de tasa rechaza solicitudes excesivas antes de que el servidor gaste recursos analizando JSON.

---

### Sección 10: Pruebas de flujos de autenticación

#### Ayudantes de prueba

Cree un ayudante en `src/__tests__/helpers.ts`:

```typescript
import request from 'supertest'; import app from '../app.js'; export async function createTestUser( overrides?: Partial<{ email: string; username: string; password: string; }>, ) { const userData = { email: overrides?.email ?? 'test@example.com', username: overrides?.username ?? 'Test User', password: overrides?.password ?? 'testpassword123', }; const res = await request(app) .post('/api/auth/register') .send(userData); return { user: res.body.user, accessToken: res.body.accessToken, cookies: res.headers['set-cookie'], }; }
```

#### Pruebas unitarias para el servicio de autenticación

Cree `src/__tests__/unit/authService.test.ts`:

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'; import { prismaMock } from '../mocks/prisma.js'; vi.mock('../../db.js', () => ({ prisma: prismaMock, })); vi.mock('argon2', () => ({ hash: vi.fn().mockResolvedValue('$argon2id$v=19$mocked-hash'), verify: vi.fn(), argon2id: 2, })); import * as argon2 from 'argon2'; import { registerUser, loginUser } from '../../services/authService.js'; describe('Auth Service', () => { beforeEach(() => { vi.clearAllMocks(); }); it('hashes the password and creates user with tokens', async () => { prismaMock.user.create.mockResolvedValue({ id: 1, email: 'new@example.com', username: 'New User', role: 'USER', } as any); prismaMock.refreshToken.create.mockResolvedValue({} as any); const result = await registerUser({ email: 'new@example.com', username: 'New User', password: 'securepassword', }); expect(argon2.hash).toHaveBeenCalledWith('securepassword', { type: argon2.argon2id, }); expect(result.user.email).toBe('new@example.com'); expect(result.accessToken).toBeDefined(); }); it('rejects wrong password with generic error', async () => { prismaMock.user.findUnique.mockResolvedValue({ id: 1, email: 'user@example.com', password: '$argon2id$hash', role: 'USER', } as any); (argon2.verify as any).mockResolvedValue(false); await expect( loginUser({ email: 'user@example.com', password: 'wrong' }), ).rejects.toThrow('Invalid email or password'); }); });
```

#### Pruebas de integración para endpoints de autenticación

Cree `src/__tests__/integration/auth.integration.test.ts`:

```typescript
import { describe, it, expect, beforeEach } from 'vitest'; import request from 'supertest'; import app from '../app.js'; import { prisma } from '../db.js'; describe('Auth Endpoints', () => { beforeEach(async () => { await prisma.refreshToken.deleteMany(); await prisma.post.deleteMany(); await prisma.user.deleteMany(); }); it('registers and sets httpOnly cookie', async () => { const res = await request(app) .post('/api/auth/register') .send({ email: 'new@example.com', username: 'New User', password: 'securepassword', }); expect(res.status).toBe(201); expect(res.body.user.password).toBeUndefined(); expect(res.headers['set-cookie'][0]).toContain('HttpOnly'); }); it('returns 401 without token, 403 without role', async () => { const noAuth = await request(app).get('/api/v1/users'); expect(noAuth.status).toBe(401); const { accessToken } = await createTestUser(); const noRole = await request(app) .get('/api/v1/users') .set('Authorization', `Bearer ${accessToken}`); expect(noRole.status).toBe(403); }); it('invalidates refresh token after logout', async () => { const { cookies } = await createTestUser(); await request(app).post('/api/auth/logout').set('Cookie', cookies); const res = await request(app) .post('/api/auth/refresh') .set('Cookie', cookies); expect(res.status).toBe(401); }); });
```

---

### Sección: Resumen

En este capítulo, agregamos autenticación y autorización a la API abierta que teníamos al principio.

El capítulo comenzó con la distinción entre autenticación (verificar identidad) y autorización (verificar permisos), mapeando estos conceptos a los códigos de estado **401** y **403** del [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md). **JSON Web Tokens** proporcionó el mecanismo: una estructura de tres partes (encabezado, carga útil y firma), con tokens de acceso de corta duración emparejados con tokens de actualización de larga duración. La biblioteca `jose` maneja la creación y verificación de tokens en nuestro proyecto ESM.

La seguridad de las contraseñas se basó en **Argon2**, el algoritmo de hash recomendado por OWASP que es resistente en memoria y frente a ataques de GPU. Los esquemas de **Zod** nos brindaron validación en tiempo de ejecución y tipos de TypeScript en tiempo de compilación a partir de una única definición. Las pruebas de conocimiento cero y el protocolo **OPAQUE** se presentaron como la siguiente evolución, donde el servidor nunca ve la contraseña.

En la capa de datos, el esquema de Prisma incorporó un campo de contraseña, un enum `Role` y un modelo `RefreshToken`. Los endpoints de registro e inicio de sesión hashean contraseñas, emiten tokens JWT y almacenan tokens de actualización en cookies `httpOnly` con restricciones `secure`, `sameSite` y `path`. El middleware de autenticación verifica los tokens de acceso, el middleware de autorización aplica el control de acceso basado en roles y las comprobaciones de propiedad garantizan que los usuarios solo puedan modificar sus propios recursos. El ciclo de vida del token cubre la actualización con rotación, el cierre de sesión en un solo dispositivo y el cierre de sesión en todas las sesiones.

El refuerzo de la seguridad agregó encabezados **Helmet**, limitación de tasa en endpoints de autenticación y un orden cuidadoso del middleware. Se compararon tres estrategias de almacenamiento de tokens (híbrida, ambas en cookies y BFF), destacando el patrón *Backend for Frontend* como la opción más aislada para aplicaciones en producción. Las pruebas unitarias y de integración verificaron todo, desde el hash de contraseñas hasta la rotación de tokens y el control de acceso basado en roles.

En el próximo capítulo, construiremos el frontend de React que se conecta a nuestra API protegida, implementando formularios de inicio de sesión, rutas protegidas y una experiencia de usuario completa.
