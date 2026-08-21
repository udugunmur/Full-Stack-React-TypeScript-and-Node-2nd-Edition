# Parte 3: Desarrollo Backend con Node.js y Express

## Capítulo 10: Base de datos y persistencia con PostgreSQL + Prisma

### Sección: Introducción

En los capítulos anteriores, creamos APIs con Express que podían recibir y responder a solicitudes HTTP. Todo funcionaba bien. Creamos usuarios, obtuvimos publicaciones y enviamos respuestas JSON. Pero aquí está el detalle: intente reiniciar el servidor. Adelante, presione `Ctrl+C` y ejecútelo de nuevo. ¿A dónde fueron a parar todos sus datos? Se han ido. Se desvanecieron. Porque estaban viviendo en una matriz de TypeScript en memoria, y la memoria no sobrevive a los reinicios.

Obviamente, no es así como funcionan las aplicaciones reales. Cuando se registra en un servicio, espera que su cuenta siga allí mañana. Cuando publica una entrada de blog, espera que sobreviva al despliegue de un servidor. Por lo tanto, necesitamos un lugar para persistir nuestros datos, y ese lugar es una **base de datos**.

En este capítulo, vamos a tomar nuestra API de Express en memoria y transformarla en una aplicación real respaldada por base de datos utilizando **PostgreSQL** y **Prisma**. Al final, sus datos sobrevivirán a reinicios, fallos (*crashes*) y despliegues.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de las bases de datos y por qué son importantes
- Aprendizaje de PostgreSQL
- Comprensión de Prisma ORM
- Configuración de nuestro proyecto
- Diseño de un modelo de datos con Prisma Schema
- Trabajo con migraciones
- Realización de operaciones CRUD con Prisma Client
- Comprensión de relaciones y consultas avanzadas
- Aprendizaje de transacciones y manejo de errores
- Pruebas de código de base de datos

---

### Sección: Requisitos técnicos

Para seguir este capítulo, necesitará las mismas herramientas que hemos estado utilizando a lo largo del libro: **Node.js 24 o posterior**, **Visual Studio Code** y una **terminal**. También necesitará tener instalado **Docker Desktop** o **Podman** (recomendado), o una instalación local de **PostgreSQL 18**. Si no puede instalar Docker/Podman o PostgreSQL localmente, puede utilizar un servicio gratuito de PostgreSQL en la nube como Supabase, Neon o Railway.

Todo el código de este capítulo está disponible en el repositorio de GitHub del libro en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main/](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main/) en la carpeta `Chap10`.

---

### Sección 1: Comprensión de las bases de datos y por qué son importantes

Antes de sumergirnos en PostgreSQL y Prisma, una pregunta primero: ¿Por qué necesitamos siquiera una base de datos?

#### Comprensión del problema de la persistencia

La introducción anterior ya mostró el síntoma: reinicie el servidor y lo perderá todo. Los usuarios esperan que sus datos sobrevivan a bloqueos, implementaciones y escalamiento horizontal donde múltiples instancias de servidor comparten el estado. Ese es el trabajo de una base de datos. Una base de datos es un sistema dedicado para almacenar, organizar y recuperar datos. Existen varias categorías: almacenamiento basado en archivos como SQLite, almacenes de clave-valor como Redis, bases de datos de documentos como MongoDB y bases de datos relacionales como PostgreSQL y MySQL son las que encontrará con mayor frecuencia. Más allá de estas, también existen opciones más especializadas como bases de datos de grafos (como Neo4j) para modelar datos altamente conectados, bases de datos vectoriales (como Pinecone o Milvus) para búsqueda de similitud y cargas de trabajo de IA/ML, bases de datos de series temporales (como InfluxDB) para métricas y datos de IoT, y almacenes de familias de columnas (como Cassandra) para sistemas distribuidos a gran escala. Cada una está optimizada para un tipo específico de problema.

En este capítulo, nos centramos en las **bases de datos relacionales** porque son la opción más utilizada para datos estructurados de aplicaciones y garantizan la coherencia de los datos mediante restricciones (*constraints*) y transacciones, que es exactamente lo que la mayoría de las aplicaciones comerciales necesitan.

> **Figura 10.1** – Arquitectura en memoria vs. respaldada por base de datos

#### ¿Qué es una base de datos relacional?

Una base de datos relacional organiza los datos en **tablas**. Cada tabla tiene un conjunto fijo de **columnas** (que definen la forma de los datos) y cualquier número de **filas** (que son los registros reales). Si alguna vez ha trabajado con una hoja de cálculo, esto puede resultarle familiar, pero las bases de datos relacionales imponen reglas sobre los tipos de datos y restricciones que las hojas de cálculo le dejan a su criterio.

Cada tabla tiene un **esquema** (*schema*) definido que especifica el nombre y el tipo de datos de cada columna, junto con restricciones como "esta columna no puede estar vacía" o "esta columna debe contener un valor único". Estas reglas las aplica la propia base de datos, no el código de su aplicación. Esto significa que no importa cuántos servicios o clientes se conecten a la base de datos, las reglas siempre se respetan. El código de su aplicación no necesita preocuparse por hacerlas cumplir.

Las tablas pueden relacionarse entre sí mediante **claves foráneas** (*foreign keys*). Una clave foránea es una columna en una tabla que hace referencia a la **clave primaria** (*primary key*) de otra tabla. Por ejemplo, una tabla `posts` podría tener una columna `authorId` que hace referencia a la columna `id` de la tabla `users`. Así es como las bases de datos relacionales modelan las conexiones entre diferentes tipos de datos. La base de datos aplica estas referencias a través de restricciones: si intenta insertar una publicación que apunta a un usuario inexistente, la base de datos rechaza la operación. Si intenta eliminar un usuario que tiene publicaciones, la base de datos puede bloquear la eliminación, realizar una eliminación en cascada y eliminar las publicaciones también, o establecer la clave foránea en nulo, según cómo la configure.

Para mantener las consultas rápidas, las bases de datos utilizan **índices**. Un índice funciona como el índice al final de un libro: en lugar de escanear cada fila, la base de datos busca el valor y salta directamente a las filas coincidentes. La compensación es espacio adicional en disco y escrituras ligeramente más lentas, por lo que debe indexar las columnas por las que filtra, une (*joins*) u ordena con frecuencia. Las claves primarias y las restricciones únicas obtienen un índice automáticamente, pero las columnas de clave foránea no. Si consulta por `authorId` con frecuencia, debe crear ese índice usted mismo.

**Claves naturales vs. claves subrogadas**: Una clave primaria no tiene por qué ser un entero autoincremental. Podría utilizar un valor "natural" como una dirección de correo electrónico o un número de identificación nacional. Pero piense en lo que sucede cuando ese valor cambia: un usuario actualiza su correo electrónico, una empresa se fusiona y reasigna códigos de productos. Ahora tiene que propagar ese cambio en cascada a cada tabla que lo referencie. Las claves naturales también suelen ser cadenas de longitud variable, por lo que sus índices se vuelven más grandes y sus operaciones `JOIN` realizan más E/S en comparación con un entero de ancho fijo. Y hay un aspecto de privacidad que quizás no considere al principio: si una identificación nacional o un correo electrónico se encuentra como clave foránea en docenas de tablas y archivos de registro, la redacción de PII (*Personally Identifiable Information*) se convierte en un verdadero dolor de cabeza. La mayoría de los ORMs, incluido Prisma, también funcionan mucho mejor con claves subrogadas (*surrogate keys*).

Ahora bien, ¿significa eso que las claves naturales son inútiles? De ningún modo. Para dominios estables y bien definidos, como códigos de país o códigos de moneda, funcionan perfectamente bien. El enfoque práctico consiste en utilizar claves subrogadas (enteros autoincrementales o UUIDs) para sus relaciones PK/FK, pero definir sus claves naturales como restricciones únicas (`@unique`) para que la base de datos siga aplicando las reglas comerciales a nivel de datos.

**SQL** (*Structured Query Language*) es el lenguaje estándar para interactuar con bases de datos relacionales. Utiliza SQL para crear tablas, insertar filas, consultar datos, actualizar registros y eliminar filas. Todas las principales bases de datos relacionales entienden SQL, aunque cada una tiene sus propias extensiones y variaciones.

Una de las propiedades más importantes de las bases de datos relacionales es que admiten transacciones **ACID**:
- **Atomicidad** (*Atomicity*): Un grupo de operaciones o todas tienen éxito o todas fallan.
- **Consistencia** (*Consistency*): La base de datos siempre pasa de un estado válido a otro.
- **Aislamiento** (*Isolation*): Las transacciones concurrentes no interfieren entre sí.
- **Durabilidad** (*Durability*): Los datos confirmados sobreviven a fallos.

Veremos exactamente por qué son importantes cuando implementemos transacciones más adelante en este capítulo.

#### ¿Qué es un ORM y por qué usar uno?

Un **ORM** (*Object-Relational Mapper*) se sitúa entre el código de su aplicación y la base de datos. En lugar de escribir cadenas SQL sin procesar como `SELECT * FROM users WHERE id = 1`, escribe algo como `prisma.user.findUnique({ where: { id: 1 } })`. El ORM traduce eso a SQL, lo envía a la base de datos y mapea el resultado de nuevo a un objeto tipado. A cambio, obtiene seguridad de tipos (*type safety*), autocompletado, gestión de migraciones y protección integrada contra inyección SQL.

Sin embargo, no todos los ORMs funcionan de la misma manera. Difieren en:
- **Patrón arquitectónico**: *Active Record* (donde el modelo maneja su propia persistencia con `user.save()`) vs. *Data Mapper* (donde una capa separada maneja la persistencia con `prisma.user.create(...)`).
- **Enfoque de desarrollo**: *Code-first*, *Schema-first* o *Database-first*.
- **Nivel de abstracción**: Constructores de consultas ligeros (*query builders*) como Knex.js/Drizzle vs. ORMs completos como Prisma/TypeORM con gestión de relaciones y migraciones.

> **Figura 10.2** – Clasificación de ORMs

La contrapartida es una capa más de abstracción entre su código y la base de datos. Para la gran mayoría de las consultas de aplicaciones, la comodidad y la seguridad valen la pena. Para consultas analíticas complejas, siempre puede recurrir a SQL sin procesar y, como veremos más adelante, Prisma hace que incluso eso sea seguro en cuanto a tipos.

---

### Sección 2: Aprendizaje de PostgreSQL

**PostgreSQL** (a menudo llamado "Postgres") es una base de datos relacional de código abierto cuyas raíces se remontan a 1986, cuando comenzó como un proyecto de investigación en UC Berkeley, y ha estado en continuo desarrollo desde entonces. Es utilizado por empresas como Apple, Instagram, Spotify y Twitch, y se clasifica constantemente en los primeros puestos en las encuestas de desarrolladores. Pero la popularidad por sí sola no es una buena razón para elegir algo. Entonces, ¿por qué PostgreSQL específicamente?

PostgreSQL tiene un amplio conjunto de funciones. Más allá del SQL estándar, admite columnas JSON y JSONB para datos semiestructurados, búsqueda de texto completo, columnas de matrices (*arrays*), tipos personalizados, múltiples tipos de índices para diferentes patrones de consulta y un sistema de extensiones que le permite agregar capacidades como PostGIS (consultas geográficas) o pgvector (incrustaciones de IA).

También cuenta con soporte de primera clase de Prisma y del ecosistema TypeScript en general. Cada característica de Prisma que utilizaremos en este capítulo funciona completamente con PostgreSQL, y muchas características específicas de PostgreSQL (como las anotaciones de tipos nativos) son directamente accesibles a través del lenguaje de esquema de Prisma.

#### Tipos de datos y características de PostgreSQL

Los conceptos relacionales anteriores (tablas, claves primarias, claves foráneas, índices, restricciones) se aplican a cualquier base de datos relacional. Lo que difiere entre bases de datos es cómo implementan estos conceptos. Estos son los detalles específicos de PostgreSQL que encontrará en este capítulo:

- **Tipos de datos**: Definen qué tipo de datos puede contener una columna. Los tipos que usará con más frecuencia incluyen `integer` (números enteros), `float` y `double precision` (números de coma flotante), `decimal`/`numeric` (números de precisión exacta), `text` y `varchar` (cadenas), `boolean` (`true`/`false`), `timestamp` (fecha y hora), `uuid` (identificadores únicos universales) y `jsonb` (datos JSON almacenados en formato binario para consultas rápidas). Prisma mapea estos tipos de PostgreSQL a tipos de TypeScript automáticamente.

> [!NOTE]
> **float vs. decimal**: Un `float` almacena números en formato binario IEEE 754, que representa fracciones en base 2. Dado que 0.1 no tiene una representación binaria exacta (al igual que 1/3 no tiene una representación decimal exacta), se acumulan pequeños errores de redondeo. Por eso `0.1 + 0.2` se convierte en `0.30000000000000004`. Un `decimal` almacena números como dígitos en base 10, por lo que `0.3` se mantiene como `0.3`. Si está almacenando precios, saldos de cuentas o cualquier dato financiero, utilice siempre `decimal`.

- **Claves primarias autoincrementales**: En PostgreSQL utilizan la palabra clave `SERIAL`, que comienza en 1 y aumenta en 1 para cada fila nueva. Una alternativa es `UUID`, que genera un identificador único global como `550e8400-e29b-41d4-a716-446655440000`. PostgreSQL 18 introduce una nueva función `uuidv7()` que genera UUIDs con una marca de tiempo integrada, lo que le brinda unicidad y orden cronológico, mejorando el rendimiento del índice en comparación con el UUIDv4 totalmente aleatorio.

> [!NOTE]
> **SERIAL vs. GENERATED AS IDENTITY**: `SERIAL` es una abreviatura de PostgreSQL que crea un objeto de secuencia separado entre bastidores. La forma estándar de SQL es `GENERATED AS IDENTITY`, que mantiene la secuencia vinculada a la columna y evita que inserte accidentalmente valores manuales que rompan la secuencia. Prisma utiliza `SERIAL` en sus migraciones generadas y funciona perfectamente, pero si alguna vez escribe DDL sin procesar a mano, prefiera `GENERATED ALWAYS AS IDENTITY`. Ejemplo: `id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY`.

- **Tipos de índices de PostgreSQL**: 
  - **B-tree** (el predeterminado): Cubre consultas de igualdad y rango.
  - **GIN**: Maneja búsqueda de texto completo y JSONB.
  - **GiST**: Para tipos geométricos y de rango.
  - **SP-GiST**: Maneja estructuras de búsqueda particionadas como árboles de números de teléfono o rangos de IP.
  - **BRIN**: Diseñado para tablas muy grandes donde los datos están ordenados físicamente, como registros de series temporales.
  - **Hash**: Se limitan a comprobaciones de igualdad simples.
  En Prisma, los índices se crean con `@@index`.

#### Instalación de PostgreSQL

Existen varias formas de hacer que PostgreSQL funcione en su máquina de desarrollo. Cubriremos las tres opciones más comunes.

##### Opción A: Docker o Podman (recomendada)

Usar un contenedor es el enfoque recomendado porque mantiene a PostgreSQL aislado del resto de su sistema y facilita iniciar, detener y reiniciar su base de datos. Si tiene Docker Desktop o Podman instalado, abra su terminal y ejecute:

```bash
docker run --name chap10-postgres \ -e POSTGRES_USER=myuser \ -e POSTGRES_PASSWORD=mypassword \ -e POSTGRES_DB=chap10db \ -p 5432:5432 \ -d postgres:18
```

Este comando descarga la imagen de PostgreSQL 18, crea un contenedor llamado `chap10-postgres`, configura un usuario y una base de datos, mapea el puerto 5432 de su máquina al puerto 5432 dentro del contenedor y lo ejecuta en segundo plano. Puede verificar que el contenedor se esté ejecutando con:

```bash
docker ps
```

Debería ver su contenedor `chap10-postgres` listado con el estado "Up". Para detener la base de datos más tarde, ejecute `docker stop chap10-postgres`, y para iniciarla nuevamente, ejecute `docker start chap10-postgres`.

##### Opción B: Instalación local

Si prefiere instalar PostgreSQL directamente en su máquina:
- En **macOS**: `brew install postgresql@18` y luego `brew services start postgresql@18`
- En **Windows**: descargue y ejecute el instalador desde [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)
- En **Linux** (Ubuntu/Debian): `sudo apt install postgresql-18`

Después de la instalación, cree una base de datos para nuestro proyecto:

```bash
createdb chap10db
```

##### Opción C: Servicio en la nube

Si no puede instalar software localmente, puede utilizar un servicio gratuito de PostgreSQL en la nube. Supabase ([https://supabase.com](https://supabase.com/)), Neon ([https://neon.tech](https://neon.tech/)) y Railway ([https://railway.app](https://railway.app/)) ofrecen niveles gratuitos más que suficientes para el desarrollo. Cada servicio proporciona una cadena de conexión que pegará en el archivo `.env` de su proyecto.

#### Una breve muestra de SQL

Rara vez escribirá SQL directamente en este proyecto porque Prisma lo maneja por usted. Pero comprender lo que sucede debajo le convertirá en un mejor desarrollador y le ayudará a depurar problemas cuando surjan. Estas son las sentencias SQL fundamentales que corresponden a las operaciones que realizaremos a través de Prisma:

```sql
-- Create a table CREATE TABLE users ( id SERIAL PRIMARY KEY, username VARCHAR(100) NOT NULL, email VARCHAR(255) UNIQUE NOT NULL, created_at TIMESTAMP DEFAULT NOW() ); -- Insert a row INSERT INTO users (username, email) VALUES ('jon', 'jon@example.com'); -- Read rows SELECT * FROM users WHERE email = 'jon@example.com'; -- Update a row UPDATE users SET username = 'jonupdated' WHERE id = 1; -- Delete a row DELETE FROM users WHERE id = 1; -- Join two tables SELECT posts.title, users.username FROM posts JOIN users ON posts.author_id = users.id;
```

Cada una de estas sentencias se mapea directamente a un método de Prisma Client que usaremos más adelante: `create`, `findMany`, `update`, `delete` e `include` (para obtener datos relacionados). Cuando Prisma ejecuta una consulta, genera un SQL muy similar al que ve arriba y lo envía a PostgreSQL.

> **Figura 10.3** – Relación de tablas: users y posts

---

### Sección 3: Comprensión de Prisma ORM

Eso cubre el lado de la base de datos. Lo siguiente es Prisma, el ORM que usaremos para interactuar con PostgreSQL desde TypeScript.

#### ¿Qué es Prisma?

Prisma es un ORM para Node.js y TypeScript. En la clasificación que discutimos anteriormente, se ubica en la categoría de **Data Mapper, schema-first y ORM completo**. Usted define su modelo de datos una vez en un archivo de esquema dedicado, y Prisma genera los tipos de TypeScript, las tablas de la base de datos y la API de consultas a partir de esa única definición.

Prisma tiene tres pilares fundamentales:
1. **Prisma Schema**: Un archivo declarativo donde define su modelo de datos, incluidos modelos (tablas), campos (columnas), relaciones y restricciones. Todo lo demás se genera a partir de este archivo.
2. **Prisma Migrate**: Un sistema de migración que toma los cambios en su esquema y genera archivos de migración SQL versionados. Estos archivos se almacenan en su proyecto y se aplican a la base de datos en orden, lo que le brinda un historial completo de cada cambio de esquema.
3. **Prisma Client**: Un generador de consultas seguro en cuanto a tipos (*type-safe*) autogenerado. Cuando ejecuta `prisma generate`, Prisma lee su esquema y produce un cliente TypeScript con métodos para cada modelo y relación.

#### Arquitectura de Prisma 7

Prisma 7 rediseñó por completo cómo funciona la canalización de consultas (*query pipeline*):

- En versiones anteriores de Prisma (versiones 1 a 6), el motor de consultas estaba escrito en Rust y se ejecutaba como un binario separado junto con su proceso de Node.js. Cuando su código TypeScript llamaba a un método de Prisma, los datos debían serializarse, enviarse a través del límite del proceso al motor de Rust, convertirse a SQL, enviarse a la base de datos y luego el resultado tenía que viajar de regreso a través del mismo límite. Este paso de serialización agregaba sobrecarga a cada consulta.
- **Prisma 7** elimina este límite por completo. El motor de consultas basado en Rust ha sido reemplazado por un **Compilador de Consultas TypeScript/WASM** que se ejecuta directamente dentro de su proceso de Node.js. Su código TypeScript llama a Prisma Client, que utiliza el compilador de consultas compilado en WASM para generar SQL en el mismo tiempo de ejecución y luego lo envía directamente a PostgreSQL a través del controlador estándar `pg`. Sin límite de serialización, sin proceso separado.

Los paquetes de despliegue son mucho más pequeños (no hay binario de Rust que enviar) y la sobrecarga de serialización entre dos tiempos de ejecución desaparece.

Este cambio arquitectónico también significa que Prisma 7 utiliza **adaptadores de controladores** (*driver adapters*) para conectarse a la base de datos. En lugar de incluir su propia lógica de conexión, Prisma delega en el controlador estándar `pg` a través del paquete `@prisma/adapter-pg`. Usted pasa este adaptador al crear Prisma Client. La URL de conexión ahora se proporciona en tiempo de ejecución a través del adaptador, no en el archivo de esquema.

> [!NOTE]
> Prisma 7 se lanzó en noviembre de 2025. Si encuentra tutoriales o documentación más antiguos que mencionan un "binario de motor de consultas" o "motor de Rust", se refieren a Prisma 6 o anterior.

> **Figura 10.4** – Evolución de la arquitectura de Prisma: Prisma 6 vs. Prisma 7

#### Cómo encaja Prisma en nuestra pila

Nuestras rutas de Express manejan las solicitudes HTTP y llaman a los métodos de Prisma Client. El cliente compila esas llamadas en SQL, las envía a PostgreSQL y mapea los resultados de nuevo en objetos TypeScript tipados.

> **Figura 10.5** – Prisma en la pila de aplicaciones

Dado que Prisma Client se genera a partir de su esquema, cada modelo, campo y relación del esquema se convierte en un método, filtro o tipo de retorno tipado en el cliente generado. Después de cambiar su esquema, debe ejecutar `prisma generate` para actualizar el cliente. Una vez que lo haga, TypeScript marcará cada lugar de su código que haga referencia a un campo renombrado o eliminado.

Comparativa de tres enfoques:
- **SQL sin procesar**: Escribe cadenas SQL manualmente. Sin seguridad de tipos ni autocompletado. Los errores se detectan en tiempo de ejecución.
- **Constructores de consultas (como Knex)**: Crea consultas con llamadas a métodos encadenables. Seguridad de tipos parcial.
- **Prisma**: Llama a métodos tipados en el cliente generado. Seguridad de tipos completa para cada operación, incluidas relaciones anidadas, filtros y agregaciones.

---

### Sección 4: Configuración de nuestro proyecto

Comenzaremos con el patrón de API de Express que ya conocemos del [Capítulo 9](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/09-aprendizaje-de-express.md) y agregaremos gradualmente Prisma y PostgreSQL.

#### El punto de partida

1. Cree una nueva carpeta llamada `Chap10` e inicialice el proyecto:

```bash
mkdir Chap10 cd Chap10 npm init -y
```

2. Instale las dependencias y configure el `package.json` inicial:

```json
{ "name": "chap10", "version": "1.0.0", "type": "module", "scripts": { "dev": "tsx watch src/app.ts", "build": "tsc", "start": "node dist/app.js" }, "dependencies": { "express": "5.2.1" }, "devDependencies": { "@types/express": "5.0.6", "@types/node": "25.6.0", "tsx": "4.21.0", "typescript": "6.0.3" } }
```

3. Cree el archivo `tsconfig.json`:

```json
{ "compilerOptions": { "target": "ES2023", "module": "NodeNext", "moduleResolution": "NodeNext", "outDir": "./dist", "rootDir": "./src", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "forceConsistentCasingInFileNames": true, "resolveJsonModule": true, "declaration": true, "sourceMap": true }, "include": ["src/**/*"], "exclude": ["node_modules", "dist"] }
```

4. Cree el archivo `src/app.ts` con un servidor Express básico:

```typescript
import express, { Request, Response, NextFunction } from "express"; import router from "./routes.js"; const app = express(); app.use(express.json()); app.use(router); app.use((err: Error, req: Request, res: Response, next: NextFunction) => { console.error(err.message); res.status(500).json({ error: "Internal server error" }); }); const PORT = process.env.PORT || 8000; app.listen(PORT, () => { console.log(`Express server running on port ${PORT}`); }); export default app;
```

5. Cree `src/routes.ts` con datos en memoria:

```typescript
import { Router, Request, Response } from "express"; const router = Router(); // --- In-memory data (the problem we will solve) --- interface User { id: number; username: string; email: string; } interface Post { id: number; title: string; content: string; published: boolean; authorId: number; } const users: User[] = [ { id: 1, username: "jon", email: "jon@example.com" }, { id: 2, username: "dave", email: "dave@example.com" }, { id: 3, username: "lin", email: "lin@example.com" }, ]; const posts: Post[] = [ { id: 1, title: "First Post", content: "Hello world", published: true, authorId: 1 }, { id: 2, title: "Draft Post", content: "Work in progress", published: false, authorId: 1 }, { id: 3, title: "Another Post", content: "Some content here", published: true, authorId: 2 }, ];
```

Ahora agregamos los controladores de ruta:

```typescript
// --- User routes --- router.get("/api/v1/users", (req: Request, res: Response) => { res.status(200).json(users); }); router.get("/api/v1/users/:id", (req: Request, res: Response) => { const user = users.find((usr) => usr.id === Number(req.params.id)); if (!user) { res.status(404).json({ error: "User not found" }); return; } res.status(200).json(user); }); router.post("/api/v1/users", (req: Request, res: Response) => { const maxId = Math.max(...users.map((usr) => usr.id)); const newUser: User = { id: maxId + 1, ...req.body }; users.push(newUser); res.status(201).json(newUser); }); // --- Post routes --- router.get("/api/v1/posts", (req: Request, res: Response) => { res.status(200).json(posts); }); router.get("/api/v1/posts/:id", (req: Request, res: Response) => { const post = posts.find((p) => p.id === Number(req.params.id)); if (!post) { res.status(404).json({ error: "Post not found" }); return; } // manually attach the author const author = users.find((usr) => usr.id === post.authorId); res.status(200).json({ ...post, author }); }); export default router;
```

#### Inicialización de Prisma

1. Instale los paquetes requeridos:

```bash
npm install @prisma/client@7.8.0 @prisma/adapter-pg@7.8.0 pg@8.20.0 dotenv@17.4.2 npm install -D prisma@7.8.0 @types/pg@8.20.0
```

2. Inicialice Prisma:

```bash
npx prisma init --datasource-provider postgresql
```

3. Actualice el archivo `.env` con la cadena de conexión correspondiente:

```env
DATABASE_URL="postgresql://myuser:mypassword@localhost:5432/chap10db?schema=public"
```

4. Agregue `.env` y el directorio del cliente generado a `.gitignore`:

```gitignore
node_modules/ dist/ .env src/generated/
```

#### Creación de prisma.config.ts (nuevo en Prisma 7)

Cree `prisma.config.ts` en la raíz del proyecto:

```typescript
import "dotenv/config"; import { defineConfig } from "prisma/config"; export default defineConfig({ schema: "prisma/schema.prisma", migrations: { path: "prisma/migrations", }, datasource: { url: process.env.DATABASE_URL!, }, });
```

> [!IMPORTANT]
> La línea `import "dotenv/config";` en la parte superior es crítica. A diferencia de las versiones anteriores de Prisma, el archivo `.env` no se carga automáticamente en Prisma 7. Necesitamos importar explícitamente `dotenv/config` para que `process.env.DATABASE_URL` esté disponible.

Actualice la sección `scripts` de `package.json` para agregar comandos de base de datos:

```json
{ "scripts": { "dev": "tsx watch src/app.ts", "build": "tsc", "start": "node dist/app.js", "db:migrate": "npx prisma migrate dev", "db:generate": "npx prisma generate", "db:studio": "npx prisma studio" } }
```

---

### Sección 5: Diseño de un modelo de datos con Prisma Schema

#### Anatomía de un archivo Prisma Schema

Abra `prisma/schema.prisma`. Contiene los bloques `generator` y `datasource`:

```prisma
generator client { provider = "prisma-client" output = "../src/generated/prisma" } datasource db { provider = "postgresql" }
```

- En Prisma 7, `provider = "prisma-client"` reemplaza al antiguo `"prisma-client-js"`.
- El campo `output` coloca el cliente generado en el árbol de fuentes (`src/generated/prisma`).
- La URL ya no se define en `datasource db`, sino en `prisma.config.ts`.

#### Construcción del modelo User

Reemplace el contenido de `prisma/schema.prisma` con:

```prisma
generator client { provider = "prisma-client" output = "../src/generated/prisma" } datasource db { provider = "postgresql" } model User { id Int @id @default(autoincrement()) username String @db.VarChar(100) email String @unique createdAt DateTime @default(now()) updatedAt DateTime @updatedAt }
```

Atributos utilizados:
- `@id`: Marca el campo como clave primaria.
- `@default(autoincrement())`: Asigna automáticamente un entero incremental.
- `@db.VarChar(100)`: Mapea a `VARCHAR(100)` en PostgreSQL.
- `@unique`: Restricción de unicidad.
- `@default(now())`: Marca de tiempo actual al crear.
- `@updatedAt`: Actualiza automáticamente la marca de tiempo al modificar el registro.

#### Ejecución de nuestra primera migración

Ejecute el comando de migración:

```bash
npx prisma migrate dev --name init
```

Esto genera el archivo SQL en `prisma/migrations/<timestamp>_init/migration.sql`:

```sql
-- CreateTable CREATE TABLE "User" ( "id" SERIAL NOT NULL, "username" VARCHAR(100) NOT NULL, "email" TEXT NOT NULL, "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP, "updatedAt" TIMESTAMP(3) NOT NULL, CONSTRAINT "User_pkey" PRIMARY KEY ("id") ); -- CreateIndex CREATE UNIQUE INDEX "User_email_key" ON "User"("email");
```

#### Adición del modelo Post (uno a muchos)

Agregue el modelo `Post` a `prisma/schema.prisma`:

```prisma
model User { id Int @id @default(autoincrement()) username String @db.VarChar(100) email String @unique posts Post[] createdAt DateTime @default(now()) updatedAt DateTime @updatedAt } model Post { id Int @id @default(autoincrement()) title String @db.VarChar(255) content String? @db.Text published Boolean @default(false) views Int @default(0) author User @relation(fields: [authorId], references: [id], onDelete: Cascade) authorId Int createdAt DateTime @default(now()) updatedAt DateTime @updatedAt @@index([authorId]) @@index([published]) }
```

- `posts Post[]`: Campo de relación virtual en `User`.
- `@relation(fields: [authorId], references: [id], onDelete: Cascade)`: Define la clave foránea y eliminación en cascada.
- `@@index([authorId])`: Crea un índice en la columna de clave foránea.
- `@@index([published])`: Crea un índice para filtrar publicaciones.

Cree la migración para el nuevo modelo:

```bash
npx prisma migrate dev --name add-posts
```

#### Adición de los modelos Profile y Category

Actualice `prisma/schema.prisma` para agregar el modelo `Profile` (uno a uno), el modelo `Category` (muchos a muchos implícito) y el enum `Role`:

```prisma
generator client { provider = "prisma-client" output = "../src/generated/prisma" } datasource db { provider = "postgresql" } model User { id Int @id @default(autoincrement()) username String @db.VarChar(100) email String @unique role Role @default(USER) posts Post[] profile Profile? createdAt DateTime @default(now()) updatedAt DateTime @updatedAt } model Profile { id Int @id @default(autoincrement()) bio String @db.Text avatar String? @db.VarChar(500) user User @relation(fields: [userId], references: [id], onDelete: Cascade) userId Int @unique }
```

A continuación, agregue los modelos `Post` y `Category`, junto con el enum `Role`:

```prisma
model Post { id Int @id @default(autoincrement()) title String @db.VarChar(255) content String? @db.Text published Boolean @default(false) views Int @default(0) author User @relation(fields: [authorId], references: [id], onDelete: Cascade) authorId Int categories Category[] createdAt DateTime @default(now()) updatedAt DateTime @updatedAt @@index([authorId]) @@index([published]) } model Category { id Int @id @default(autoincrement()) name String @unique @db.VarChar(100) posts Post[] } enum Role { USER ADMIN MODERATOR }
```

Cree la migración:

```bash
npx prisma migrate dev --name add-profiles-categories-roles
```

> **Figura 10.6** – Diagrama Entidad-Relación

#### Alternativa: UUIDv7 como clave primaria

```prisma
model User { id String @id @default(dbgenerated("uuidv7()")) @db.Uuid username String @db.VarChar(100) email String @unique }
```

Las ventajas de UUIDv7 sobre los enteros autoincrementales son la ausencia de exposición de IDs secuenciales, generación segura en sistemas distribuidos y mejor ordenamiento cronológico en índices en comparación con UUIDv4.

---

### Sección 6: Trabajo con migraciones

#### ¿Qué son las migraciones?

Una migración es un archivo SQL versionado en `prisma/migrations/<timestamp>_<name>/migration.sql`. Juntos forman un historial tipo Git de cada cambio de esquema.

#### Realización de cambios en el esquema

Ejemplo de adición de un campo `summary` en `Post`:

```prisma
model Post { id Int @id @default(autoincrement()) title String @db.VarChar(255) summary String? @db.VarChar(500) // new field published Boolean @default(false) authorId Int author User @relation(fields: [authorId], references: [id]) }
```

Ejecutar la migración:

```bash
npx prisma migrate dev --name add-post-summary
```

SQL generado:

```sql
-- AlterTable ALTER TABLE "Post" ADD COLUMN "summary" VARCHAR(500);
```

#### Comandos clave de migración

- `prisma migrate dev`: Crea una nueva migración a partir de los cambios del esquema y la aplica en desarrollo.
- `prisma migrate deploy`: Aplica migraciones pendientes en producción sin generar nuevas ni regenerar el cliente.
- `prisma migrate reset`: Elimina la base de datos completa, vuelve a aplicar todas las migraciones y vuelve a ejecutar el script de siembra (*seed*).
- `prisma db push`: Envía el esquema directamente a la base de datos sin crear archivos de migración (útil para prototipado rápido).

#### Personalización de migraciones

Para agregar SQL personalizado (como extensiones o funciones):

```bash
npx prisma migrate dev --create-only --name my-custom-migration
```

Edite el archivo `migration.sql` generado y aplíquelo con:

```bash
npx prisma migrate dev
```

---

### Sección 7: Realización de operaciones CRUD con Prisma Client

#### Configuración de Prisma Client con almacenamiento en caché de instancias

Cree `src/db.ts`:

```typescript
import { PrismaClient } from "./generated/prisma/client.js"; import { PrismaPg } from "@prisma/adapter-pg"; function createPrismaClient() { const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL!, }); return new PrismaClient({ adapter }); } const globalForPrisma = globalThis as unknown as { prisma: PrismaClient | undefined; }; export const prisma = globalForPrisma.prisma ?? createPrismaClient(); if (process.env.NODE_ENV !== "production") { globalForPrisma.prisma = prisma; }
```

#### Actualización del servidor Express

Actualice `src/app.ts`:

```typescript
import "dotenv/config"; import express, { Request, Response, NextFunction } from "express"; import { prisma } from "./db.js"; import router from "./routes/userRoutes.js"; const app = express(); app.use(express.json()); app.use(router); app.use((err: Error, req: Request, res: Response, next: NextFunction) => { console.error(err.message); res.status(500).json({ error: "Internal server error" }); }); const PORT = process.env.PORT || 8000; app.listen(PORT, () => { console.log(`Express server running on port ${PORT}`); }); process.on("SIGINT", async () => { await prisma.$disconnect(); process.exit(0); }); export default app;
```

#### Construcción de las rutas de usuario con Prisma

Cree `src/routes/userRoutes.ts`:

```typescript
import { Router, Request, Response } from "express"; import { prisma } from "../db.js"; const router = Router(); // GET all users router.get("/api/v1/users", async (req: Request, res: Response) => { const users = await prisma.user.findMany(); res.status(200).json(users); }); // GET single user by id router.get("/api/v1/users/:id", async (req: Request, res: Response) => { const user = await prisma.user.findUnique({ where: { id: Number(req.params.id) }, }); if (!user) { res.status(404).json({ error: "User not found" }); return; } res.status(200).json(user); });
```

Operaciones de escritura:

```typescript
// POST create a new user router.post("/api/v1/users", async (req: Request, res: Response) => { const { username, email } = req.body; const user = await prisma.user.create({ data: { username, email }, }); res.status(201).json(user); }); // PUT update a user router.put("/api/v1/users/:id", async (req: Request, res: Response) => { const user = await prisma.user.update({ where: { id: Number(req.params.id) }, data: req.body, }); res.status(200).json(user); }); // DELETE a user router.delete("/api/v1/users/:id", async (req: Request, res: Response) => { await prisma.user.delete({ where: { id: Number(req.params.id) }, }); res.status(204).send(); }); export default router;
```

Pruebe con `curl`:

```bash
# Create a user curl -X POST http://localhost:8000/api/v1/users \ -H "Content-Type: application/json" \ -d '{"username": "jon", "email": "jon@example.com"}' # Verify the user exists curl http://localhost:8000/api/v1/users
```

Reinicie el servidor y verifique:

```bash
curl http://localhost:8000/api/v1/users
```

#### Depuración de consultas de Prisma

Establezca `DEBUG="prisma:query" npm run dev` para ver cada sentencia SQL generada. Con `npx prisma migrate status` puede comprobar el estado de sincronización del esquema.

#### Construcción de las rutas de POST

Actualice `src/app.ts` para montar ambos enrutadores:

```typescript
import "dotenv/config"; import express, { Request, Response, NextFunction } from "express"; import { prisma } from "./db.js"; import userRouter from "./routes/userRoutes.js"; import postRouter from "./routes/postRoutes.js"; const app = express(); app.use(express.json()); app.use(userRouter); app.use(postRouter); app.use((err: Error, req: Request, res: Response, next: NextFunction) => { console.error(err.message); res.status(500).json({ error: "Internal server error" }); }); const PORT = process.env.PORT || 8000; app.listen(PORT, () => { console.log(`Express server running on port ${PORT}`); }); process.on("SIGINT", async () => { await prisma.$disconnect(); process.exit(0); }); export default app;
```

Cree `src/routes/postRoutes.ts`:

```typescript
import { Router, Request, Response } from "express"; import { prisma } from "../db.js"; const router = Router(); // GET all posts (with author info) router.get("/api/v1/posts", async (req: Request, res: Response) => { const posts = await prisma.post.findMany({ include: { author: { select: { id: true, username: true }, }, }, orderBy: { createdAt: "desc" }, }); res.status(200).json(posts); }); // GET single post by id (with full author) router.get("/api/v1/posts/:id", async (req: Request, res: Response) => { const post = await prisma.post.findUnique({ where: { id: Number(req.params.id) }, include: { author: { select: { id: true, username: true, email: true }, }, }, }); if (!post) { res.status(404).json({ error: "Post not found" }); return; } res.status(200).json(post); }); // GET posts by a specific user router.get("/api/v1/users/:id/posts", async (req: Request, res: Response) => { const posts = await prisma.post.findMany({ where: { authorId: Number(req.params.id) }, orderBy: { createdAt: "desc" }, }); res.status(200).json(posts); } );
```

Operaciones de creación y actualización con relaciones:

```typescript
// POST create a new post for a user router.post("/api/v1/posts", async (req: Request, res: Response) => { const { title, content, authorId } = req.body; const post = await prisma.post.create({ data: { title, content, author: { connect: { id: authorId } }, }, include: { author: { select: { id: true, username: true }, }, }, }); res.status(201).json(post); }); // PUT update a post router.put("/api/v1/posts/:id", async (req: Request, res: Response) => { const { title, content, published } = req.body; const post = await prisma.post.update({ where: { id: Number(req.params.id) }, data: { title, content, published }, }); res.status(200).json(post); });
```

Operaciones especializadas con incremento atómico:

```typescript
// PATCH publish a post router.patch("/api/v1/posts/:id/publish", async (req: Request, res: Response) => { const post = await prisma.post.update({ where: { id: Number(req.params.id) }, data: { published: true }, }); res.status(200).json(post); } ); // PATCH increment views router.patch("/api/v1/posts/:id/view", async (req: Request, res: Response) => { const post = await prisma.post.update({ where: { id: Number(req.params.id) }, data: { views: { increment: 1 }, }, }); res.status(200).json(post); } ); // DELETE a post router.delete("/api/v1/posts/:id", async (req: Request, res: Response) => { await prisma.post.delete({ where: { id: Number(req.params.id) }, }); res.status(204).send(); } ); export default router;
```

#### Adición de rutas de usuario conscientes de relaciones

Actualice `src/routes/userRoutes.ts`:

```typescript
import { Router, Request, Response } from "express"; import { prisma } from "../db.js"; const router = Router(); // GET all users (with profile and post count) router.get("/api/v1/users", async (req: Request, res: Response) => { const users = await prisma.user.findMany({ include: { profile: true, _count: { select: { posts: true } }, }, }); res.status(200).json(users); }); // GET single user by id (full detail) router.get("/api/v1/users/:id", async (req: Request, res: Response) => { const user = await prisma.user.findUnique({ where: { id: Number(req.params.id) }, include: { profile: true, posts: { orderBy: { createdAt: "desc" }, include: { categories: true, }, }, }, }); if (!user) { res.status(404).json({ error: "User not found" }); return; } res.status(200).json(user); });
```

Creación y actualización anidadas:

```typescript
// POST create user (with optional profile) router.post("/api/v1/users", async (req: Request, res: Response) => { const { username, email, role, bio } = req.body; const user = await prisma.user.create({ data: { username, email, role, profile: bio ? { create: { bio } } : undefined, }, include: { profile: true }, }); res.status(201).json(user); }); // PUT update user router.put("/api/v1/users/:id", async (req: Request, res: Response) => { const { username, email, role } = req.body; const user = await prisma.user.update({ where: { id: Number(req.params.id) }, data: { username, email, role }, }); res.status(200).json(user); });
```

Operación `upsert` y eliminación:

```typescript
// PUT create or update user profile router.put("/api/v1/users/:id/profile", async (req: Request, res: Response) => { const userId = Number(req.params.id); const { bio, avatar } = req.body; const profile = await prisma.profile.upsert({ where: { userId }, update: { bio, avatar }, create: { bio, avatar, userId }, }); res.status(200).json(profile); } ); // DELETE user (cascades to profile and posts) router.delete("/api/v1/users/:id", async (req: Request, res: Response) => { await prisma.user.delete({ where: { id: Number(req.params.id) }, }); res.status(204).send(); } ); export default router;
```

#### Adición de soporte de categorías a los posts

Agregue estas dos rutas al final de `src/routes/postRoutes.ts`:

```typescript
// PATCH add categories to a post router.patch("/api/v1/posts/:id/categories/add", async (req: Request, res: Response) => { const { categoryNames } = req.body; const post = await prisma.post.update({ where: { id: Number(req.params.id) }, data: { categories: { connectOrCreate: categoryNames.map((name: string) => ({ where: { name }, create: { name }, })), }, }, include: { categories: true }, }); res.status(200).json(post); } ); // PATCH remove a category from a post router.patch("/api/v1/posts/:id/categories/remove", async (req: Request, res: Response) => { const { categoryName } = req.body; const post = await prisma.post.update({ where: { id: Number(req.params.id) }, data: { categories: { disconnect: { name: categoryName }, }, }, include: { categories: true }, }); res.status(200).json(post); } ); export default router;
```

| Método HTTP | Operación de Prisma | Descripción |
| :--- | :--- | :--- |
| **GET** | `findMany` / `findUnique` | Recuperar registros |
| **POST** | `create` | Crear un nuevo registro |
| **PUT** | `update` | Actualización completa de un registro |
| **PATCH** | `update` (parcial) | Actualización parcial de un registro |
| **DELETE** | `delete` | Eliminar un registro |

*Tabla 10.1 - Métodos HTTP a operaciones de Prisma*

---

### Sección 8: Comprensión de relaciones y consultas avanzadas

#### Filtrado avanzado

Actualice la ruta GET de posts en `src/routes/postRoutes.ts`:

```typescript
import { Prisma } from "../generated/prisma/client.js"; router.get("/api/v1/posts", async (req: Request, res: Response) => { const { search, published, category, page = "1", limit = "10" } = req.query; const where: Prisma.PostWhereInput = {}; if (published !== undefined) { where.published = published === "true"; } if (search) { where.OR = [ { title: { contains: String(search), mode: "insensitive" } }, { content: { contains: String(search), mode: "insensitive" } }, ]; } if (category) { where.categories = { some: { name: String(category) } }; } const pageNum = Math.max(1, Number(page) || 1); const pageSize = Math.max(1, Number(limit) || 10); const [posts, total] = await Promise.all([ prisma.post.findMany({ where, skip: (pageNum - 1) * pageSize, take: pageSize, orderBy: { createdAt: "desc" }, include: { author: { select: { id: true, username: true } }, }, }), prisma.post.count({ where }), ]); res.status(200).json({ data: posts, meta: { total, page: pageNum, totalPages: Math.ceil(total / pageSize) }, }); });
```

Operadores de filtro de relación disponibles en Prisma:
- `some`: Al menos una coincidencia.
- `every`: Todas coinciden.
- `none`: Ninguna coincidencia.

El patrón `Promise.all([findMany, count])` ejecuta ambas consultas en paralelo para calcular el total de páginas eficientemente.

---

### Sección 9: Aprendizaje de transacciones y manejo de errores

#### Construcción de un middleware de manejo de errores

Cree `src/middleware/errorHandler.ts`:

```typescript
import { Request, Response, NextFunction } from "express"; import { Prisma } from "../generated/prisma/client.js"; export function prismaErrorHandler( err: Error, req: Request, res: Response, next: NextFunction ) { if (err instanceof Prisma.PrismaClientKnownRequestError) { switch (err.code) { case "P2002": { // Unique constraint violation res.status(409).json({ error: `A record with that value already exists`, }); return; } case "P2025": { // Record not found (update/delete on missing row, // or connect to a non-existent relation) res.status(404).json({ error: "Record not found", }); return; } case "P2003": { // Foreign key constraint failure // (e.g. deleting a parent row when onDelete is Restrict) res.status(409).json({ error: "Cannot complete operation due to a " + "related record constraint", }); return; } default: { console.error(`Prisma error ${err.code}: ${err.message}`); res.status(500).json({ error: "Database error" }); return; } } } if (err instanceof Prisma.PrismaClientValidationError) { res.status(400).json({ error: "Invalid data provided", }); return; } // Pass non-Prisma errors to the next handler next(err); } export function generalErrorHandler( err: Error, req: Request, res: Response, next: NextFunction ) { console.error(err.message); res.status(500).json({ error: "Internal server error" }); }
```

Actualice `src/app.ts` para usar el nuevo middleware:

```typescript
import "dotenv/config"; import express from "express"; import { prisma } from "./db.js"; import userRouter from "./routes/userRoutes.js"; import postRouter from "./routes/postRoutes.js"; import { prismaErrorHandler, generalErrorHandler, } from "./middleware/errorHandler.js"; export const app = express(); app.use(express.json()); app.use(userRouter); app.use(postRouter); app.use(prismaErrorHandler); app.use(generalErrorHandler); if (process.env.NODE_ENV !== "test") { const PORT = process.env.PORT || 8000; app.listen(PORT, () => { console.log(`Express server running on port ${PORT}`); }); } process.on("SIGINT", async () => { await prisma.$disconnect(); process.exit(0); });
```

#### Transacciones secuenciales

Cree `src/routes/transactionRoutes.ts`:

```typescript
import { Router, Request, Response, NextFunction } from "express"; import { prisma } from "../db.js"; const router = Router(); // POST publish all draft posts by an author (sequential transaction) router.post( "/api/v1/authors/:id/publish-all", async (req: Request, res: Response, next: NextFunction) => { try { const authorId = Number(req.params.id); const [user, updateResult] = await prisma.$transaction([ prisma.user.findUniqueOrThrow({ where: { id: authorId }, }), prisma.post.updateMany({ where: { authorId, published: false }, data: { published: true }, }), ]); res.status(200).json({ message: `Published ${updateResult.count} posts` + ` for ${user.username}`, }); } catch (err) { next(err); } } );
```

#### Transacciones interactivas

Agregue la ruta de transferencia de publicaciones a `transactionRoutes.ts`:

```typescript
// POST transfer all posts from one author to another router.post( "/api/v1/posts/transfer", async (req: Request, res: Response, next: NextFunction) => { try { const { fromAuthorId, toAuthorId } = req.body; const result = await prisma.$transaction(async (tx) => { // Verify both users exist const fromUser = await tx.user.findUniqueOrThrow({ where: { id: fromAuthorId }, }); const toUser = await tx.user.findUniqueOrThrow({ where: { id: toAuthorId }, }); // Count posts to transfer const postCount = await tx.post.count({ where: { authorId: fromAuthorId }, }); if (postCount === 0) { throw new Error( `${fromUser.username} has no posts to transfer` ); } // Transfer all posts await tx.post.updateMany({ where: { authorId: fromAuthorId }, data: { authorId: toAuthorId }, }); return { transferred: postCount, from: fromUser.username, to: toUser.username, }; }); res.status(200).json(result); } catch (err) { next(err); } } );
```

Monte el enrutador de transacciones en `src/app.ts`:

```typescript
import transactionRouter from "./routes/transactionRoutes.js"; // ... after the existing app.use(postRouter) line: app.use(transactionRouter);
```

> **Figura 10.7** – Flujo de transacción: Rutas de éxito y fallo

#### Sembrado de bases de datos (Database Seeding)

Configure la siembra en `package.json`:

```json
{ "scripts": { "db:seed": "tsx prisma/seed.ts", "db:generate:sql": "npx prisma generate --sql" }, "prisma": { "seed": "tsx prisma/seed.ts" } }
```

Cree `prisma/seed.ts`:

```typescript
import "dotenv/config"; import { PrismaClient } from "../src/generated/prisma/client.js"; import { PrismaPg } from "@prisma/adapter-pg"; const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL!, }); const prisma = new PrismaClient({ adapter }); async function main() { // Clean existing data (reverse dependency order) await prisma.$transaction([ prisma.post.deleteMany(), prisma.profile.deleteMany(), prisma.user.deleteMany(), prisma.category.deleteMany(), ]); const ts = await prisma.category.create({ data: { name: "TypeScript" }, }); await prisma.user.create({ data: { username: "jon", email: "jon@example.com", role: "ADMIN", profile: { create: { bio: "Full-stack developer" }, }, posts: { create: { title: "Getting Started with TypeScript", content: "TypeScript adds static typing to JavaScript.", published: true, views: 142, categories: { connect: [{ id: ts.id }] }, }, }, }, }); console.log("Seeding complete."); } main() .catch((e) => { console.error("Seeding failed:", e); process.exit(1); }) .finally(async () => { await prisma.$disconnect(); });
```

Ejecute la siembra con `npm run db:seed` y explore los datos visualmente con `npm run db:studio`.

#### SQL sin procesar y TypedSQL

Uso de `$queryRaw` con literales de plantilla etiquetados:

```typescript
const stats = await prisma.$queryRaw` SELECT u.id AS "authorId", u.username, COUNT(p.id)::int AS "totalPosts", COALESCE(SUM(p.views), 0)::int AS "totalViews" FROM "User" u LEFT JOIN "Post" p ON u.id = p."authorId" GROUP BY u.id, u.username ORDER BY "totalViews" DESC `;
```

Uso de **TypedSQL**:

Habilite la característica en `schema.prisma`:

```prisma
generator client { provider = "prisma-client" output = "../src/generated/prisma" previewFeatures = ["typedSql"] }
```

Cree `prisma/sql/getAuthorStats.sql`:

```sql
-- prisma/sql/getAuthorStats.sql SELECT u.id AS "authorId", u.username, COUNT(p.id)::int AS "totalPosts", COALESCE(SUM(p.views), 0)::int AS "totalViews" FROM "User" u LEFT JOIN "Post" p ON u.id = p."authorId" GROUP BY u.id, u.username ORDER BY "totalViews" DESC;
```

Ejecute `npx prisma generate --sql` y utilice la función generada:

```typescript
import { getAuthorStats } from "../generated/prisma/sql/getAuthorStats.js"; const stats = await prisma.$queryRawTyped(getAuthorStats());
```

---

### Sección 10: Pruebas de código de base de datos

#### Estrategia de pruebas

- **Pruebas unitarias con un Prisma Client simulado**: Reemplazan la base de datos real con un objeto mock (`vitest-mock-extended`). Rápidas y aisladas.
- **Pruebas de integración con una base de datos real**: Utilizan una base de datos PostgreSQL real independiente (`chap10db_test`). Verifican restricciones y consultas reales.

#### Configuración de la infraestructura de pruebas

Instale las dependencias de prueba:

```bash
npm install -D vitest@4.1.5 vitest-mock-extended@4.0.0 supertest@7.2.2 @types/supertest@7.2.0 dotenv-cli@8.0.0
```

Cree `vitest.config.ts`:

```typescript
import { defineConfig } from "vitest/config"; export default defineConfig({ test: { globals: true, environment: "node", fileParallelism: false, }, });
```

Cree `.env.test`:

```env
DATABASE_URL="postgresql://myuser:mypassword@localhost:5432/chap10db_test?schema=public" NODE_ENV="test"
```

Cree la base de datos de pruebas:

```bash
docker exec chap10-postgres createdb -U myuser chap10db_test
```

Agregue scripts de prueba a `package.json`:

```json
{ "scripts": { "test": "vitest run src/__tests__/unit", "test:watch": "vitest src/__tests__/unit", "test:integration": "dotenv -e .env.test -- vitest run src/__tests__/integration" } }
```

#### Pruebas unitarias con Prisma simulado

Cree `src/__tests__/mocks/prisma.ts`:

```typescript
import { PrismaClient } from "../../generated/prisma/client.js"; import { mockDeep, DeepMockProxy } from "vitest-mock-extended"; export type MockPrismaClient = DeepMockProxy<PrismaClient>; export const prismaMock = mockDeep<PrismaClient>();
```

Cree `src/__tests__/unit/users.test.ts`:

```typescript
import { describe, it, expect, vi, beforeEach } from "vitest"; import { prismaMock } from "../mocks/prisma.js"; vi.mock("../../db.js", () => ({ prisma: prismaMock, })); import request from "supertest"; import { app } from "../../app.js"; describe("User routes (unit)", () => { beforeEach(() => { vi.clearAllMocks(); }); it("GET /api/v1/users returns a list of users", async () => { prismaMock.user.findMany.mockResolvedValue([ { id: 1, username: "jon", email: "jon@example.com" }, ] as any); const res = await request(app).get("/api/v1/users").expect(200); expect(res.body).toHaveLength(1); expect(res.body[0].username).toBe("jon"); }); });
```

#### Pruebas de integración con una base de datos real

Cree `src/__tests__/integration/setup.ts`:

```typescript
import { PrismaClient } from "../../generated/prisma/client.js"; import { PrismaPg } from "@prisma/adapter-pg"; const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL!, }); export const prisma = new PrismaClient({ adapter }); export async function cleanDb() { await prisma.$transaction([ prisma.post.deleteMany(), prisma.profile.deleteMany(), prisma.user.deleteMany(), prisma.category.deleteMany(), ]); }
```

Cree `src/__tests__/integration/users.integration.test.ts`:

```typescript
import { describe, it, expect, beforeEach, afterAll } from "vitest"; import { prisma, cleanDb } from "./setup.js"; describe("User CRUD (integration)", () => { beforeEach(async () => { await cleanDb(); }); afterAll(async () => { await cleanDb(); await prisma.$disconnect(); }); it("creates and retrieves a user", async () => { const user = await prisma.user.create({ data: { username: "jon", email: "jon@example.com" }, }); const found = await prisma.user.findUnique({ where: { id: user.id }, }); expect(found).not.toBeNull(); expect(found!.username).toBe("jon"); }); it("enforces unique email constraint", async () => { await prisma.user.create({ data: { username: "jon", email: "same@example.com" }, }); await expect( prisma.user.create({ data: { username: "dave", email: "same@example.com" }, }) ).rejects.toThrow(); }); });
```

Ejecute las migraciones en la base de datos de pruebas y corra las pruebas de integración:

```bash
dotenv -e .env.test -- npx prisma migrate deploy npm run test:integration
```

---

### Sección: Resumen

En este capítulo, transformamos nuestra API de Express de un prototipo frágil en memoria a una aplicación lista para producción respaldada por una base de datos real.

El viaje comenzó comprendiendo por qué son importantes las bases de datos y cómo las bases de datos relacionales organizan los datos en tablas con esquemas, restricciones y relaciones. A partir de ahí, **PostgreSQL** nos brindó el motor: tipos de datos, claves primarias, claves foráneas, índices y transacciones ACID.

**Prisma ORM** conectó todas estas piezas. Definimos nuestro modelo de datos en un archivo de esquema, Migrate convirtió los cambios de esquema en archivos SQL versionados y el Cliente autogenerado nos brindó operaciones de base de datos con seguridad de tipos sin escribir SQL a mano. La nueva arquitectura TypeScript/WASM de Prisma 7 eliminó el antiguo límite del motor de Rust, lo que significa consultas más rápidas y paquetes de implementación más pequeños.

En el lado del modelado de datos, definimos relaciones uno a uno, uno a muchos y muchos a muchos, y luego las aplicamos a PostgreSQL mediante archivos de migración que rastrean cada cambio de esquema.

La capa CRUD dio vida a esos modelos en las rutas de Express. El filtrado, la paginación, la agregación y las consultas de relaciones funcionaron a través de métodos de Prisma Client como `include`, `select`, `connectOrCreate` y operaciones atómicas, manteniendo las interacciones complejas de la base de datos seguras y legibles.

Las transacciones y el manejo de errores hicieron que el sistema fuera confiable. Múltiples operaciones ahora tienen éxito o fallan como una unidad, y nuestro middleware traduce los errores de Prisma en respuestas HTTP claras en lugar de permitir que los errores de la base de datos sin procesar lleguen al cliente. También configuramos la siembra de la base de datos para datos de prueba consistentes y TypedSQL para consultas sin procesar con seguridad de tipos.

Finalmente, probamos todo con enfoques simulados y de base de datos real, basándonos en los patrones del [Capítulo 7](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/07-pruebas-con-vitest-y-react-testing-library.md) y el [Capítulo 9](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/09-aprendizaje-de-express.md).

En el próximo capítulo, uniremos nuestro frontend y backend, construyendo el cliente React que se conecta a la API de Express + Prisma que creamos aquí.
