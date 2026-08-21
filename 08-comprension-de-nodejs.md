# Parte 3: Desarrollo Backend con Node.js y Express

## Capítulo 8: Comprensión de Node.js

### Sección: Introducción

En este capítulo, aprenderemos sobre **NodeJS** (comúnmente conocido como **Node**). Entenderemos cómo Node puede ayudarnos a crear servicios web de alto rendimiento. También comprenderemos por qué Node es más que un simple framework de servidor.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de cómo funciona Node
- Aprendizaje de las capacidades de Node
- Aprendizaje de la depuración

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar Node (lo haremos juntos en este capítulo) y un editor de código JavaScript, como **Visual Studio Code**. También necesitará instalar la utilidad de línea de comandos `curl` (los usuarios de Mac y Linux ya deberían tenerla; los usuarios de Windows pueden necesitar instalarla).

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap8`.

---

### Sección 1: Comprensión de cómo funciona Node

¿Qué es exactamente Node? ¿Es un entorno de ejecución (*runtime*)? ¿Es un intérprete de lenguaje? ¿Tiene una API contra la que pueda programar? ¿Es una biblioteca con la que pueda construir? ... Sí.

Node es uno de los entornos de ejecución de programación más populares del mundo. Se utiliza como la tecnología central para millones de sitios web. Las razones de esto son muchas: es relativamente fácil de programar, es de muy alto rendimiento y utiliza JavaScript, lo que permite la creación de aplicaciones full-stack utilizando un solo lenguaje. Todas estas capacidades hacen de Node una excelente opción si su objetivo es la web. En esta sección, exploraremos la arquitectura de Node y cómo logra su impresionante rendimiento.

Para empezar, es importante darse cuenta de que Node no es una tecnología específica de servidor. En realidad, es un conglomerado de diferentes tecnologías. Estas tecnologías juntas hacen de Node un entorno de ejecución de programación de propósito general.

Para entender Node, ayuda trazar una analogía con el navegador web. El navegador en sí sirve como un entorno de ejecución para JavaScript (junto con HTML y CSS). Se basa en un motor de JavaScript central para proporcionar capacidades fundamentales del lenguaje. Este motor incluye un intérprete para analizar el código, emparejado con un compilador **Just-In-Time (JIT)** que traduce las operaciones ejecutadas con frecuencia en código máquina optimizado en tiempo de ejecución para un rendimiento máximo.

Además de este núcleo, el navegador proporciona un contenedor de memoria seguro para que se ejecuten las aplicaciones: el sandbox. Sin embargo, también proporciona capacidades adicionales de JavaScript conocidas generalmente como la **Web API** (no del tipo del lado del servidor, sino a nivel de navegador). La Web API amplía el motor base de JavaScript, proporcionando elementos como interfaces del Document Object Model (DOM) para que el código JavaScript pueda acceder a documentos HTML y manipularlos. Proporciona llamadas como `fetch` que permiten llamadas de red asíncronas a otras máquinas, así como WebGL y WebGPU para gráficos, y muchas características más. Puede ver una lista completa aquí: [https://developer.mozilla.org/en-US/docs/Web/API](https://developer.mozilla.org/en-US/docs/Web/API).

Estas características se proporcionan como extras, más allá de lo que JavaScript incluye "listo para usar", lo cual, si lo piensa, tiene sentido, ya que en su núcleo JavaScript es solo un lenguaje y, por lo tanto, no es específico de ninguna plataforma en particular, ni siquiera de la web.

Node sigue un modelo similar al del navegador, ya que también utiliza un motor central de JavaScript (el motor V8 de Google Chrome) y proporciona un contenedor de tiempo de ejecución para que se ejecute nuestro código. Sin embargo, dado que no es un navegador, proporciona diferentes capacidades adicionales que no están enfocadas principalmente en la visualización gráfica.

Entonces, ¿qué es Node? Node tiene tres componentes principales: el **motor V8**, los **módulos nativos** (*Native Modules*) y **libuv**. Aquí puede ver un diagrama simplificado que muestra estas piezas centrales y sus relaciones:

> **Figura 8.1** – Arquitectura de Node

Expliquemos cada una de estas piezas a continuación.

#### Motor V8 (V8 Engine)

Node es un entorno de ejecución de JavaScript y, por lo tanto, necesita un intérprete de lenguaje que pueda comprender y ejecutar JavaScript. En lugar de inventar su propio intérprete, el equipo de Node tomó el intérprete de JavaScript dentro del navegador Chrome y lo integró para su uso en su entorno de ejecución.

Ahora bien, el motor Chrome V8 es más que un simple intérprete. Ha evolucionado hasta convertirse en un compilador Just-In-Time (JIT) que analiza el código JavaScript en ejecución y optimiza progresivamente las rutas ejecutadas con más frecuencia en código máquina eficiente. Pero independientemente de lo sofisticado que se haya vuelto V8, la razón por la que es importante para Node es que este motor proporciona las primitivas del lenguaje base utilizadas al programar en JavaScript. Esto incluye cosas como el sistema de tipos (`object`, `number`, `array`, etc.), funciones, clases y el sistema ES Modules.

Más allá de las capacidades centrales de JavaScript, Node también proporciona acceso a recursos a nivel de sistema que los navegadores bloquean deliberadamente por razones de seguridad. Con Node, puede acceder al sistema de archivos, crear procesos e hilos e interactuar con el sistema operativo subyacente. Node proporciona muchas de estas capacidades a través de su API integrada. Más allá de eso, Node ofrece un sistema de módulos que permite a los desarrolladores crear sus propios módulos nativos para un acceso adicional de bajo nivel al sistema operativo según sea necesario. Este sistema de módulos se llama Módulos Nativos (*Native Modules*), y veámoslo ahora.

#### Módulos Nativos (Native Modules)

Node tiene un sistema de módulos que se puede utilizar para ampliar el entorno de ejecución de Node. Tenga en cuenta que esto es diferente de los módulos ES (ES Modules), que son solo archivos JavaScript. Los módulos nativos de Node se crean utilizando código nativo, como C/C++ o Rust, pero se ejecutan dentro del entorno de JavaScript. Esto significa que los desarrolladores pueden obtener los beneficios de rendimiento de los lenguajes nativos como Rust, pero pueden interactuar con los módulos utilizando JavaScript.

La mayor parte de la API integrada de Node está escrita utilizando este sistema. Sin embargo, el sistema de módulos nativos está disponible para cualquiera que programe en Node, no solo para el equipo central. Los módulos integrados que vienen con Node (como `fs`, `http` y `path`) a menudo se denominan módulos centrales (*core modules*).

Ahora, para aclarar, existen varios términos relacionados que se utilizan en torno a este sistema de módulos: **Node API** (el ABI estable para crear complementos nativos), **Native Modules**, **Addons** y **C++ Bindings**. La terminología puede ser confusa, pero a un alto nivel todos se relacionan con la misma idea subyacente: la capacidad de escribir código nativo y usarlo desde JavaScript.

Entonces, ¿por qué son necesarios estos módulos? Hay dos razones principales:

1. La primera razón es que la implementación de JavaScript del motor V8 no tiene la capacidad de interactuar con el sistema operativo subyacente. Por ejemplo, no podemos usar el motor V8 por sí solo para acceder mediante programación al sistema de archivos o realizar llamadas de red. Por lo tanto, Node proporciona la capacidad de hacer estas cosas y más. Algunos ejemplos de módulos centrales son `fs`, `timers`, `crypto`, `dns`, `net` y `http`. Puede pensar en ellos como la biblioteca estándar de Node.
2. La segunda razón para el sistema de módulos nativos es la interacción con un subsistema llamado **libuv**. `libuv` es una biblioteca multiplataforma escrita en C que le da a Node la capacidad de realizar operaciones de E/S (*I/O*) asíncronas, principalmente a través de su bucle de eventos (*event loop*) y su grupo interno de hilos (*thread pool*). Veamos `libuv` a continuación.

Como se muestra en el diagrama de la Figura 8.1, no todas las llamadas a la API de Node se envían a `libuv`. Algunas llamadas pueden ser síncronas, como `readFileSync`, y esas llamadas van directamente al sistema operativo subyacente.

#### Libuv y el bucle de eventos (Event Loop)

En el corazón de la escalabilidad de Node está **libuv**. El trabajo principal de `libuv` es proporcionar acceso a las capacidades de entrada/salida (E/S o I/O) asíncronas del sistema operativo subyacente (Node es compatible con Linux, macOS y Windows). Sin embargo, algunas tareas son inherentemente síncronas, por lo que `libuv` también proporciona un grupo de hilos (*thread pool*) que se puede utilizar para hacer que las tareas síncronas parezcan asíncronas ejecutándolas dentro de un hilo. No obstante, el motor central de la escalabilidad de Node es la E/S asíncrona, no los hilos. La capacidad de ejecutar temporizadores, permitir conexiones de red, utilizar sockets del sistema operativo y acceder al sistema de archivos proviene de `libuv`.

Entonces, ¿qué es el bucle de eventos (*event loop*)? El event loop es un ejecutor de tareas en `libuv`, similar al event loop de Chrome, que ejecuta tareas asíncronas de forma iterativa. A un alto nivel, así es como funciona:

El bucle de eventos está estructurado como un bucle continuo que sigue esperando que entren nuevas tareas y luego las procesa. Una tarea es la combinación de una solicitud asíncrona y su callback. Un callback es una función de JavaScript que realiza trabajo solo al completarse la tarea asíncrona.

Cada revolución o iteración del bucle se conoce como un **tick**. Durante cada tick, el procesamiento se divide en secciones llamadas **fases** (*phases*). Cada fase puede tener una cola que contiene callbacks que esperan que se completen sus tareas asíncronas para que puedan ejecutarse.

Aquí hay un diagrama de la documentación de Node que muestra las fases del bucle de eventos:

> **Figura 8.2** – Fases del bucle de eventos de Node de la documentación de Node ([https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick))

También puede considerar las fases como categorías de tareas asíncronas y sus callbacks.

Las fases se ejecutan en el siguiente orden, pero tenga en cuenta que hay un elemento de programación (*scheduling*) en el bucle de eventos. Por lo tanto, no todas las colas de callbacks se ejecutan de inmediato y pueden terminar ejecutándose en la siguiente iteración:

- **timers**: Los temporizadores son un mecanismo de retardo asíncrono que permite que una función de callback se ejecute después de cierto retraso. Las funciones `setTimeout` y `setInterval` son temporizadores. Los temporizadores no proporcionan una ejecución programada garantizada. Una vez que expira el retraso de un temporizador, los callbacks se ponen en cola para ejecutarse en el siguiente tick. Si ya hay callbacks de temporizador en cola, los ejecuta en secuencia. Si no, regresa en el siguiente tick y, si los temporizadores se han completado, pone en cola sus callbacks para que se ejecuten en el siguiente tick.
- **pending callbacks**: Estos son callbacks de E/S que no se pudieron completar en ticks anteriores.
- **polling**: Maneja llamadas de E/S tanto síncronas como asíncronas, con la excepción de las llamadas de cierre de conexión, que se manejan en la fase de `close callbacks`. Las llamadas síncronas como el acceso a archivos y las consultas DNS van al grupo de hilos (*thread pool*), pero las llamadas como `fetch` se envían a los servicios asíncronos del sistema operativo para su finalización.
- **check**: Maneja el temporizador `setImmediate`. Este es un tipo especial de temporizador que no tiene período de retraso. Se utiliza para ejecutar callbacks de forma asíncrona. Sin embargo, irónicamente no ejecuta el callback de inmediato, sino que lo pone en cola para el siguiente tick.
- **close callbacks**: Como se mencionó, maneja el cierre de conexiones de red asíncronas y cualquier trabajo de limpieza que pueda ser necesario. Internamente responde al evento `close` de una conexión.

> [!NOTE]
> Tenga en cuenta que las fases `idle` y `prepare` no están disponibles para los desarrolladores y el sistema las utiliza para la administración del bucle de eventos.

Una cosa confusa en todo esto puede ser que Node permite tareas tanto síncronas como asíncronas. Las funciones verdaderamente síncronas como `readFileSync` evitan por completo a `libuv` y bloquean el hilo principal hasta que se completa la operación. Las funciones asíncronas, por otro lado, siempre pasan por `libuv`. Sin embargo, no todas utilizan el mismo mecanismo. Algunas, como las operaciones de sockets de red, aprovechan la E/S asíncrona nativa del sistema operativo. Otras, como `readFile`, las operaciones `crypto` y `dns.lookup`, se delegan al grupo de hilos interno de `libuv` porque el sistema operativo subyacente no proporciona soporte asíncrono nativo para ellas.

Tenga en cuenta que, aunque las tareas son de naturaleza asíncrona, es posible que los callbacks en sí no lo sean. Por lo tanto, es posible que un callback de larga duración bloquee el bucle de eventos, porque `libuv` no activará el siguiente callback en la cola hasta que el actual se complete y regrese.

Todos los frameworks tienen sus fortalezas y debilidades. La principal fortaleza de Node reside en la escalabilidad vinculada a E/S (*I/O-bound*) asíncrona. Por lo tanto, Node se utiliza mejor para cargas de trabajo altamente concurrentes que requieren muchas conexiones simultáneas. A partir de la versión 10.5 (estabilizada en la versión 12 LTS), el equipo de Node introdujo subprocesos de trabajo (*worker threads*) para agregar capacidad de subprocesos múltiples (*multithreading*) para tareas vinculadas a la CPU (*CPU-bound*). Sin embargo, este no es el objetivo de diseño principal de Node. Para cargas de trabajo pesadas de computación, entornos de ejecución como Go o lenguajes como Rust pueden ser más adecuados. Pero dado que nuestra prioridad con Node es crear una API altamente escalable para nuestro frontend de React, Node funciona muy bien para nuestras necesidades.

En la siguiente sección, comenzaremos a profundizar escribiendo código en Node sin usar bibliotecas contenedoras, como Express o Fastify. Esto no solo nos dará una comprensión más clara de cómo funciona el núcleo de Node, sino que también nos ayudará a comprender mejor las diferencias entre Node y Express.

---

### Sección 2: Aprendizaje de las capacidades de Node

En la sección anterior, dimos una descripción general de alto nivel de qué es Node y por qué escala tan bien. En esta sección, comenzaremos a hacer uso de esta escalabilidad escribiendo código con Node. Instalaremos Node, configuraremos un proyecto y comenzaremos a explorar la API de Node.

#### Instalación de Node

Antes de que podamos escribir código con Node, necesitamos instalarlo. En los capítulos anteriores, es posible que ya lo haya hecho, pero refresquemos nuestra memoria sobre cómo instalarlo nuevamente, ya que Node se actualiza con bastante frecuencia:

1. Vaya a [https://nodejs.org](https://nodejs.org). La siguiente captura de pantalla muestra esta página en el momento de escribir este artículo:

> **Figura 8.3** – Sitio web de Node

Para uso en producción, es posible que desee seguir la ruta más conservadora y utilizar la versión con soporte a largo plazo (**LTS**), como se muestra, pero como queremos aprender sobre la versión más reciente para este libro, seleccionemos la versión más actual, que actualmente es **26.2.0**:

En general, las versiones posteriores de Node serán un poco más rápidas y tendrán más correcciones de errores y seguridad. Sin embargo, es posible que se hayan introducido nuevos problemas, por lo que debe tener cuidado al actualizar un servidor de producción. Muchos desarrolladores utilizan un administrador de versiones como `nvm` o `Volta` para instalar y cambiar entre múltiples versiones de Node en la misma máquina, lo que facilita mantener la producción en una versión LTS estable mientras experimentan con versiones más nuevas localmente.

Al instalar Node, obtenemos el entorno de ejecución así como el administrador de paquetes npm más reciente.

2. Una vez que haga clic en la versión seleccionada, se le pedirá que guarde un paquete de instalación que coincida con su sistema operativo. Guarde el paquete y luego inícielo. Debería ver una pantalla como la siguiente:

> **Figura 8.4** – Configuración de Node

3. Complete la instalación según las instrucciones de la ventana de configuración.

Genial, ahora hemos instalado o actualizado nuestro entorno de ejecución de Node y el administrador de paquetes npm. Como comentamos anteriormente, Node es un entorno de ejecución completo, no solo un framework de servidor, y viene con muchas características integradas. Por ejemplo, Node tiene una interfaz de línea de comandos llamada **REPL**. Si abre su línea de comandos o terminal y escribe `node`, verá que se convierte para aceptar comandos de JavaScript, de esta manera:

> **Figura 8.5** – Node REPL

Puede salir del REPL escribiendo `.exit`. No utilizaremos REPL en este libro, pero lo incluyo aquí para que sepa que existe y pueda ser de utilidad para sus proyectos futuros. Puede obtener más información sobre REPL en la documentación oficial: [https://nodejs.org/api/repl.html#repl_design_and_features](https://nodejs.org/api/repl.html#repl_design_and_features). Además, si tiene curiosidad, se muestra `undefined` porque el comando no ha devuelto nada y, en JavaScript, eso siempre es `undefined`.

Muy bien, ahora creemos nuestra primera aplicación Node y exploremos algunas de las otras características de Node:

1. Abra VSCode y luego abra la terminal en la carpeta `Chap8`.
2. Luego, cree una nueva carpeta llamada `try-node` en la carpeta `Chap8`.
3. Ahora, cree un archivo llamado `app.js`. Evitemos TypeScript por ahora para mantener las cosas simples.
4. Agregue un mensaje de consola simple a `app.js` como este:

```javascript
console.log("hello world");
```

5. Luego, ejecútelo de esta manera: `node app`. Debería ver el siguiente resultado:

> **Figura 8.6** – Ejecución de app.js

No es una aplicación particularmente útil, pero no obstante Node es capaz de ejecutar nuestro código JavaScript. Ahora hagamos algo más útil. Accedamos al sistema de archivos mediante los siguientes pasos:

1. En el mismo archivo `app.js`, elimine el mensaje de la consola e ingrese el siguiente código:

```javascript
const fs = require("fs");
```

Es posible que este código le confunda, ya que no es el estilo de importación de ES Modules. Pero quería incluirlo aquí ya que una gran cantidad de código Node actual y antiguo todavía usa esta sintaxis de estilo CommonJS para importar dependencias.

2. A continuación, escriba el siguiente código para crear un archivo y luego leer su contenido:

```javascript
fs.writeFile("test.txt", "Hello World from file", () => { fs.readFile("test.txt", "utf8", (err, msg) => { console.log(msg); }); });
```

Aquí primero creamos un archivo `test.txt` y luego leemos de él para registrar su contenido en la consola.

Si ejecuta este código, verá el siguiente resultado y un archivo llamado `test.txt` creado en su carpeta `try-node`:

> **Figura 8.7** – Salida de acceso a archivos de app.js

La sintaxis de `fs` es un poco engorrosa porque utiliza el estilo de callback más antiguo. Node se creó antes de que JavaScript recibiera Promises y `async`/`await` y, por lo tanto, algunas llamadas todavía usan el estilo de callback de asincronía. Sin embargo, hay una versión más nueva de `fs` habilitada para Promesas, que es compatible con `async`/`await`. Su sintaxis se ve así:

```javascript
const fs = require("fs/promises"); (async function () { await fs.writeFile("test-promise.txt", "Hello Promises"); const readTxt = await fs.readFile("test-promise.txt", "utf-8"); console.log(readTxt); })();
```

Técnicamente, las versiones más nuevas de Node admiten *top-level await* y, por lo tanto, no necesitamos una función contenedora IIFE (Expresión de función invocada inmediatamente). Sin embargo, debido a que estamos usando la sintaxis `require` de CommonJS anterior, Node asume implícitamente que el archivo es CommonJS, que no puede realizar top-level await. Si eliminamos el contenedor de funciones IIFE, Node no podrá ejecutar nuestro código.

Cambiemos de `require` a la sintaxis `import` más nueva. Actualice el código de esta manera:

```javascript
import fs from "fs/promises"; await fs.writeFile("test-promise.txt", "Hello Promises"); const readTxt = await fs.readFile("test-promise.txt", "utf-8"); console.log(readTxt);
```

Observe que no solo cambiamos al uso de `import` desde `fs/promises`, sino que también eliminamos el contenedor IIFE. Si ejecuta `app.js` nuevamente, verá que funciona.

> [!NOTE]
> Hay una bandera de línea de comandos más antigua llamada `--experimental-modules` que permite el uso de `import`, pero ahora está en desuso y debe evitarse en las versiones más nuevas de Node.

#### Creación de un servidor Node simple

Ahora, trabajemos en un ejemplo de servidor Node más realista. Crearemos un nuevo proyecto usando npm:

1. En la raíz de `Chap8`, cree una nueva carpeta llamada `node-server`.
2. Haga `cd` en la carpeta `node-server` e inicialice npm con el siguiente comando:

```bash
npm init
```

Llamemos a nuestro paquete `node-server` y aceptemos los valores predeterminados para los demás atributos de `package.json`. Una vez completada la configuración, abra el archivo `package.json` y agregue esta línea debajo de la propiedad `main`:

```json
"type": "module",
```

Esto establece nuestro estilo de módulo en **ES Modules**.

3. Cree un nuevo archivo en la raíz llamado `server.js` y agregue el siguiente código:

```javascript
import http from "http";
```

Pronto comenzaremos a usar TypeScript. En este momento, mantengamos las cosas simples para que podamos concentrarnos en aprender Node.

Hemos importado la biblioteca `http` del núcleo de Node. Como su nombre indica, este módulo nos da acceso a los servicios relacionados con el protocolo HTTP que proporciona Node. Creemos un servidor HTTP usando este módulo. Agregue esto debajo de la declaración de importación:

```javascript
const server = http.createServer((req, res) => { console.log(req); res.end("hello world"); });
```

Como puede ver, usamos `createServer` para crear un objeto de servidor. Observe que nuestra función `createServer` toma una función como argumento con dos parámetros. Los parámetros, `req` y `res`, son de tipo `Request` y `Response`. Un objeto `Request` tendrá toda la información relevante para la solicitud. Esto incluye cualquier parámetro de querystring o envíos de post JSON. El objeto `Response` representa la respuesta que enviamos de vuelta a quienes nos llaman, que puede incluir cargas útiles JSON y códigos de estado HTTP.

Observe que al final de nuestra función controladora `createServer`, terminamos explícitamente nuestras llamadas usando `res.end` y devolviendo algún texto. Esto le indica al cliente que la respuesta se ha completado. Si no finalizáramos, nuestra respuesta nunca se completaría y no aparecería nada en el navegador.

Finalmente, usamos nuestro nuevo objeto de servidor para esperar y escuchar nuevas solicitudes usando la función `listen` con un número de puerto y una función de callback que imprime que el servidor se ha iniciado:

```javascript
const port = 8000; server.listen(port, () => { console.log(`Server started on port ${port}`); });
```

Ejecute este código ejecutando nuestro script `server.js`:

```bash
node server
```

Recuerde, mientras trabajamos, que actualmente no hay funcionalidad de recarga automática. Por lo tanto, al realizar cambios en el código, tendremos que detener y reiniciar manualmente. Las versiones modernas de Node incluyen una bandera `--watch` incorporada (estable desde Node 18.11) que reinicia automáticamente el proceso cuando cambian los archivos. Puede probarlo con `node --watch server.js`. Configuraremos un flujo de trabajo de desarrollo más completo más adelante a medida que sigamos agregando funciones a nuestros proyectos.

Si abre su navegador en [http://localhost:8000](http://localhost:8000/), debería ver impreso `hello world` en la pantalla (aunque puede estar cortado debido a la longitud) y algo similar a lo siguiente en su terminal:

> **Figura 8.8** – Primera ejecución del servidor Node

La terminal muestra el objeto `req` y sus miembros, ya que lo registramos en la consola al llamar a la función `createServer`. Repasaremos tanto `Request` como `Response` con más detalle pronto.

Otra cosa interesante es que no importa qué URL le demos, siempre devuelve el mismo texto `hello world`. Esto se debe a que no hemos implementado ninguna ruta distintiva; por lo tanto, todas las URL son manejadas por el mismo código.

A continuación, sigamos ampliando nuestro conocimiento aprendiendo sobre Request y Response.

---

### Sección 3: Request y Response

Cuando una solicitud de un navegador llega al servidor, los frameworks de servidor generalmente tendrán dos objetos: **Request** y **Response**. Estos dos objetos representan los datos relevantes para la solicitud que provino del cliente y la respuesta que se le devolverá. Profundicemos en los detalles de estos objetos y cómo funcionan las solicitudes en HTTP.

#### URL de Request

Una URL puede contener mucha más información que solo un dominio o una dirección IP. Por ejemplo, mire esta URL: `http://localhost:8000/home?userid=1`. Primero, le decimos a nuestro servidor que estamos buscando una página web o datos de API dentro del subdirectorio `home`. Esto le permite al servidor adaptar su respuesta con una página HTML o datos específicos de esa sub-URL. Además, hemos pasado un parámetro llamado `userid` (los parámetros de querystring comienzan después del signo de interrogación y se pueden separar múltiples parámetros mediante el símbolo `&`), que el remitente puede utilizar para proporcionar datos únicos en la solicitud.

#### Objeto Request

Un objeto de solicitud contiene toda la información específica de una solicitud en particular. Esto incluye elementos como encabezados (los encabezados se analizarán más adelante, pero un encabezado son metadatos sobre una solicitud) y lo que se denomina un **verbo HTTP** (*HTTP verb*). Un verbo es simplemente una descripción que le dice al servidor qué acción pretende realizar el cliente:

- El verbo predeterminado es **GET**, lo que significa que quien llama desea recibir algunos datos.
- Los otros verbos son **POST**, que indica creación o inserción.
- **PUT**, que indica reemplazar un recurso por completo.
- **PATCH** para actualizaciones parciales.
- **DELETE**, que indica eliminación.

Una cosa adicional a tener en cuenta es que, en general, al utilizar GET, los parámetros necesarios se proporcionarán en la URL como cadenas de consulta (*querystrings*) o parámetros de ruta (*params*, donde los valores se insertan en la URL misma; por ejemplo, `/home/{id}`). Sin embargo, para POST y PUT, los parámetros generalmente se proporcionan en el cuerpo (*body*) de la solicitud, más comúnmente como JSON. Repasaremos más estas diferencias en el Capítulo 9, *Aprendizaje de Express*.

Un concepto importante cuando se trabaja con verbos HTTP es la **idempotencia** (*idempotency*). Una operación es idempotente si realizarla varias veces produce el mismo resultado que realizarla una sola vez. **GET**, **PUT** y **DELETE** son idempotentes, lo que significa que las llamadas repetidas dejan al servidor en el mismo estado. **POST**, sin embargo, no es idempotente porque enviar la misma solicitud dos veces normalmente creará dos registros separados. Esta distinción se vuelve importante al diseñar API que necesitan manejar reintentos con elegancia.

#### Objeto Response

Si un objeto de solicitud contiene la información relacionada con la solicitud que realiza el cliente, entonces el objeto de respuesta representa la respuesta o el resultado de esa solicitud. Al igual que un objeto de solicitud, un objeto de respuesta también contiene encabezados (nuevamente metadatos relevantes para la respuesta) y, adicionalmente, contiene la carga útil del resultado que fue solicitada por la solicitud original. Y al igual que una solicitud, el objeto de respuesta adapta su respuesta según el verbo HTTP de la solicitud. Una respuesta puede ser texto, archivos, JSON e incluso flujos de datos (*streams*).

#### Códigos de estado (Status Code)

Todas las respuestas web devolverán estos códigos para indicar el estado del resultado de una solicitud. Por ejemplo, un estado de 200 indica éxito. No los enumeraré todos aquí, pero deberíamos conocer algunos de los más comunes, ya que a veces pueden ayudar en la depuración:

- **301 Moved Permanently**: A veces, un recurso URL se puede mover a otra URL. El servidor debe enviar este código de estado para indicarlo.
- **400 Bad Request**: El servidor no comprende la solicitud tal como se envió. Generalmente, esto sucede cuando los parámetros no son correctos o faltan.
- **401 Unauthorized**: Quien llama no tiene permiso para acceder al recurso solicitado.
- **403 Forbidden**: Quien llama está autenticado pero carece de autorización para acceder al recurso solicitado.
- **404 Not Found**: No se encuentra la URL solicitada.
- **500 Internal Server Error**: Durante el procesamiento de la solicitud, se produjo un error en el servidor. Por razones de seguridad, estos errores tienden a proporcionar detalles limitados.
- **502 Bad Gateway**: Muchos entornos de servidor utilizan múltiples servidores para proporcionar resultados. Este error significa que un servidor involucrado en la generación de la respuesta falló o proporcionó una respuesta no válida.
- **503 Service Unavailable**: El servidor está fuera de línea o no puede procesar más solicitudes.

#### Encabezados (Headers)

Los encabezados proporcionan información que actúa como descripción o metadato. Como se muestra, existen varios tipos de encabezados: generales, de solicitud, de respuesta y de entidad. No los repasaremos todos, pero hay algunos con los que deberíamos estar familiarizados.

Aquí están los **Request Headers** (encabezados de solicitud):

- **Host**: El dominio de destino de la solicitud.
- **Authorization**: Este encabezado contiene información de tokens para permisos. Revisaremos este encabezado al crear nuestro sistema de autenticación JWT.
- **Cookie**: Las cookies contienen información sobre el cliente, incluida información relacionada con la sesión y los permisos. Este encabezado envía las cookies relevantes al servidor para algunas solicitudes.
- **Origin**: Dado que un sitio web puede realizar solicitudes a recursos en otros dominios, este encabezado de origen indica desde qué dominio se realiza una solicitud. Esto es importante para el Intercambio de Recursos de Origen Cruzado (*Cross-Origin Resource Sharing* o CORS), que explicaremos más adelante.
- **Content-Type**: Cualquier solicitud o respuesta puede tener un cuerpo (*body*). Un cuerpo puede contener cualquier tipo de datos: archivos, imágenes, JSON, datos de formulario, etc. Al configurar `Content-Type` indicamos qué tipo de datos se están enviando.

Y aquí están los **Response Headers** (encabezados de respuesta):

- **Set-Cookie**: Cookie enviada de vuelta a quien llama para la sesión o los permisos.
- **Access-Control-Allow-Origin**: Orígenes de solicitud permitidos por el servidor.
- **Access-Control-Allow-Methods**: Verbos HTTP permitidos por el servidor.
- **Content-Type**: Igual que los encabezados de solicitud pero se aplica al cuerpo de la respuesta.

Usaremos muchos de estos encabezados una vez que comencemos a construir la API de nuestro servidor. Veamos el enrutamiento a continuación.

#### Enrutamiento (Routing)

El enrutamiento es, en cierto sentido, muy parecido a pasar parámetros a un servidor. Cuando el servidor ve una ruta específica, sabrá que debe proporcionar una respuesta específica para esa ruta. La respuesta podría ser devolver algunos datos específicos o escribir datos en una base de datos, pero tener rutas nos ayuda a administrar cómo debe comportarse nuestro servidor para cada solicitud.

Hagamos un manejo de rutas en Node:

1. En el proyecto `node-server`, abra el archivo `server.js` y actualice la llamada a `http.createServer` de esta manera:

```javascript
const server = http.createServer((req, res) => { if (req.url === "/") { res.end("hello world"); } else if (req.url === "/a") { res.end("welcome to route a"); } else if (req.url === "/b") { res.end("welcome to route b"); } else { res.end("good bye"); } });
```

Como puede ver, tomamos el campo `url` del objeto de solicitud, `req.url`, y lo comparamos con varias URL. Para cada una que coincide, finalizamos nuestra respuesta, `res.end`, con un texto único.

2. Apague y ejecute el servidor nuevamente, y pruebe cada ruta. Por ejemplo, si su ruta es `http://localhost:8000/a`, debería ver esto:

> **Figura 8.9** – Ruta /a

Muy bien, ahora veamos qué sucede si recibimos una solicitud POST. Actualice su función `createServer` de esta manera:

```javascript
const server = http.createServer((req, res) => { if (req.url === "/") { res.end("hello world"); } else if (req.url === "/a") { res.end("welcome to route a"); } else if (req.url === "/b") { res.end("welcome to route b"); } else if (req.url === "/c" && req.method === "POST") { let body = []; req.on("data", (chunk) => { body.push(chunk); }); req.on("end", () => { const params = Buffer.concat(body); console.log("body", params.toString()); res.end(`You submitted these parameters: ${params.toString()}`); }); } else { res.end("good bye"); } });
```

Concéntrese en la ruta `/c` de esta actualización. Como puede ver, agregamos otra declaración `if else` en la ruta `/c`. Además, también verificamos el verbo HTTP que se utiliza comprobando `req.method === "POST"`. Ahora puede que le sorprenda ver que, para obtener los datos enviados (*posted data*) de nuestra llamada de solicitud, necesitamos manejar el evento `data` y luego el evento `end` para que podamos devolver la llamada.

Permítame explicar de qué se trata esto. Node es de muy bajo nivel; no oculta sus intrincados detalles para facilitar las cosas a los desarrolladores. Esto significa que cuando se realiza una solicitud y se envían algunos datos al servidor, estos datos se enviarán como un flujo (*stream*). Un stream es una forma de enviar datos en fragmentos (*chunks*) o piezas en lugar de una carga útil grande.

Ahora, cuando transmitimos datos, debido a las latencias normales de Internet, no es seguro exactamente cuándo llegará cada pieza. Y por tanto, Node utiliza un sistema de eventos para recibir los datos en fragmentos. Esto está representado por la línea:

```javascript
req.on("data", (chunk) => { body.push(chunk); });
```

En este código, creamos un controlador de eventos donde cada vez que llega un nuevo fragmento de datos, tomamos esos datos y los agregamos a la matriz `body`.

Luego, una vez que se terminan de recibir los datos del cliente, se activa el evento `end`. El controlador de eventos `end` toma nuestro `body` ahora terminado y lo coloca en un `Buffer`. Un **Buffer** es un contenedor en la memoria para cualquier dato arbitrario. Se pueden agregar cadenas, objetos, matrices y cualquier tipo de datos a un Buffer para almacenarlos en formato binario. Una vez que todos los datos se colocan en el Buffer, podemos convertirlos nuevamente a su forma original; en este caso, una cadena. Luego registramos en la consola los datos proporcionados, a los que llamamos `params`. Y finalmente llamamos a `res.end` y enviamos de vuelta un mensaje con los datos recibidos.

Para probar esta nueva ruta, enviemos una solicitud POST utilizando `curl`. `curl` es solo una herramienta de línea de comandos que nos permite realizar solicitudes de red sin usar un navegador. Es genial para pruebas. Ejecute el siguiente código en su terminal (`curl` viene preinstalado en macOS, Linux y Windows 10 o posterior):

```bash
curl --header "Content-Type: application/json" \ --request POST \ --data '{"userid": 1,"message": "hello"}' \ "http://localhost:8000/c"
```

En macOS y Linux, las barras invertidas representan que el comando continúa en la siguiente línea. Debería recibir lo siguiente:

> **Figura 8.10** – Resultado de curl POST

Claramente, este código funciona, pero no es ideal desde la perspectiva de la experiencia del desarrollador. No querríamos docenas de estas declaraciones `if else` en una sola función `createServer`. Es difícil de leer y mantener. En el Capítulo 9, *Aprendizaje de Express*, veremos cómo Express proporciona un sistema de enrutamiento estructurado y una canalización de middleware sobre Node que elimina este tipo de conexión manual.

Vale la pena señalar que los métodos HTTP, los códigos de estado y los encabezados que cubrimos en esta sección representan las convenciones que recomienda la especificación HTTP. Como desarrolladores, debemos seguir estas convenciones porque hacen que las API sean predecibles y consistentes para cualquiera que las consuma. Sin embargo, en el mundo real, inevitablemente se encontrará con API que se desvían de estos estándares. Algunas devuelven un código de estado 200 incluso cuando se ha producido un error, enterrando el error real dentro del cuerpo de la respuesta. Otras usan POST para recuperar datos en lugar de GET, o ignoran los encabezados estándar por completo. Estas desviaciones generalmente surgen de la falta de familiaridad con las convenciones HTTP o como soluciones alternativas para restricciones técnicas específicas. Al integrarse con servicios de terceros, es importante leer su documentación detenidamente y nunca asumir que una API externa sigue los estándares exactamente como se describen aquí. Con esto en mente, veamos algunas herramientas que nos ayudarán a escribir y depurar nuestro código Node de manera más efectiva.

---

### Sección 4: Aprendizaje de la depuración

Como vimos con React, un depurador es una herramienta muy importante para ayudar a solucionar problemas en el código. En el caso de Node, no podemos usar una herramienta de navegador, por supuesto, pero VSCode tiene un depurador integrado que nos permitirá detenernos en el código y ver los valores. Echemos un vistazo a eso, ya que también lo usaremos con Express:

1. Usemos el depurador de VSCode para depurar nuestro código de manejo de rutas de Node. Haga clic en el icono del depurador en VSCode y verá la siguiente pantalla:

> **Figura 8.11** – Menú del depurador de VSCode

El primer botón, **Run and Debug**, ejecuta el depurador, y el segundo, **JavaScript Debug Terminal**, muestra la versión del depurador de la terminal.

2. Al ejecutar el depurador de VSCode, debe hacer clic en el botón **Run and Debug**. Luego, verá el menú desplegable que se muestra en la siguiente captura de pantalla. Seleccione **Node.js**, y eso iniciará su sesión de depuración de Node:

> **Figura 8.12** – Selección del depurador Node.js

3. Una vez que inicie su depurador, si establece un punto de interrupción (*breakpoint*) haciendo clic a la izquierda de cualquier número de línea, podrá hacer que el código se pause allí. Al hacer clic junto al número de línea, se creará un icono circular para marcar la ubicación del punto de interrupción. Luego, cuando el código se detenga en esa línea, podrá ver los valores relevantes para ese ámbito pasando el mouse sobre las variables. Deje que el depurador se ejecute y establezca un punto de interrupción en la llamada a la función `res.end` dentro de la declaración `else if` de `/c`, la que recibió los datos como método POST. Luego vuelva a ejecutar nuestro comando `curl` anterior y debería ver esto:

> **Figura 8.13** – Vista de detención en línea

Expliquemos algunas de estas características visibles:

Pasar el cursor sobre los valores mientras se encuentra en un punto de interrupción es útil, pero no es la única forma de ayudar a depurar nuestra aplicación. También podemos usar las pantallas del depurador para ayudarnos a comprender cuáles son nuestros valores en el momento en que nos detuvimos en un punto de interrupción:

- Comenzando con el menú superior izquierdo, llamado **VARIABLES**, podemos ver la sección **Local** y dos variables que existen en nuestro ámbito de código detenido actualmente: `params` y `this`. Nuevamente, estamos viendo el ámbito local, que ahora mismo es el controlador de eventos para el evento `end`, y es por eso que solo tenemos esas dos variables.
- Cerca de la parte media izquierda, en el menú **WATCH**, vemos una sola variable llamada `params`, que agregué. En la esquina superior derecha de esta sección, hay un signo más que nos permite agregar variables que nos interesan y, cuando entran en el ámbito, el valor actual de la variable se mostrará allí. Tenga en cuenta que este es un valor de Buffer, que son datos binarios y, por lo tanto, se representa como una matriz de números enteros. Si fuera un valor de cadena, se mostraría una cadena, un valor numérico mostraría un número, y así sucesivamente.
- Luego, hacia la parte inferior izquierda, vemos **CALL STACK** (pila de llamadas). La pila de llamadas es la lista de llamadas a funciones que nuestro programa está ejecutando. La lista se mostrará en orden inverso, con el último comando en la parte superior. A menudo, muchas de estas llamadas serán código de Node o de algún otro framework que no escribimos nosotros mismos.
- Luego, en la parte inferior derecha, tenemos nuestra pestaña **DEBUG CONSOLE**, que muestra cualquier registro o error mientras se ejecuta la aplicación. Observe que en la parte inferior de esta pestaña también podemos escribir código para ver los resultados. Por ejemplo, escribí la variable `params` y se mostró su búfer.
- Finalmente, en la parte superior izquierda, vemos los botones de continuación de depuración:
  - El primer botón de la izquierda es el botón **Continue** (continuar), que continúa ejecutando nuestra aplicación desde el último punto de interrupción.
  - El siguiente es el botón **Step Over** (pasar por encima), que irá a la línea inmediatamente siguiente y se detendrá allí.
  - El siguiente es el botón **Step Into** (depurar paso a paso por instrucciones), que le llevará dentro de la definición de una función o clase mientras se ejecuta.
  - Luego está el botón **Step Out** (salir de la instrucción), que le sacará y le llevará de regreso al llamador principal.
  - El último botón cuadrado detiene nuestra aplicación por completo.

Esa fue una rápida introducción al depurador de VSCode. Usaremos más de él a medida que profundicemos en Express.

Ahora, como ha visto, tener que reiniciar manualmente el proceso de Node cada vez que hacemos algún cambio ralentiza el desarrollo. Anteriormente mencionamos la bandera incorporada `--watch` de Node, que maneja el reinicio automático simple de fábrica. Para necesidades más avanzadas, como observar extensiones de archivo específicas, ignorar ciertos directorios o integrarse con el depurador de VSCode, muchos equipos usan una herramienta llamada **nodemon**. Vamos a configurarla:

1. Instale `nodemon` globalmente ejecutando el siguiente comando:

```bash
npm i -g nodemon
```

Esto instala `nodemon` en todo nuestro sistema. Instalarlo globalmente permite que todas las aplicaciones ejecuten `nodemon` sin necesidad de seguir instalándolo. Tenga en cuenta que en macOS y Linux, es posible que deba anteponer `sudo` al comando npm, lo que elevará sus privilegios para que pueda instalar `nodemon` globalmente.

2. Ahora, queremos iniciarlo al arrancar la aplicación. Actualice el archivo `package.json` buscando la sección `"scripts"` y agregando un nuevo script como este:

```json
"start": "nodemon server.js"
```

3. Ahora, ejecute el nuevo script usando el siguiente comando:

```bash
npm start
```

Tenga en cuenta que normalmente, al ejecutar el comando npm, debe ejecutar `npm run <nombre del script>`. Sin embargo, para los scripts `start`, podemos omitir el subcomando `run`. Debería ver la aplicación iniciarse como de costumbre.

Debería ver la terminal actualizarse así:

> **Figura 8.14** – Script start con nodemon

Ahora que la aplicación se está ejecutando, intentemos cambiar y luego guardar el archivo `server.js`. Cambie la cadena dentro de la función `listen` para que sea ``The server started on port ${port}``. Guarde este cambio y debería ver que Node se reinicia automáticamente y el nuevo texto se muestra en la terminal de esta manera:

> **Figura 8.15** – Reinicio automático de Nodemon

Como puede ver, no necesitamos volver a ejecutar ningún comando; el sistema sabe cuándo se cambia un archivo y reinicia nuestra aplicación automáticamente.

Ahora bien, los cambios de configuración que realizamos en `package.json` no afectan a nuestro depurador de VSCode. Si queremos reiniciar automáticamente al ejecutar el depurador de VSCode, también necesitaremos configurarlo. Vaya a su menú del depurador nuevamente y haga clic en el botón **create a launch.json file**, como se muestra aquí:

> **Figura 8.16** – Creación de un nuevo archivo launch.json

Haga clic en este botón y volverá a aparecer el menú desplegable del selector. Elija **Node**. Una vez que haga eso, verá el archivo `launch.json` dentro de una nueva carpeta llamada `.vscode` en la raíz del proyecto principal (la raíz de la carpeta `node-server`). Actualice el archivo `launch.json` de esta manera:

```json
{ // Use IntelliSense to learn about possible attributes. // Hover to view descriptions of existing attributes. // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387 "version": "0.2.0", "configurations": [ { "type": "node", "request": "launch", "name": "Launch node-server Program", "skipFiles": ["<node_internals>/**"], "program": "${workspaceFolder}/Chap8/node-server/server.js", "outFiles": ["${workspaceFolder}/**/*.js"], "runtimeExecutable": "nodemon", "restart": true, "console": "integratedTerminal" } ] }
```

Puede ver que la propiedad `configurations` es una matriz, lo que significa que puede seguir agregando configuraciones a este archivo. Para nuestra configuración actual, el tipo es `node`. También actualizamos el nombre a `"Launch node-server Program"`. Y además, observe que cambiamos `runtimeExecutable` para que sea `nodemon` en lugar de `node`, y `console` ahora es `integratedTerminal`, que es la terminal disponible desde el interior de VSCode. Tenga en cuenta que para usar `nodemon` con el depurador, debemos cambiar a la pestaña **TERMINAL** y no a la consola del depurador.

Ahora que tenemos al menos una configuración de `launch.json`, nuestro menú de depuración mostrará la siguiente vista:

> **Figura 8.17** – Depurador desde launch.json

Debería haber un menú desplegable en la parte superior izquierda con nuestra nueva configuración preseleccionada. Si su menú desplegable no está seleccionado como `Launch node-server Program`, selecciónelo en el menú desplegable y luego presione el botón de reproducción (*play*). Luego, debería ver que el depurador se inicia nuevamente.

Ahora, detenga cualquier instancia en ejecución del proyecto, además del depurador, y realice cualquier pequeño cambio en el archivo `server.js` que desee. Guarde el archivo y el depurador debería reiniciarse automáticamente. Como ejemplo, en el archivo `server.js`, eliminé la primera letra T del mensaje de registro de la función `listen`, y ahora mi pantalla se ve así:

> **Figura 8.18** – Depurador reiniciado automáticamente

Como puede ver en la terminal, a nuestro mensaje de registro de la consola del listener le falta la letra T. ¡Genial! Ahora podemos ingresar y depurar fácilmente nuestro código Node.

En esta sección, trabajamos con Node directamente, sin ningún framework contenedor, para construir un servidor HTTP simple con manejo de rutas. Vimos de primera mano cómo Node expone flujos de solicitud y respuesta sin procesar, cómo los datos llegan en fragmentos que deben ensamblarse manualmente y por qué existen frameworks como Express para abstraer esta complejidad. También configuramos la depuración con VSCode y el reinicio automático con nodemon, que formarán parte de nuestro flujo de trabajo de desarrollo estándar en el futuro.

---

### Sección: Resumen

En este capítulo, exploramos Node.js desde cero. Comenzamos comprendiendo su arquitectura: el **motor V8** que proporciona capacidades centrales de JavaScript, el sistema de **módulos nativos** que da acceso al sistema de archivos, redes y otros recursos a nivel de sistema operativo, y **libuv** con su bucle de eventos que impulsa el modelo de E/S asíncrono de Node. Aprendimos cómo el bucle de eventos procesa tareas a lo largo de sus fases y por qué este diseño hace que Node sea adecuado para cargas de trabajo altamente concurrentes.

Luego pusimos este conocimiento en práctica construyendo un servidor HTTP básico, manejando diferentes rutas y métodos HTTP, analizando datos de solicitudes entrantes de transmisiones (*streams*) y devolviendo respuestas. A lo largo del camino, cubrimos conceptos web fundamentales como verbos HTTP, códigos de estado, encabezados y el ciclo de solicitud/respuesta que sustenta todo el desarrollo web del lado del servidor.

Finalmente, configuramos nuestras herramientas de desarrollo con el depurador de VSCode y nodemon para el reinicio automático, lo que nos brinda un flujo de trabajo eficiente para los próximos capítulos.

En el próximo capítulo, aprenderemos **Express**, un framework que se basa en todo lo que cubrimos aquí y proporciona enrutamiento estructurado, middleware y una experiencia de desarrollo más limpia. Una vez que hayamos cubierto Express, tendremos una imagen completa de cómo las tecnologías de JavaScript de frontend y backend trabajan juntas para crear aplicaciones full-stack modernas.
