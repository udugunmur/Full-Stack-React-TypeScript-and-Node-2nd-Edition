# Parte 3: Desarrollo Backend con Node.js y Express

## Capítulo 9: Aprendizaje de Express

### Sección: Introducción

En este capítulo, aprenderemos a crear servidores API utilizando **Express**. En el [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md), ya aprendimos cómo Node puede ayudarnos a crear código de alto rendimiento con JavaScript. En este capítulo entenderemos cuál es la relación entre Node y Express y cómo podemos utilizarlos juntos para crear nuestra Web API.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de cómo Express mejora el desarrollo con Node
- Aprendizaje de las capacidades de Express
- Creación de una Web API con Express
- Pruebas en Node

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar Node y un editor de código JavaScript, como **Visual Studio Code**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap9`.

---

### Sección 1: Comprensión de cómo Express mejora el desarrollo con Node

Como vimos en el [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md), crear servicios HTTP directamente con Node es incómodo y engorroso. Tener una API nos haría más productivos. Esto es lo que intenta hacer el framework Express. En esta sección, aprenderemos qué es Express y cómo puede ayudarnos a escribir código más fácilmente para nuestras aplicaciones Node.

Express no es un framework de servidor JavaScript independiente. Es una capa de código que se asienta sobre Node. Además, Express proporciona un rico ecosistema de **middleware** para mejorar y ampliar las capacidades de Node. El middleware consiste en funciones que se conectan a la canalización de procesamiento de solicitudes (*request processing pipeline*), y cada una puede inspeccionar, modificar o actuar sobre el `Request` y el `Response` antes de pasarlos al siguiente paso.

Entonces, ¿qué es Express? Express es una aplicación que procesa solicitudes mediante el uso de middleware. Aquí hay un diagrama simple que muestra el flujo:

> **Figura 9.1** – Flujo de Request-Response en Express

Detallemos el proceso por el que pasan las solicitudes en Express. A medida que ingresan nuevas solicitudes al servidor Express, Express utiliza una canalización para procesarlas:

- **Request & Response**: La canalización comienza cuando los objetos `Request` y `Response` se pasan al siguiente middleware para su procesamiento. Un objeto `Request` contiene toda la información relevante sobre la solicitud del cliente, incluidos los parámetros necesarios. Un objeto `Response` contiene la salida del procesamiento, si la hay, así como elementos como encabezados y códigos de estado.
- **Middleware**: Una forma sencilla de pensar en el middleware es que es un interceptor. Durante el procesamiento de rutas, el middleware puede interceptar un `Request`, visualizándolo y modificándolo de alguna manera. El resultado de esta actividad se puede utilizar luego para afectar directa o indirectamente al `Response`. El procesamiento por middleware se realiza en orden secuencial. Cada middleware puede realizar cualquier acción, desde modificar los objetos `Request` o `Response` hasta manejar autenticación, registro (*logging*) o manejo de errores. Una vez finalizado, debe llamar a la función `next` para pasar el control al siguiente middleware en la cadena. Si un middleware no llama a `next`, la solicitud se colgará y nunca llegará al controlador de ruta (*route handler*).
- **Response**: Una vez que se han ejecutado todos los middleware, un controlador de ruta ejecuta su propia lógica y finaliza el proceso devolviendo una respuesta.

Además de esta capacidad de middleware, Express agrega funciones adicionales a los objetos `Request` y `Response` que mejoran aún más la productividad del desarrollador. Echaremos un vistazo a esas características y exploraremos Express en la siguiente sección.

---

### Sección 2: Aprendizaje de las capacidades de Express

En esta sección, exploraremos Express y aprenderemos más sobre sus capacidades con ejemplos. Creemos un nuevo proyecto usando Express:

1. En la raíz de `Chap9`, cree una nueva carpeta llamada `express-server`.
2. Haga `cd` en la carpeta `express-server` e inicialice nuestro proyecto con el siguiente comando:

```bash
npm init
```

Llamemos a nuestro paquete `express-server` y aceptemos los valores predeterminados para los demás atributos de `package.json`. Abra el archivo `package.json` y agregue esta línea debajo de la propiedad `main`:

```json
"type": "module",
```

Esto establece nuestro estilo de módulo en **ES Modules**.

3. Esta vez, agreguemos un archivo a la raíz del proyecto llamado `.gitignore`, lo que hará que las operaciones de Git ignoren algunos archivos y carpetas. Luego agregue la cadena `node_modules` (sin comillas) dentro del archivo, lo que hace que Git ignore esta carpeta.
4. Escriba el siguiente comando en su terminal y ejecútelo:

```bash
npm i -S express
```

Esto instalará la versión más reciente de Express, que al momento de escribir este artículo es la **5.x**. Express 5 se convirtió en la versión predeterminada en npm en marzo de 2025 tras un largo período de desarrollo.

5. Cree un nuevo archivo de servidor llamado `expressapp.js` y agréguele el siguiente código (usaremos JavaScript por ahora para concentrarnos en aprender Express):

```javascript
import express from "express"; const app = express(); app.listen({ port: 8000 }, () => { console.log("Express Node server has loaded!"); });
```

Como puede ver, creamos una instancia de `express` y luego llamamos a una función llamada `listen` sobre ella. Internamente, la función `app.listen` llama a las funciones `createServer` y `listen` de Node. Si ejecuta este archivo usando `node expressapp`, verá el siguiente mensaje de registro:

> **Figura 9.2** – El archivo expressapp.js en ejecución

Ahora tenemos un servidor Express en ejecución. Sin embargo, no hace nada hasta que agreguemos algún middleware. El middleware para Express se ejecuta bajo varias categorías o secciones principales: hay middleware que se ejecuta para toda la aplicación, hay middleware que se ejecuta solo durante el enrutamiento y hay middleware que se ejecuta ante errores. También hay middleware que es central para Express y que utiliza internamente.

Y, por supuesto, en lugar de implementar nuestro propio código para hacer el trabajo del middleware, también podemos usar paquetes npm que proporcionan middleware de terceros.

Continuemos agregando nuestro propio middleware. Actualice `expressapp.js` con el siguiente código:

```javascript
import express from "express"; const app = express(); app.use((req, res, next) => { console.log("First middleware."); next(); }); app.use((req, res, next) => { res.send("Hello world. I am custom middleware."); }); app.listen({ port: 8000 }, () => { console.log("Express Node server has loaded!"); });
```

Para este primer ejemplo, hemos decidido utilizar el middleware a nivel de aplicación mediante el uso de la función `use` en el objeto `app`. Esto significa que cualquier solicitud para toda la aplicación, independientemente de la ruta, tendrá que procesar estos dos middleware.

Repasemos cada uno de ellos:

- Primero, tenga en cuenta que todo el middleware se procesa en el orden en que se declara. Entonces, en nuestro caso, el middleware que registra en la consola `"First middleware."` siempre se ejecutará primero, y luego nuestro segundo middleware se ejecutará a continuación.
- Segundo, a menos que un middleware sea el último en una cadena, debemos llamar a la función `next` para ir al siguiente middleware, o de lo contrario el procesamiento se detendrá por completo.

El primer middleware solo registra algo de texto, pero el segundo middleware enviará texto a quien llama utilizando la función `send` de Express. La función `send` es muy similar a la función `end` en Node, ya que finaliza el procesamiento, pero también envía un encabezado `Content-Type` de tipo `text/html`. Si estuviéramos usando Node básico, tendríamos que enviar los encabezados explícitamente nosotros mismos.

Ahora, agreguemos middleware para rutas. En Express, un enrutador (*router*) también es un middleware. Tenga en cuenta que técnicamente puede pasar rutas (por ejemplo, la ruta `/routea`) a la función `use`. Sin embargo, es mejor usar el objeto `router` y tener nuestras rutas bajo un solo contenedor. Veamos un ejemplo:

```javascript
import express from "express"; const router = express.Router();
```

Primero, hemos creado nuestro nuevo objeto enrutador a partir del tipo `express.Router`:

```javascript
const app = express(); app.use((req, res, next) => { console.log("First middleware."); next(); }); app.use((req, res, next) => { res.send("Hello world. I am custom middleware."); }); app.use(router);
```

Tenemos el mismo conjunto de middleware que antes agregado al objeto `app`, pero luego, también hemos agregado el objeto `router` a nuestra aplicación como middleware (`app.use(router)`). Nuestro middleware de enrutador se ejecuta solo para las rutas específicas que se definen aquí:

```javascript
router.get("/a", (req, res, next) => { res.send("Hello this is route a"); }); router.post("/c", (req, res, next) => { res.send("Hello this is route c"); });
```

Agregamos dos puntos de conexión (*endpoints*) de ruta a nuestro objeto enrutador: uno para la ruta `/a`, que usa el método `get`, y el otro para la ruta `/c`, que usa la función de método `post`. Estas funciones representan los verbos HTTP posibles. Luego tenemos nuestra función `listen`, que es idéntica a lo que teníamos al inicio de este código:

```javascript
app.listen({ port: 8000 }, () => { console.log("Express Node server has loaded!"); });
```

Guarde el archivo, detenga la ejecución existente y ejecute el archivo nuevamente. Sucederá algo peculiar si vamos a la siguiente URL: `http://localhost:8000/a`. En lugar de ver el texto `"Hello this is route a"`, veremos el texto `"Hello world. I am custom middleware."`. ¿Puede adivinar por qué? Es porque el orden jerárquico del middleware importa. Nuestros dos middleware son middleware a nivel de aplicación y, por lo tanto, siempre se ejecutan primero. Además, y esto es muy importante, dado que nuestro segundo middleware a nivel de aplicación llama a `res.send`, todas las llamadas terminan allí y no pasan al siguiente middleware o ruta.

Elimine o comente la segunda llamada de middleware `app.use` que envía el mensaje `"Hello world. I am custom middleware."`, guarde y ejecute el archivo nuevamente. Intente ir a `http://localhost:8000/a`. Ahora debería ver el siguiente mensaje:

> **Figura 9.3** – Ruta /a sin middleware

Genial, eso funcionó. Como no estamos usando `send`, la llamada continúa al siguiente procesador. Pero ahora intente usar su navegador para ir a `http://localhost:8000/c`. ¿Funciona? No, no funciona y obtiene el mensaje `Cannot GET /c`.

Como habrá adivinado, las llamadas del navegador están predeterminadas para llamadas GET, pero nuestra ruta `/c` es una ruta exclusiva de POST. Por lo tanto, debemos llamar a esta ruta de manera diferente. Si abre su terminal y ejecuta este comando `curl`, funcionará:

```bash
curl --header "Content-Type: application/json" \ --request POST \ --data '{"userid": 1, "message": "hello"}' \ "http://localhost:8000/c"
```

Nuestro comando `curl` realiza una solicitud POST y, por lo tanto, pasará. Recordará que este es el mismo comando que usamos en el capítulo anterior, [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md). Si ejecuta este comando, debería ver esto:

> **Figura 9.4** – Ruta /c

Como puede ver, recibimos el mensaje de texto apropiado. Tenga en cuenta que el parámetro del cuerpo JSON se está ignorando actualmente, pero lo usaremos en el siguiente ejemplo.

Ahora, agreguemos un middleware que analice JSON. En versiones anteriores de Express, este middleware era un paquete independiente, pero ahora es parte del objeto `express`. Deje el código como está pero agregue esta línea justo antes de la primera llamada a `use`:

```javascript
app.use(express.json());
```

Luego, actualice nuestro controlador de ruta `/c` para que su mensaje de texto muestre el valor pasado en el campo `message`:

```javascript
router.post("/c", (req, res, next) => { res .send(`Hello this is route c. Message is ${req.body.message}`); });
```

Ahora guarde el archivo, reinicie el servidor y ejecute el mismo comando `curl` nuevamente. Debería ver el valor de la propiedad `message`, que es `"hello"`, incluido en el resultado de `send` en la terminal.

El `body` representa el contenido de una Solicitud o Respuesta. En el caso de una Solicitud POST, son los parámetros de una solicitud, y en el caso de una Respuesta, es la respuesta o resultado proveniente del servidor.

Ahora, finalmente, hagamos un middleware para errores (*on-error middleware*). Mostraré el código completo esta vez, ya que de lo contrario puede resultar un poco confuso:

```javascript
import express from "express"; const router = express.Router(); const app = express(); app.use(express.json()); app.use((req, res, next) => { console.log("First middleware."); throw new Error("A failure occurred!"); }); app.use(router); router.get("/a", (req, res, next) => { res.send("Hello this is route a"); }); router.post("/c", (req, res, next) => { res.send(`Hello this is route c. Message is ${req.body.message}`); }); app.use((err, req, res, next) => { res.status(500).send(`Error: ${err.message}`); }); app.listen({ port: 8000 }, () => { console.log("Express Node server has loaded!"); });
```

Parece mucho código nuevo, pero repasémoslo:

1. El primer cambio es actualizar el middleware `"First middleware."` para que lance un `throw new Error("A failure occurred!");`.
2. El segundo cambio es agregar un nuevo middleware justo encima de la llamada `app.listen`. Este middleware devuelve un código de estado 500 (*Internal Server Error*) y un mensaje de texto cuando encuentra un error.

> [!IMPORTANT]
> Observe que este middleware de manejo de errores tiene cuatro parámetros: `(err, req, res, next)` en lugar de los tres habituales. Esto no es opcional. Express identifica el middleware de manejo de errores específicamente por el hecho de que declara cuatro parámetros, con el objeto de error como el primero. Si accidentalmente omite el parámetro `err`, Express lo tratará como un middleware normal y nunca capturará los errores.

Ahora vaya a `http://localhost:8000/a` en su navegador y debería ver el mensaje `"Error: A failure occurred!"` en la pantalla. Si va a la ruta `/c`, aparecerá el mismo mensaje.

Tanto nuestro middleware que lanza el error como nuestro middleware de manejo de errores están en el nivel superior. En otras palabras, aunque las rutas se configuraron antes del último middleware de manejo de errores, el middleware a nivel de aplicación siempre se ejecutará primero. Es por eso que después de que nuestro primer middleware lanza el error, el middleware de error lo maneja y responde con un mensaje de error antes de que ocurra cualquier manejo de ruta.

Esta fue una descripción general del framework Express y sus características. Como puede ver, puede hacer que el desarrollo con Node sea bastante más simple y claro. En la siguiente sección, veremos cómo usar Express para crear una Web API.

---

### Sección 3: Creación de una Web API con Express

En esta sección, aprenderemos a crear una **Web API**. Actualmente, es una de las formas más populares de proporcionar datos a través de la web.

¿Qué es una Web API? API significa interfaz de programación de aplicaciones (*Application Programming Interface*). Esto significa que es una forma de que un sistema interactúe con otro. Por lo tanto, una Web API es una API que utiliza tecnologías web para proporcionar servicios de programación a otros sistemas. Tenga en cuenta que "Web API" aquí es un concepto general, no debe confundirse con ASP.NET Web API de Microsoft, que es un framework específico. El estilo arquitectónico más común para las Web APIs es **REST** (*Representational State Transfer*), que mapea verbos HTTP a operaciones de datos, como vimos en el [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md). Una API RESTful normalmente intercambia datos en formato JSON, aunque son posibles otros formatos.

Todas las Web APIs tendrán un punto de conexión (*endpoint*) representado por un URI, que para nuestros propósitos es lo mismo que una URL. Esta ruta debe ser estática y no cambiar. Si se desea un cambio, se espera que el proveedor de la API realice una actualización de versión, dejando el URI anterior intacto y creando un nuevo URI delimitado por un número de versión. Por ejemplo, si un URI comenzó como `/api/v1/users`, la siguiente iteración sería `/api/v2/users`.

Creemos una Web API simple con fines de demostración:

1. Actualicemos nuestro archivo `expressapp.js` con el siguiente código:

```javascript
import express from "express"; const router = express.Router(); const app = express(); app.use(express.json()); app.use((req, res, next) => { console.log("First middleware."); next(); });
```

Todo hasta aquí es igual, excepto que observe que eliminamos la excepción que se lanzaba y agregamos la llamada `next()` para continuar. Ahora reemplace el resto del código con este nuevo código:

```javascript
app.use(router); router.get("/api/v1/users/:id", (req, res, next) => { const users = [ { id: 1, username: "tom", }, { id: 2, username: "jon", }, { id: 3, username: "linda", }, ]; console.log("id", req.params.id); const user = users.find((usr) => usr.id == req.params.id); res.send(`User ${user?.username}`); }); app.listen({ port: 8000 }, () => { console.log("Express Node server has loaded!"); });
```

Después del primer middleware tenemos un nuevo controlador de ruta GET y el URI del endpoint es `/api/v1/users/:id`. Desglosemos este URI:

- Primero, observe que estamos usando la práctica estándar de indicar que este URI es una API y también indicar en qué versión se encuentra (`/api/v1/`).
- Luego indicamos a qué conjunto de datos o acción se relaciona, en este caso `users`.
- Y finalmente tenemos `:id`. La estructura `:<name>` se conoce como un **parámetro de ruta** (*param*) y, como su nombre indica, indica un parámetro que utilizará nuestro endpoint de controlador.

Ahora, si pasamos a la implementación de nuestro endpoint, podemos ver que tiene una matriz codificada de usuarios y usamos el método `users.find` para obtener un solo elemento de usuario. Este elemento de usuario se encuentra utilizando el parámetro del URI al coincidir con `req.params.id`. Y luego, una vez que se encuentra a nuestro usuario, devolvemos un mensaje de cadena que incluye el nombre del usuario.

2. Ejecute este archivo `expressapp.js` actualizado e ingrese esta URL en el navegador: `http://localhost:8000/api/v1/users/2`. Debería ver esto en la pantalla:

> **Figura 9.5** – Solicitud GET de usuario

Como puede ver, se devuelve nuestro segundo usuario, `jon`.

3. A continuación, agregaremos otra ruta, pero esta vez como un endpoint POST. Debajo de la primera ruta, pero antes de la llamada a `listen`, agregue esta ruta:

```javascript
router.post("/api/v1/groups", (req, res, next) => { const groups = [ { id: 1, groupname: "Admins", }, { id: 2, groupname: "Users", }, { id: 3, groupname: "Employees", }, ]; const group = groups.find((grp) => grp.id == req.body.groupid); res.send(`Group ${group.groupname}`); });
```

Observe cómo la estructura de rutas es similar al endpoint anterior. Esta coherencia es una característica importante para una Web API. Sin embargo, observe que la ruta no tiene un parámetro de ruta (`:id`) ya que es una solicitud POST y cualquier parámetro provendrá del cuerpo JSON de la solicitud.

A continuación, nuestra implementación vuelve a tomar un solo elemento de una matriz, pero en este caso, dado que estamos usando un método POST, el parámetro se obtiene del cuerpo, como lo indica la coincidencia de `grp.id` con `req.body.groupid` en el método `groups.find`.

4. Abra su terminal y ejecute este comando:

```bash
curl --header "Content-Type: application/json" \ --request POST \ --data '{"groupid": 1}' \ "http://localhost:8000/api/v1/groups"
```

Debería ver lo siguiente:

> **Figura 9.6** – Solicitud POST de grupo

Como se muestra, se devuelve nuestro primer grupo, `Admins`.

Esta fue una introducción rápida a la creación de una Web API utilizando Express y Node. Tenga en cuenta que en nuestro ejemplo de grupos, usamos POST para recuperar datos con el fin de demostrar cómo leer del cuerpo de la solicitud. En una API real, la recuperación de datos debe usar el método GET, siguiendo las convenciones REST que discutimos anteriormente.

---

### Sección 4: Pruebas en Node (Testing Node)

Ahora que hemos pasado por el [Capítulo 8](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/08-comprension-de-nodejs.md) y nuestra introducción a Express, tenemos una sólida comprensión de los fundamentos de Node. Introduzcamos ahora las pruebas en Node.

Al igual que React, hay varios ejecutores de pruebas disponibles para Node, incluidos Jest y Vitest. Pero en este capítulo, usaremos el **ejecutor de pruebas integrado de Node** (*built-in Node test runner*), que se volvió estable en Node 20. Dado que se incluye con el propio Node, no hay dependencias adicionales que instalar o configurar, lo que lo convierte en una opción natural para las pruebas del lado del servidor. Su API le resultará familiar si ha utilizado Jest o Vitest, aunque, como verá, existen algunas diferencias notables.

Creemos algunos ejemplos del uso del ejecutor de pruebas de Node. Pero primero, creemos un nuevo proyecto:

1. En la raíz de `Chap9`, cree una nueva carpeta llamada `test-node`.
2. Haga `cd` en la carpeta `test-node` e inicialice nuestro proyecto con el siguiente comando:

```bash
npm init
```

Llamemos a nuestro paquete `test-node` y aceptemos los valores predeterminados para los demás atributos de `package.json`. Abra el archivo `package.json` y agregue esta línea debajo de la propiedad `main`:

```json
"type": "module",
```

Esto establece nuestro estilo de módulo en **ES Modules**.

3. Cree el archivo `.gitignore` y luego agregue la cadena `node_modules` (sin comillas) dentro del archivo.

> [!NOTE]
> Asegúrese de detener el servidor anterior antes de comenzar esta sección, ya que interferirá con nuestras pruebas. Además, antes de comenzar, tenga en cuenta que el ejecutor de pruebas de Node tiene una API similar a Jest y Vitest. Sin embargo, como verá, existen algunas diferencias significativas.

Comencemos repasando algunos de los comandos más básicos. Cree un archivo `test.js` y agregue este código. Esta vez, mostraré todas las pruebas a la vez ya que son similares:

```javascript
import { describe, it } from "node:test"; describe.skip("test suite A", () => { it("A first test ", () => { console.log("test ran"); }); }); describe("test suite B", () => { it("B first test ", () => { console.log("test ran"); }); }); describe("test suite C", () => { it("C first test ", () => { console.log("test ran"); }); it("C second test ", { only: true }, () => { console.log("test ran"); }); });
```

Como puede ver, en su mayor parte, el código es bastante similar a Vitest. Tenemos 3 suites de prueba individuales (A, B y C) y cada suite tiene uno o más elementos de prueba:

- Comenzando con el primer `describe`, vemos que agrega una llamada `skip` a la llamada `describe` (`describe.skip`). Agregar este método hace que se omita la prueba o suite de prueba específica.
- Además, en la segunda prueba de la suite de prueba C podemos ver que el segundo parámetro es un objeto con la propiedad `only` establecida en `true`. La propiedad `only` significa que queremos que solo se ejecute esta prueba.
- También tenga en cuenta que no estamos ejecutando ninguna afirmación, solo registros de consola para mostrar qué prueba se ejecutó.

Intentemos ejecutar estas pruebas para ver qué sucede. En la terminal, ejecute este comando:

```bash
node --test
```

Observe que el comando tiene un guion doble. Al igual que Vitest, este comando ejecutará cualquier archivo con `test` o `spec` en el nombre. Una vez que ejecute este comando, debería ver el siguiente resultado en la terminal:

> **Figura 9.7** – Primera ejecución del ejecutor de pruebas de Node

Como puede ver, nuestra suite de pruebas A se omitió, ya que usamos el método `skip`, y las suites B y C, incluidas todas sus pruebas, se ejecutaron. Pero espere, ¿no queríamos que solo se ejecutara la prueba marcada como `only` en la suite de pruebas C? Para que la configuración `only` funcione, debemos agregar otra bandera al ejecutar nuestras pruebas.

Ejecute este comando:

```bash
npm --test --test-only
```

Una vez que ejecute este comando, ahora debería ver esto:

> **Figura 9.8** – Ejecutar solo pruebas con only

Tenga en cuenta que la configuración `only` afecta a todo el archivo y, por lo tanto, todas las demás pruebas se omiten, ya sea que tengan establecida la propiedad `skip` o no.

Veamos algunas características más exclusivas del ejecutor de pruebas de Node. En el caso de Vitest, utiliza `expect` como su función de afirmación principal. El ejecutor de pruebas de Node, sin embargo, utiliza `assert`. Veamos algunos ejemplos.

Cree un nuevo archivo llamado `assert.test.js` y agréguele este código. Tenga en cuenta que para facilitar el seguimiento del código, todas las afirmaciones en estas pruebas serán verdaderas y no fallarán:

```javascript
import { test } from "node:test"; import assert from "node:assert"; test("loose, ==", () => { assert.equal(2, "2"); });
```

Esta primera prueba está realizando una comprobación de igualdad flexible (*loose equality*). En otras palabras, utiliza los signos de doble igual para permitir la coerción de tipos, lo que permite que comparaciones como la que se muestra (`2` vs `"2"`) se consideren equivalentes. El [Capítulo 3](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/03-construyendo-mejores-aplicaciones-con-caracteristicas-de-es6+.md) cubrió la igualdad de JavaScript así como las características básicas del lenguaje JavaScript.

```javascript
test("strict equal, ===", () => { assert.strictEqual(2, 2); const obja = { id: 1, }; const objb = obja; assert.strictEqual(obja, objb); });
```

Esta segunda prueba muestra dos comprobaciones de igualdad estricta (*strict equality*). En el caso de la primera comprobación `assert.strictEqual`, se comprueban tanto los valores como sus tipos. Y en el segundo `assert.strictEqual`, se realiza una comparación entre dos objetos. Los dos objetos serán iguales solo si ambos apuntan a la misma dirección de memoria, lo cual en este caso hacen.

```javascript
test("deep equal, == across properties", () => { assert.deepEqual( { id: 1, }, { id: "1", } ); });
```

En esta prueba vemos una comparación `assert.deepEqual`. Las comprobaciones `deepEqual` comparan las propiedades de todos los objetos para una igualdad flexible.

```javascript
test("deep strict equal, === across properties", () => { assert.deepStrictEqual( { id: 1, }, { id: 1, } ); });
```

Aquí tenemos una prueba para `assert.deepStrictEqual`. Esta comprobación también compara todos los campos pero lo hace como una comprobación de igualdad estricta.

Agreguemos un par de pruebas más:

```javascript
test("not loose, ==", () => { assert.notEqual(3, "2"); });
```

Aquí tenemos la versión negada de la comparación `equal`.

```javascript
test("throws, ==", () => { function thrower() { throw new Error("Failure"); } assert.throws(thrower); });
```

Y finalmente, esta prueba está buscando una excepción al verificar si una función ha lanzado algo.

Si ejecuta estas pruebas, verá que todas pasan.

Muy bien, ahora tenemos una comprensión básica de cómo usar el ejecutor de pruebas de Node. Profundicemos un poco más en las pruebas de Node examinando el **Mocking**. Ya revisamos el mocking para el frontend en el [Capítulo 7](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/07-pruebas-con-vitest-y-react-testing-library.md). Pero veamos cómo hace el mocking el ejecutor de pruebas de Node.

Comencemos con un mock de una sola función. Cree un archivo llamado `mock.test.js` y luego agregue este código:

```javascript
import { test, mock } from "node:test"; import assert from "node:assert"; test("mock single function", () => { const oldEnough = mock.fn((a) => { return false; }); assert.equal(oldEnough(), false); mock.reset(); }); function oldEnough(age) { if (age > 21) return true; return false; }
```

Como puede ver, después de las importaciones, creamos una prueba que usa el objeto `mock` del paquete `node:test`. Usamos este objeto de simulación para crear un mock de la función `oldEnough` que definimos en la parte inferior de nuestro archivo de prueba. Esta función devolverá `true` si la edad es superior a 21 y `false` en caso contrario. En nuestra prueba, nuestra llamada a `mock.fn` anula la función `oldEnough` y devuelve un valor codificado de `false`.

Hacemos una comprobación `assert.equal` en la función `oldEnough` para verificar que devuelve el resultado correcto, pero adicionalmente llamamos a `mock.reset()` al final de nuestra prueba porque estamos simulando con el objeto de simulación global, que afecta a todas las pruebas de este archivo. Por lo tanto, debemos restablecer o borrar los mocks cuando no queramos que otras pruebas se vean afectadas por el mismo mock.

Hagamos ahora otro mock que espíe nuestras funciones. Agregue este código justo después de la primera prueba pero antes de la definición de la función `oldEnough`:

```javascript
test("spy on functions", (ctx) => { const speech = "I'm a person"; ctx.mock.method(person, "speak", () => speech); assert.equal(person.speak(), speech); assert .strictEqual(person.speak.mock.callCount(), 1); assert .strictEqual(person.speak.mock.calls[0].this, person); }); const person = { id: 22, firstname: "dave", speak() { return "hello my name is" + this.firstname; }, };
```

En este código hemos creado un espía de función mediante el uso de la llamada a `ctx.mock.method`. Están sucediendo un par de cosas:

- El objeto `ctx` es un objeto de contexto de prueba que proporciona ciertas utilidades que nos ayudan a ejecutar nuestras pruebas.
- En este caso específico, estamos utilizando el `ctx.mock` local, específico para esta prueba. Esto elimina la necesidad de realizar un reinicio ya que este mock solo afecta a esta prueba actual.
- A continuación, la llamada a `method` es lo que crea nuestro espía. Toma 3 parámetros: primero el objeto que se simula, luego el nombre del método y luego la definición de anulación de la función. Como puede ver, nuestra llamada a `method` toma el objeto literal `person` (que se define después de la prueba), espía su método `speak` y proporciona una definición de anulación que devuelve la cadena codificada `speech`.

Ahora, si ejecutamos estas pruebas utilizando el comando de prueba con el nombre del archivo de prueba:

```bash
node --test mock.test.js
```

Veremos este resultado con dos pruebas aprobadas:

> **Figura 9.9** – Ejecutar pruebas de mock

Hemos completado nuestra descripción general del ejecutor de pruebas de Node. Incorporaremos pruebas en nuestro proyecto final.

Al realizar pruebas de servicios de Node, puede resultar útil utilizar también otras herramientas de ayuda. En las pruebas de Vitest usamos React Testing Library para ayudarnos a probar componentes de React. En la siguiente sección, presentemos `supertest` para ayudar con las pruebas de rutas en Express.

---

### Sección 5: Supertest

Ahora que entendemos los conceptos básicos de las pruebas con el ejecutor de pruebas de Node, usaremos el paquete **supertest** para ayudarnos a probar nuestras rutas de Express. Las pruebas de endpoints pueden ser difíciles porque normalmente tenemos que configurar una instancia de servidor de desarrollo en ejecución, pero usar `supertest` nos permite omitir este paso.

1. Primero, instalemos algunas dependencias en nuestro proyecto `test-node`. Instalaremos `express` y el paquete `supertest` con estos comandos (ejecútelos individualmente):

```bash
npm i express
npm i -D supertest
```

2. A continuación, creemos nuestro archivo de servidor Express. Cree un archivo llamado `app.js` y agregue este código:

```javascript
import express from "express"; const app = express(); app.use(express.json()); export const server = app.listen(8000, () => { console.log("server started"); }); export default app;
```

Como puede ver, creamos nuestra instancia de servidor Express llamada `app`, configuramos nuestro middleware de controlador de cuerpo JSON y luego configuramos nuestra aplicación para escuchar en el puerto 8000. Observe que también configuramos una nueva variable `server`, que usaremos más adelante en nuestras pruebas. Y finalmente hacemos una exportación predeterminada para nuestro objeto `app`.

Actualmente no tenemos ninguna ruta, así que creemos un archivo de rutas ahora. Una vez creado el archivo de rutas, podemos volver a este archivo e importarlo.

3. Cree el archivo `routes.js` y agréguele este código:

```javascript
import { Router } from "express"; const users = [ { id: 1, username: "jon", age: 25, }, { id: 2, username: "dave", age: 35, }, { id: 3, username: "lin", age: 45, }, ];
```

Primero creamos una nueva matriz de usuarios llamada `users`. Esto actuará como un backend simulado para nuestras pruebas.

```javascript
const router = Router(); router.get("/api/v1/users", async (req, res, next) => { res.status(200).json(users); });
```

Aquí hemos creado nuestro objeto enrutador y nuestra primera ruta. Esta ruta utiliza GET y proporciona la lista completa de usuarios como un objeto JSON. Tenga en cuenta también que nuestras rutas se agregan a un objeto de ruta, que agregaremos a nuestro servidor Express como middleware más adelante.

```javascript
router.post("/api/v1/newuser", async (req, res, next) => { try { if (req.body.id <= maxId()) { res.status(500).json({ message: "id is invalid" }); return; } users.push(req.body); res.status(200).json({ id: req.body.id }); } catch (e) { next(e); } }); export default router; export function maxId() { return Math.max(...users.map((usr) => usr.id)); }
```

A continuación, creamos una ruta POST. Esta ruta toma parámetros a través del cuerpo JSON de la solicitud. Primero verifica que el ID de usuario de entrada sea un valor mayor que el ID más grande actual en la matriz `users`. Determinamos el ID más grande utilizando la función `maxId` que se define al final de este código. Si esa verificación es exitosa, luego agregamos el objeto de usuario completo a la matriz `users` haciendo push de `req.body`. Nuevamente, `req.body` es nuestra carga útil de parámetros JSON que contiene el nuevo objeto de usuario. Una vez insertado, devolvemos el nuevo ID como valor de retorno.

Después de definir esta ruta, exportamos nuestro objeto enrutador como la exportación predeterminada. Luego, este código finaliza con nuestra definición de la función `maxId`.

4. Ahora abra el archivo `app.js` nuevamente y justo encima de `app.listen` agregue esta línea:

```javascript
app.use(router);
```

Además, deberá agregar la importación relevante para el objeto `router` en la parte superior de este archivo (`import router from "./routes.js";`).

5. Ahora construyamos nuestras pruebas. Cree un nuevo archivo llamado `routes.test.js` y agregue este código:

```javascript
import { describe, it, after } from "node:test"; import assert from "node:assert"; import request from "supertest"; import app, { server } from "./app.js"; import { maxId } from "./routes.js"; after(() => server.close());
```

Después de las importaciones, podemos ver esta llamada a `after`. Esta función es análoga a la función `afterAll` en Vitest, lo que significa que queremos que se ejecute alguna lógica después de que hayan finalizado todas nuestras pruebas, que en este caso es cerrar nuestro servidor (`server.close()`).

```javascript
describe("route tests", () => { it("get users", async () => { const res = await request(app) .get("/api/v1/users") .expect("Content-Type", /json/) .expect(200); assert.equal(res.body.length, 3); });
```

Aquí, configuramos nuestra suite de prueba `describe` y creamos nuestra primera prueba. Esta prueba está probando el endpoint GET de nuestras rutas:

- La prueba comienza utilizando la función `request` del paquete `supertest`. Esta función nos permite activar nuestra llamada a la API, pero también simula una instancia de servidor en ejecución. Observe que `request` toma la instancia `app` del servidor como parámetro.
- Después de la llamada `request`, le agregamos diferentes funciones:
  - `get`: Este es el método HTTP que queremos simular y también le pasamos la URL a la que debe llamar. Por supuesto, también podemos utilizar cualquiera de los otros métodos como `post`.
  - `expect`: La llamada `expect` es una afirmación y comprueba que nuestro `"Content-Type"` contenga una expresión regular que contenga `"json"`.
  - `expect`: Otra afirmación que comprueba que el código de estado de nuestra respuesta sea `200`.

Una vez que se completa nuestra solicitud `supertest`, usamos la llamada `assert` de Node para asegurarnos de que el recuento de usuarios que recibimos coincida con el recuento esperado.

```javascript
it("insert new user", async () => { const res = await request(app) .post("/api/v1/newuser") .send({ id: maxId() + 1, username: "sam", age: 44, }) .expect("Content-Type", /json/) .expect(200); assert.equal(res.body.id, 4); });
```

Esta es nuestra segunda prueba y esta vez estamos llamando al endpoint `newuser` para crear y agregar un nuevo usuario. Llamamos a nuestra función `request` nuevamente y luego usamos un método POST con la URL adecuada para intentar crear un nuevo usuario. Después de llamar a la URL correcta, tenemos una nueva función, `send`. Dado que estamos realizando una llamada POST, estamos usando `send` para proporcionar los parámetros al cuerpo de la solicitud como JSON. A continuación, usamos `expect` nuevamente para verificar que el resultado sea JSON y otro `expect` para asegurarnos de que se devolvió un estado de éxito. Y finalmente tenemos un `assert` que verifica que el valor del ID devuelto coincida con el valor 4 (el ID más reciente). Hagamos una prueba más y manejemos un caso especial:

```javascript
it("insert new user same id fails", async () => { const res = await request(app) .post("/api/v1/newuser") .send({ id: 3, username: "yam", age: 33, }) .expect("Content-Type", /json/); assert.notEqual(res.status, 200); }); });
```

Esta es nuestra tercera y última prueba, pero es un poco inusual. En este caso, queremos activar deliberadamente un error de la API y confirmar que responde correctamente. Entonces, una vez más, comenzamos con una llamada a `request`. El resto del código de solicitud es similar, excepto que enviamos deliberadamente un valor de ID incorrecto, que sabemos que es menor o igual que el ID máximo actual. Además, no realizamos una verificación `expect` para el código de estado 200, ya que no deberíamos recibir 200 de vuelta. Y finalmente, hacemos un `assert`, pero esta vez usamos `assert.notEqual` y verificamos que el estado de nuestra solicitud no sea igual a 200. Hacemos esto porque sabemos que cuando este endpoint recibe un ID no válido, devuelve un código de estado de 500 (*Internal Server Error*).

Si ejecutamos este código con este comando:

```bash
node --test routes.test.js
```

Debería ver este resultado:

> **Figura 9.10** – Pruebas de API con Supertest

Como puede ver, nuestras 3 pruebas pasan.

Ahora sabemos cómo probar código Node y endpoints de API. Las pruebas que escribimos en esta sección se conocen como **pruebas de integración** (*integration tests*) porque verifican que múltiples capas de nuestra aplicación (enrutamiento, middleware, análisis de solicitudes y formato de respuestas) funcionen juntas correctamente. Esto es diferente de las pruebas unitarias que escribimos anteriormente, que probaban funciones individuales de forma aislada.

En una aplicación de producción, una suite de pruebas saludable suele combinar ambos enfoques:

- Las **pruebas unitarias** cubren la lógica de negocio y las funciones de utilidad, proporcionando retroalimentación rápida cuando algo falla.
- Las **pruebas de integración**, como las que creamos con `supertest`, verifican que nuestros endpoints se comporten correctamente desde la perspectiva de quien los llama, incluidos los códigos de estado, los encabezados y las cargas útiles de respuesta.
- Una práctica recomendada común es extraer la lógica de negocio de los controladores de ruta a funciones de servicio independientes que se puedan probar unitariamente de forma independiente y luego usar pruebas de integración para verificar el contrato HTTP y el comportamiento del middleware.

Un consejo práctico que vale la pena señalar es la **gestión de puertos**. En nuestro ejemplo, codificamos el puerto 8000, pero en un entorno de prueba real esto puede causar conflictos cuando se ejecutan varias suites de prueba en paralelo. Un patrón común es dejar que el servidor elija un puerto disponible aleatorio pasando `0` como número de puerto, y `supertest` manejará la conexión automáticamente ya que acepta la instancia de la aplicación Express directamente.

---

### Sección: Resumen

En este capítulo, exploramos **Express**, el framework más utilizado para crear aplicaciones web sobre Node.js. Comenzamos comprendiendo cómo Express mejora el desarrollo de Node puro a través de su canalización de middleware, donde cada solicitud pasa a través de una cadena de funciones que pueden inspeccionar, modificar o responder antes de llegar al controlador de ruta final. Vimos la diferencia entre el middleware a nivel de aplicación, el middleware a nivel de ruta y el middleware de manejo de errores, y aprendimos que Express identifica los controladores de errores por su firma de cuatro parámetros `(err, req, res, next)`.

Luego creamos una Web API RESTful con endpoints versionados, manejamos solicitudes GET y POST, analizamos cuerpos de solicitudes JSON y usamos parámetros de ruta para recuperar recursos específicos. A lo largo del camino, revisamos los fundamentos de HTTP como códigos de estado, encabezados y la importancia de seguir las convenciones REST, incluido el concepto de idempotencia.

Finalmente, introdujimos las pruebas de integración con `supertest` y el ejecutor de pruebas de Node, verificando que nuestros endpoints devuelvan los códigos de estado, encabezados y cargas útiles de respuesta correctos sin necesidad de una instancia de servidor en ejecución. También discutimos cómo equilibrar las pruebas unitarias para la lógica de negocio aislada con las pruebas de integración para el comportamiento HTTP.

En el próximo capítulo, comenzaremos a construir el cliente React para nuestro proyecto principal, utilizando TypeScript tanto en el frontend como en el backend.
