# Parte 2: Desarrollo Frontend con React

## Capítulo 5: Desarrollo de React con Hooks

### Sección: Introducción

En este capítulo, aprenderemos sobre el desarrollo con **React 19**. Comprenderemos el patrón de diseño central de React, los **componentes funcionales** (*functional components*), y luego presentaremos qué son los **Hooks** y la amplia gama de Hooks disponibles para trabajar con React.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Aprendizaje de los componentes funcionales de React
- Aprendizaje de los Hooks de React

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap5`.

Configuremos nuestro proyecto base:

1. Vaya a su carpeta `FullStackTypeScript` y cree una nueva carpeta llamada `Chap5`.
2. En su terminal o línea de comandos, vaya a la carpeta `FullStackTypeScript/Chap5` y ejecute el siguiente comando:

```bash
npm create vite@latest
```

3. Cuando se le solicite, establezca el nombre en `components`, el framework como **React** y la variante como **TypeScript + SWC**.
4. Finalmente, si existe el archivo `package-lock.json`, elimínelo. Esto permitirá una instalación limpia de todas las dependencias y luego ejecute el siguiente comando:

```bash
npm install
```

Alternativamente, si desea conservar el archivo `package-lock.json` y garantizar una instalación limpia y reproducible, puede usar `npm ci` en su lugar. Este comando elimina `node_modules` automáticamente, instala las versiones exactas registradas en `package-lock.json` (en lugar de resolver rangos de versiones de `package.json`) y es más rápido y más estricto, por lo que es la opción estándar en los pipelines de CI/CD.

Ahora continuemos con nuestro capítulo.

---

### Sección 1: Aprendizaje de los componentes funcionales de React

En esta sección, nos centraremos en los componentes funcionales y veremos qué los convierte en una parte integral del desarrollo de React.

En el Capítulo 4, recibimos una introducción a React y aprendimos sobre el DOM virtual y la fase de renderizado de React. Analicemos ahora cómo se integran los componentes funcionales en el pipeline de renderizado de React. Ya hemos creado un proyecto base, pero para comprender los componentes funcionales, creemos nuestro primer componente.

En la carpeta `src` de nuestro proyecto, cree un nuevo archivo `Home.tsx` y agregue este código:

```tsx
function Home() { return <div>Home Component</div>; }
```

Como puede ver, hemos creado un componente muy simple llamado `Home` que devuelve una etiqueta HTML `div`. Recuerde que esto no es en realidad HTML real, sino una sintaxis similar a HTML llamada **JSX**. Por lo tanto, si lo declaramos formalmente, un **Componente Funcional** es una función de JavaScript que puede tomar parámetros y devuelve JSX. A bajo nivel, eso es realmente todo lo que es un Componente Funcional.

¿Pero cómo un componente tan simple da lugar a las capacidades complejas y enriquecidas de React? Descubrámoslo ahora. Como recordará del capítulo anterior, React tiene un ciclo de renderizado. Compara su DOM virtual actual (representado internamente como un árbol *fiber*) contra el anterior y luego realiza los cambios en el DOM real del navegador según sea necesario. La mecánica de cómo hace esto React es simple. Cuando el estado de React asociado a un componente en particular cambia, React activa la ejecución de la función de ese componente nuevamente, junto con sus componentes secundarios.

Aclaremos esta afirmación utilizando una lista para mostrar los objetos y la secuencia de eventos que intervienen en un ciclo de renderizado:

1. Se crea un Componente Funcional, una función de JavaScript.
2. Cada vez que React detecta un cambio en el estado relacionado con el componente, llama nuevamente a la función de ese componente.
3. Esto activa toda la lógica dentro de la función del componente para que se ejecute nuevamente y determine cuál debería ser la interfaz de usuario actualizada para ese componente. Explicaremos qué sucede con el estado interno de un componente un poco más adelante.
4. Finalmente, React pasa por su pipeline de renderizado para comparar el nuevo DOM virtual con el anterior y, si se requieren cambios, React escribe esos cambios en el DOM real del navegador.

Este proceso a veces se denomina **ciclo de renderizado**, porque a medida que cambia el estado, React simplemente repite este proceso una y otra vez.

Ahora tomemos nuestro ejemplo de componente `Home` y actualicémoslo para que sea más complejo.

Actualice el componente de ejemplo en el archivo `Home.tsx` de esta manera:

```tsx
interface HomeProps { label: string; }
```

Dado que estamos usando TypeScript, comenzamos creando una interfaz llamada `HomeProps` que define la forma de los parámetros que acepta nuestro componente `Home`. En React, estos parámetros se llaman **props**, y son la forma en que pasa datos, callbacks o cualquier otro valor de un componente a otro.

```tsx
export default function Home({ label }: HomeProps) { return <div>{label}</div>; }
```

Las props son de solo lectura. Un componente secundario nunca debe intentar mutar una prop directamente. Si un hijo necesita desencadenar un cambio, el padre debe pasar una función de callback como prop; el hijo llama a esa función, el padre actualiza su propio estado y React vuelve a renderizar al hijo con los nuevos valores de props. Este patrón se conoce como **elevación del estado** (*lifting state up*) y es fundamental para el flujo de datos unidireccional de React.

Después de crear nuestra interfaz `HomeProps`, notará que hemos realizado algunos cambios en nuestra función de componente `Home`. Primero, la exportamos como una exportación predeterminada. A continuación, puede ver que nuestra función ahora toma un parámetro, la interfaz `HomeProps`. También notará que no estamos usando la anotación de tipo genérico `FC` que usan algunas bases de código para marcar componentes funcionales. Omitir `FC` es simplemente una elección personal y es común en el React moderno; el componente sigue siendo un Componente Funcional de todos modos. La anotación `FC` hace que el código sea más detallado, y proporcionar solo el tipo de parámetro de la función es más claro y conciso. Usaremos este estilo en el resto del libro.

A continuación, observe que estamos usando la desestructuración para tomar la única propiedad de nuestro parámetro, que es `label`. Luego tomamos esta prop y la usamos para mostrar la cadena de `label` como el contenido de nuestra etiqueta `div`. Echemos un vistazo a la interfaz de usuario resultante que crea este componente agregándolo a nuestro archivo `App.tsx`.

Actualice el archivo `App.tsx` de esta manera:

```tsx
import "./App.css"; import Home from "./Home"; function App() { return <Home label="hello world" />; } export default App;
```

Hemos eliminado el código existente y solo agregamos nuestro componente `Home` con la propiedad `label` establecida en `"hello world"`. Intentemos ejecutar la aplicación ahora.

Abra la terminal en la raíz de la carpeta del proyecto y ejecute el comando `npm run dev`. Debería ver lo siguiente:

> **Figura 5.1** – Aplicación components actualizada

Ahora hemos visto cómo los componentes son una parte integral del desarrollo de React. Los componentes funcionales no solo forman parte del pipeline de renderizado de React, sino que también son útiles para separar y encapsular nuestro código en contenedores lógicos. Aprendamos ahora sobre los Hooks y veamos cómo los componentes funcionales y los Hooks trabajan juntos para construir la interfaz de usuario de React.

---

### Sección 2: Aprendizaje de los Hooks de React

En React, puede pensar en los componentes funcionales como contenedores que proporcionan elementos de interfaz de usuario específicos para nuestra aplicación y en los Hooks como características que agregan capacidades como gestión de estado, efectos secundarios y optimización del rendimiento a esos componentes. En otras palabras, las dos características son complementarias y trabajan juntas para ayudar a crear una interfaz de usuario adaptable que pueda responder a la entrada del usuario y otras solicitudes de cambios.

Entonces, específicamente, ¿qué es un Hook? Recuerde que anteriormente dije que durante el ciclo de renderizado de React, las funciones de los componentes relevantes se pueden llamar varias veces cuando cambia su estado asociado. Bueno, en una función normal de JavaScript, cada vez que se llama a una función, se crea un nuevo ámbito y sus variables internas se inicializan desde cero. Este comportamiento obviamente no funciona si intentamos mantener un valor cambiante durante la vida de un componente. Por lo tanto, React creó los Hooks, donde los datos del estado interno son rastreados y mantenidos por el entorno de ejecución de React. Aunque los Hooks se llaman dentro de una función, su estado no se pierde entre renderizados porque React lo mantiene por separado internamente.

Veamos un ejemplo investigando el Hook más utilizado, `useState`.

Abra el archivo `App.tsx` del proyecto y actualícelo así:

```tsx
import { useState } from "react"; import "./App.css"; import Home from "./Home"; function App() { const [label, setLabel] = useState("hello world"); return <Home label={label} />; } export default App;
```

Arriba, hemos importado el Hook `useState` del paquete `react` y lo estamos usando en la línea `const [label, setLabel] = useState("hello world")`. Esto es lo que significa esta línea: comenzando desde el lado derecho, estamos llamando al Hook `useState` y dándole un valor inicial de `"hello world"`. El resultado de la llamada a `useState` es una matriz donde el primer elemento es el valor de estado real en sí, `label`, y el segundo elemento es la función `setLabel`, que se utiliza para cambiar el valor del estado `label`. Tenga en cuenta que el valor del estado puede ser cualquier cosa, incluido un objeto complejo.

Ahora, normalmente, React no llamará a la función de componente `App` a menos que su propio estado cambie o un padre la vuelva a renderizar. Sin embargo, incluso si se desencadenara una nueva renderización, nuestro valor de `label` no cambiaría del valor inicial de `"hello world"`, porque solo cuando llamamos a la función `setLabel` React programará una actualización y proporcionará el nuevo valor en la siguiente renderización.

Ahora, una vez que inicializamos nuestro estado local, pasamos `label` a nuestro componente `Home` como una prop usando la sintaxis de llaves de esta manera: `<Home label={label} />`. Si ejecutamos nuestro código nuevamente, debería ver el mismo resultado ya que el valor de `label` no ha cambiado.

Ese fue un ejemplo bastante simple de cómo crear un estado en un componente padre y compartirlo con un componente secundario, pero veamos ahora un ejemplo más dinámico del estado de React. En este ejemplo, tomaremos la entrada del usuario y la mostraremos nuevamente en la interfaz de usuario.

Regrese al archivo `App.tsx` y actualice las importaciones de esta manera:

```tsx
import { ChangeEvent, useState } from "react"; import "./App.css"; import Home from "./Home";
```

Como puede ver, dado que estamos usando TypeScript, hemos actualizado nuestra importación del paquete React para incluir el tipo `ChangeEvent`, ya que lo usaremos para anotar código más adelante. A continuación, comencemos a actualizar la función del componente `App`:

```tsx
function App() { const [label, setLabel] = useState("");
```

Si observa nuestra llamada a `useState`, no ha cambiado mucho, pero restablecimos el valor predeterminado para que sea una cadena vacía, ya que ahora estamos recibiendo su valor de la entrada del usuario. A continuación, agregamos un controlador de eventos llamado `onChange`:

```tsx
const onChange = (e: ChangeEvent<HTMLInputElement>) => { e.preventDefault(); setLabel(e.target.value); };
```

En la implementación de `onChange`, la anotación de tipo de su parámetro se establece en `ChangeEvent<HTMLInputElement>`. Esto significa que el destino del evento (el elemento que desencadenó el evento) es un elemento de entrada HTML (`<input>`). Entonces, cuando ocurre un evento de cambio, `onChange` determina qué debería suceder como respuesta. En este caso, actualizamos el estado `label` existente llamando a `setLabel` con cualquier valor que el usuario haya escrito.

Ahora terminemos el componente agregando nuestro JSX retornado:

```tsx
return ( <> <input type="text" value={label} onChange={onChange} /> <Home label={label} /> </> ); } export default App;
```

El JSX incluye un elemento `input` cuyos atributos pueden parecer un poco inesperados, así que explicaremos: primero, el tipo de entrada es `text`, lo que significa que este elemento recibe texto escrito por el usuario. A continuación, tenemos una propiedad `value`. La propiedad `value` es obligatoria porque en React, todo se renderiza como resultado de cambios de estado, incluso algo tan simple como la entrada de texto. Este patrón, donde el estado de React impulsa el valor del elemento de entrada y un controlador de eventos actualiza el estado, se denomina **componente controlado** (*controlled component*). Por lo tanto, para que nuestro elemento de entrada de texto pueda mostrar y contener texto, necesita un objeto de estado asociado, que en este caso es el estado `label`. Y finalmente, tenemos el controlador de eventos que creamos anteriormente, `onChange`, que ahora está asociado a la propiedad `onChange` del elemento de entrada.

Para evitar confusiones, hagamos un pequeño cambio más en el componente `Home`. Reemplace el elemento `div` con esto: `<div>Received: {label}</div>`.

Si ahora ejecuta este código y comienza a escribir en el nuevo elemento de entrada, debería ver cómo se refleja lo que escribió de esta manera:

> **Figura 5.2** – Echo input

Ahora que hemos cubierto algunas de las características básicas de los componentes funcionales y Hooks de React, pasemos a nuestro siguiente Hook. El Hook `useEffect` está destinado a ejecutarse para **efectos secundarios** (*side effects*), es decir, operaciones que interactúan con el mundo fuera del pipeline de renderizado de React, como llamadas a API, suscripciones, temporizadores o cambios manuales en el DOM. Estos efectos pueden desencadenarse por cambios en el estado, o pueden ejecutarse una vez cuando el componente se monta por primera vez (pasando una matriz de dependencias vacía). Continuemos ampliando nuestro ejemplo anterior agregándole un `useEffect`.

En el caso de este ejemplo, voy a mostrar un `useEffect` que obtiene datos en lugar de cambiar datos para mostrar algunas de las formas en que el mal uso de `useEffect` puede causar problemas. Vale la pena señalar que en el React moderno, la obtención de datos dentro de `useEffect` se considera cada vez más un antipatrón; bibliotecas como React Query o soluciones a nivel de framework como los Componentes de Servidor manejan esto de manera más confiable, pero `useEffect` sigue siendo una herramienta de enseñanza útil para comprender el ciclo de vida de React. Esta vez comencemos con el archivo `Home.tsx`.

En la parte superior del archivo, antes de la declaración de la interfaz `HomeProps`, agregue esto:

```tsx
export type UserType = { userId: number; id: number; title: string; body: string; };
```

Como puede ver, estamos creando un nuevo tipo llamado `UserType` con algunos campos que usaremos para poblar nuestra interfaz de usuario actualizada del componente `Home`. A continuación, actualice la interfaz `HomeProps` de esta manera:

```tsx
interface HomeProps { users?: UserType[]; }
```

Aquí, reemplazamos la propiedad `label` con una propiedad `users` que puede ser `undefined`, como lo indica el signo de interrogación, o una matriz de `UserType`. Usaremos esta matriz para poblar múltiples piezas de datos de usuario en nuestro JSX. Ahora actualice el resto del componente `Home` de esta manera:

```tsx
export default function Home({ users }: HomeProps) { return ( <> {users?.map((user) => { return ( <div key={user?.id} style={{ display: "flex", flexDirection: "column", alignItems: "flex-start", marginBottom: "10px", }} > <div>id: {user?.id}</div> <div>title: {user?.title}</div> </div> ); })} </> ); }
```

Entonces, después de pasar nuestra nueva prop `users` a nuestro componente `Home`, usamos la función `map` para iterar a través de la matriz `users` y devolver un conjunto único de interfaz de usuario para cada usuario. Observe cómo hemos envuelto nuestra llamada a `users?.map` con `<></>`, que como vimos anteriormente se llama Fragmento de React. En este caso particular, solo tenemos un elemento raíz dentro del Fragmento, por lo que no es estrictamente necesario, pero ayuda a aclarar dónde comienza y termina el JSX.

Ahora, si miramos cada iteración de la función `map`, podemos ver que `user` se usa para configurar un conjunto de elementos que muestran el `id` y el `title` del usuario. Además, observe que tenemos una propiedad llamada `key`. Esta propiedad es obligatoria cuando se devuelven varias instancias del mismo elemento y cada clave debe tener un valor único. React usa la clave para identificar qué elementos de la lista han cambiado, se han agregado o se han eliminado durante la reconciliación, por lo que sin ella React no puede actualizar la lista de manera eficiente. Por ahora, no se preocupe por el estilo CSS en línea. Cubriremos eso en capítulos futuros.

Ahora podemos actualizar nuestro archivo `App.tsx`. Edite el archivo de esta manera:

```tsx
import { ChangeEvent, useEffect, useState } from "react"; import "./App.css"; import Home, { UserType } from "./Home"; function App() { const [id, setId] = useState("");
```

Este cambio de código es un poco largo, pero revisémoslo juntos. Lo primero que debe notar es que hay una nueva variable `useState` llamada `id` y tiene un valor predeterminado de una cadena vacía. Usaremos este `id` como parámetro para una llamada a la API de fetch más adelante.

```tsx
const [users, setUsers] = useState<UserType[]>();
```

A continuación, agregamos otra nueva variable `useState` llamada `users`. Recuerde que refactorizamos el componente `Home` para listar una matriz de usuarios y, por lo tanto, esta variable de estado contendrá esos datos. A continuación, configuremos el Hook `useEffect`:

```tsx
useEffect(() => { const idToGet = `https://jsonplaceholder.typicode.com/posts/${id}`; fetch(idToGet).then((result) => { result.json().then((users) => { console.log ("users updated", users); setUsers(Array.isArray(users) ? users : [users]); }); }); }, [id]);
```

El Hook `useEffect` toma dos argumentos: una función y luego una matriz. Para el primer parámetro agregamos una función flecha y para el segundo parámetro agregamos el objeto de estado `id` a la matriz. Son los cambios en los valores de esta matriz (puede haber más de uno y pueden ser estado, props o cualquier otro valor reactivo) los que activan la ejecución del primer argumento, la función flecha. En el caso de este ejemplo, cada vez que cambie nuestra variable de estado `id`, se ejecutará nuestra función flecha.

Expliquemos qué está sucediendo en nuestra función flecha: primero, establecemos una variable `idToGet` en una URL. Esta URL nos proporcionará datos con los que podemos realizar pruebas. Tenga en cuenta que JSONPlaceholder es un servicio gratuito para probar llamadas de red y lo estamos aprovechando aquí. Si el valor de `id` está vacío, la consulta nos proporciona todos los datos disponibles como una matriz. Si tiene un valor, la consulta nos proporciona solo un registro que coincide con el `id`.

A continuación, realizamos nuestra llamada `fetch` utilizando la URL `idToGet`, pero utilizamos la sintaxis de estilo Promesas ya que `useEffect` no admite `async`/`await` directamente en su callback raíz. Sin embargo, puede definir y llamar a una función asíncrona dentro de ella. Cuando regresa la llamada `fetch`, tomamos el valor del resultado, lo analizamos y lo asignamos a nuestro estado `users` con la llamada a `setUsers`. Dado que el resultado podría ser un valor único o una matriz, utilizamos la función `Array.isArray` de JavaScript para determinar si es una matriz o no, y si es un valor único, colocamos el objeto en una matriz.

```tsx
const onChange = (e: ChangeEvent<HTMLInputElement>) => { setId(e.target.value); }; return ( <> id: <input type="text" value={id} onChange={onChange} /> <Home users={users} /> </> ); } export default App;
```

El resto de los cambios en el código son bastante menores. Actualizamos el controlador de eventos `onChange` para usar la nueva función de estado `setId`, que actualiza nuestro estado `id`, y el JSX se actualiza para tomar las nuevas variables de estado. Ejecutemos nuestro nuevo código y veamos qué sucede.

Si aún no lo ha hecho, guarde los cambios en el archivo y ejecute `npm run dev`. Una vez que se cargue la pantalla, debería ver esto:

> **Figura 5.3** – Salida de usuarios

Dado que no estamos proporcionando un valor a nuestra entrada `id`, la llamada a JSONPlaceholder nos proporciona todos los datos. Si ingresa un número de ID como `1`, debería ver solo un registro.

Llevemos ahora este ejemplo un poco más allá. Agregue `users` como segundo elemento a la matriz de dependencias de `useEffect` y ejecute el código nuevamente. Una vez actualizado, abra el depurador de su navegador y vea los registros de la consola. Debería ver el registro de la consola para `"users updated"` mostrándose básicamente para siempre. La razón de este comportamiento debería ser bastante obvia: incluimos el objeto `users` en la matriz de dependencias que activa la ejecución del controlador `useEffect`, pero en ese controlador también actualizamos `users`, lo que desencadena un bucle infinito.

Este error en particular es fácil de detectar, pero en el código real, las renderizaciones no deseadas causadas por `useEffect` son uno de los errores más comunes, especialmente cuando los objetos o matrices en la lista de dependencias cambian de referencia en cada renderizado. Sin embargo, aún se pueden desencadenar renderizaciones no deseadas porque es posible tener un número arbitrario de declaraciones `useEffect` en un solo componente. En un escenario con múltiples `useEffect`, es posible que distintas declaraciones de `useEffect` estén interconectadas en una cascada de cambios de estado.

Por ejemplo, se activa un controlador `useEffect` y este internamente realiza cambios en un estado, y ese cambio de estado activa otro controlador `useEffect`, que a su vez actualiza otro conjunto de valores de estado, y así sucesivamente. Puede ver dónde esta configuración puede desencadenar una cadena de renderizaciones no deseadas. Además, hace que no sea trivial seguir el flujo de cambios de estado.

Al usar `useEffect`, tenga cuidado de no actualizar un valor de estado que también esté en su matriz de dependencias, ya que esto crea un bucle. Actualizar un estado que no está en la matriz de dependencias (como hicimos anteriormente al establecer `users` en respuesta a un `fetch`) está perfectamente bien. Cuando el objetivo es simplemente desencadenar una acción externa sin cambios en el estado local, como una llamada a la API para actualizar datos de la base de datos, `useEffect` se encuentra en su forma más limpia. A continuación, veamos algunas características nuevas de React 19 que pueden reducir parte de nuestra dependencia de `useEffect`.

---

#### Suspense y use

En esta sección, comenzaremos a ver las nuevas características de React 19. En React 19, hay una nueva API disponible llamada `use`. `use` no es en realidad un Hook, pero se llama como tal. La diferencia clave es que, a diferencia de los Hooks, `use` se puede llamar dentro de bloques condicionales y bucles. La función `use` toma una Promesa o un Contexto como parámetro. Aprenderemos sobre Context en el Capítulo 6. No es inmediatamente obvio por qué es necesaria una función como esta, así que comprendamos para qué sirve `use`.

Como habrá notado a lo largo de esta sección, los componentes funcionales no admiten `async`/`await` directamente. Esto significa que no podemos llamar a Promesas directamente en la raíz de un componente funcional. Solo podemos llamar a Promesas desde `useEffect` o desde funciones habilitadas para asincronía como el controlador de eventos `onChange`. Pero ahora en React 19, podemos solucionar esta limitación utilizando la función `use`.

¿Por qué no usar simplemente `useEffect` o un evento asíncrono? En el caso de un controlador de eventos asíncrono, no siempre es posible hacerlo, porque no todas las llamadas asíncronas deben desencadenarse a partir de la interacción del usuario. Y en el caso de `useEffect`, si bien actualizar el estado con datos recuperados es válido, se diseñó principalmente para sincronizarse con sistemas externos, y las matrices de dependencia incorrectas pueden introducir errores fácilmente. Sin embargo, el uso de la función `use` nos permite llamar a nuestra Promesa siempre que se ejecute la función del componente. Además, la función `use` nos brinda una sintaxis que se parece al código síncrono, que es más fácil de leer y seguir.

La forma más sencilla de entender `use` es pensar en ella como la instrucción `await`, que permite que el código se pause y espere a que se resuelva una Promesa. Cuando `use` está esperando una Promesa, el componente se suspende y React muestra una interfaz de usuario de respaldo (*fallback UI*) desde el límite `<Suspense>` más cercano hasta que se resuelva la Promesa. Veamos un ejemplo del uso de esta función con Promesas.

Cree un nuevo archivo llamado `Fetcher.tsx` y comencemos agregando este código:

```tsx
import { use } from "react"; import { UserType } from "./Home"; interface FetcherProps { fetchPromise: Promise<UserType[]>; }
```

Aquí hemos establecido la declaración de la interfaz `FetcherProps`. Observe la propiedad `fetchPromise` de la interfaz. Esta propiedad tiene un tipo de `Promise<UserType[]>` y se utilizará como parámetro de entrada para la función `use`. A continuación, definiremos nuestro componente `Fetcher`:

```tsx
export default function Fetcher({ fetchPromise }: FetcherProps) { const users = use(fetchPromise); return ( <> {users?.map((user) => { return ( <div key={user?.id} style={{ display: "flex", flexDirection: "column", alignItems: "flex-start", marginBottom: "10px", }} > <div>id: {user?.id}</div> <div>title: {user?.title}</div> </div> ); })} </> ); }
```

Nuestro componente comienza llamando a la función `use` con la línea `const users = use(fetchPromise)`. Como se indicó, nuestra prop `fetchPromise` se utiliza como parámetro para la función `use`. Y cuando esa Promesa se resuelve, nos da el resultado, que en este caso es una matriz de usuarios. Por lo tanto, a diferencia del código normal donde escribimos esperas para una Promesa, es React quien espera nuestra Promesa y, una vez que se resuelve, React renderiza la interfaz de usuario adecuada.

Ahora construyamos nuestro segundo componente. Cree un nuevo archivo llamado `Awaitable.tsx`. El componente de este archivo actuará como un componente principal para nuestro componente `Fetcher` y también mostrará el uso del nuevo componente `Suspense`.

Si pensamos en `use` como un método para esperar una Promesa dentro de un Componente Funcional, podemos pensar en `Suspense` como un método para esperar un componente secundario que se renderizará en algún momento en el futuro. Por lo tanto, `Suspense` es un componente que espera un cambio de estado pendiente de un componente secundario y, cuando se completa el cambio de estado, permite que el hijo presente una interfaz de usuario final. Sin embargo, mientras el cambio de estado está pendiente, presenta un respaldo (*fallback*).

Agregue este código en el archivo `Awaitable.tsx`:

```tsx
import { Suspense } from "react"; import Fetcher from "./Fetcher"; import { UserType } from "./Home"; interface AwaitableProps { fetchPromise?: Promise<UserType[]>; }
```

Aquí hemos creado la interfaz `AwaitableProps`, y podemos ver que es básicamente la misma que la interfaz `FetcherProps` y toma un `Promise<UserType[]>`. A continuación, creemos el componente:

```tsx
export default function Awaitable({ fetchPromise }: AwaitableProps) { return ( <Suspense fallback={<div>Loading users ...</div>}> {fetchPromise ? <Fetcher fetchPromise={fetchPromise} /> : null} </Suspense> ); }
```

El componente `Awaitable` nos muestra la declaración de la etiqueta del componente `Suspense`, que tiene una propiedad `fallback` establecida en `<div>Loading users ...</div>`. Esto es lo que se muestra inicialmente mientras se cargan los datos de la Promesa. Pero una vez que se completa la carga de datos, veremos el componente secundario, el `Fetcher`, que por supuesto nos mostrará todos los datos. Observe también que hago una verificación nula de `fetchPromise` para evitar fallas en caso de que la Promesa sea `null` o `undefined`.

> [!NOTE]
> La razón por la que llamé a este componente `Awaitable` es para enfatizar el hecho de que el componente `Suspense` está esperando la finalización de nuestra Promesa. En otras palabras, hasta que regresen los datos de la Promesa, el componente `Suspense` mostrará solo el componente de respaldo. Y una vez que regresan los datos reales, deja de esperar y muestra su componente secundario.

Ahora tenemos un conjunto más de cambios que hacer. Comencemos a actualizar el archivo `App.tsx` agregando una función llamada `fetchData` que nos proporcione nuestra Promesa:

```tsx
import { ChangeEvent, useEffect, useState } from "react"; import "./App.css"; import Home, { UserType } from "./Home"; import Awaitable from "./Awaitable"; async function fetchData(url: string) { const response = await fetch(url); const users = await response.json(); return (Array.isArray(users) ? users : [users]) as UserType[]; }
```

Aquí hemos creado una nueva función llamada `fetchData`. Necesitamos esta función para realizar nuestra llamada asíncrona a la misma API que usamos anteriormente y obtener nuestra Promesa. A continuación, actualicemos el componente `App`:

```tsx
function App() { const [id, setId] = useState("");
```

Hemos agregado un estado llamado `id` y se usa para seleccionar el elemento de datos que queremos obtener de nuestra llamada a `fetchData`. A continuación, llamemos a la función `fetchData`:

```tsx
const idToGet = `https://jsonplaceholder.typicode.com/posts/${id}`; const fetchPromise = useMemo(() => fetchData(idToGet), [idToGet]);
```

Primero, configuramos `idToGet` con la URL que usaremos para nuestra llamada a la API. Luego llamamos a `fetchData(idToGet)` y almacenamos el resultado en `fetchPromise`. Hay dos cosas a tener en cuenta aquí: envolvemos la llamada en `useMemo` para que la misma instancia de Promesa se reutilice en todas las renderizaciones siempre que `idToGet` no haya cambiado, porque la API `use` espera una Promesa estable y se suspendería repetidamente si recibiera una nueva en cada renderizado. Y deliberadamente no hacemos `await` del resultado, porque queremos la Promesa no resuelta en sí misma, que `use` resolverá por nosotros dentro del componente `Fetcher`.

Ahora terminemos este componente creando un controlador que establecerá nuestro `id` y devolverá nuestro JSX:

```tsx
const onChange = (e: ChangeEvent<HTMLInputElement>) => { setId(e.target.value); };
```

Ahora establezcamos nuestro JSX retornado y terminemos este código:

```tsx
return ( <> id: <input type="text" value={id} onChange={onChange} /> <Awaitable fetchPromise={fetchPromise} /> </> ); } export default App;
```

En el JSX retornado podemos ver que nuestro componente `Awaitable` recibe `fetchPromise`, que, cuando se resuelva, mostrará nuestros datos de usuarios.

Si ejecuta este código, debería ver la misma interfaz de usuario que antes, pero esta vez también debería ver el respaldo de Suspense `"Loading users ..."` por solo un momento antes de que se carguen los datos.

---

#### Hooks useDeferredValue y useTransition

Los siguientes Hooks son parte de las características de concurrencia de React, introducidas por primera vez en React 18 y mejoradas en React 19. Estos Hooks están diseñados para permitir que el renderizado se interrumpa y se reinicie más tarde, porque se requiere que el trabajo de interfaz de usuario de mayor prioridad se ejecute primero. Por ejemplo, cuando un usuario está escribiendo en una entrada, la escritura debe tener prioridad sobre otros trabajos de renderizado, para que no se produzcan tartamudeos ni congelamientos. Estos dos Hooks pueden ayudar con este tipo de problemas.

Expliquemos primero el Hook `useDeferredValue`. Este Hook recibe un valor, normalmente una pieza de estado, como parámetro. Cuando ese valor cambia, React primero vuelve a renderizar utilizando el valor diferido anterior (manteniendo la interfaz de usuario receptiva) y luego programa una nueva renderización en segundo plano con el nuevo valor. Esta nueva renderización en segundo plano puede ser interrumpida por una actividad de mayor prioridad y reiniciarse más tarde. Veamos un ejemplo.

En el caso de este ejemplo, primero necesitamos algunos datos de muestra. Creemos un archivo llamado `DeferredData.ts` y agreguemos este código:

```typescript
export type DeferredMessage = { id: number; message: string; }; const count = 30000; export const deferredData: DeferredMessage[] = new Array(count); for (let i = 0; i < count; i++) { deferredData[i] = { id: i + 1, message: "My id is " + i + 1 }; }
```

Como puede ver, hemos creado un tipo `DeferredMessage`. Luego, se establece una variable `count` en 30000, porque queremos introducir deliberadamente un retraso en nuestro renderizado al tener muchos elementos para renderizar. Y luego tenemos nuestra matriz de elementos `DeferredMessage` que nuevamente tiene una longitud de 30000 elementos. Tenga en cuenta que es posible que tenga una máquina más rápida o más lenta que la mía, por lo que es posible que deba ajustar el valor de `count`.

A continuación, creemos un nuevo archivo llamado `DeferredValue.tsx` y comencemos nuestro código con un componente llamado `DeferredValue`. En este primer ejemplo, no usaremos el Hook `useDeferredValue`, ya que quiero mostrar qué sucede si uno no usa ese Hook. Comience el código de esta manera:

```tsx
import { deferredData, DeferredMessage } from "./DeferredData"; export default function DeferredValue() { const [filterTxt, setFilterTxt] = useState(""); const [ filteredMessages, setFilteredMessages ] = useState<DeferredMessage[]>(deferredData);
```

Comenzamos declarando un nuevo componente `DeferredValue`, y esta función tiene dos piezas de estado: `filterTxt` y `filteredMessages`.

Continuemos implementando un controlador `onChange` que actualice nuestras variables de estado:

```tsx
const onChange = (e: ChangeEvent<HTMLInputElement>) => { if (e.target.value) { setFilteredMessages( deferredData .filter((data) => data.message.includes(e.target.value)) ); } else { setFilteredMessages(deferredData); } setFilterTxt(e.target.value); };
```

Aquí hemos creado un controlador de eventos `onChange` para actualizar los valores de nuestro estado según corresponda. Tomamos `e.target.value` de la entrada del usuario y, si tiene un valor, lo usamos para filtrar nuestra matriz `deferredData` y luego actualizamos la variable de estado `filteredMessages` usando la función `setFilteredMessages`. Si `e.target.value` está vacío, simplemente restablecemos a toda la matriz `deferredData`. Luego establecemos el estado `filterTxt` usando la función `setFilterTxt`. Ahora regresemos a nuestro JSX:

```tsx
return ( <div> <input type="text" value={filterTxt} onChange={onChange} /> <br /> <ul style={{ listStyleType: "none" }}> {filteredMessages.map((msg) => ( <li key={msg.id}>{msg.message}</li> ))} </ul> </div> ); }
```

Nuestro JSX tiene dos componentes: un `input` para recibir la entrada de texto del usuario y una `ul` (lista desordenada) que muestra un conjunto filtrado de mensajes.

Ahora vaya al archivo `App.tsx` y actualice el JSX devuelto para que solo devuelva el componente `DeferredValue`. Asegúrese de haber agregado también las declaraciones de importación adecuadas. Guarde los cambios y actualice la página. Si escribe muy rápidamente cuatro caracteres en la entrada, debería ver que con un retraso significativo los mensajes finalmente se filtran. Para este ejemplo, escribí el número 2 cuatro veces. Su pantalla debería verse algo como esto:

> **Figura 5.4** – Salida de usuarios

La cantidad de retraso dependerá de su máquina, pero notará al menos algún retraso. Ahora intentemos cambiar al uso del Hook `useDeferredValue`.

Vuelva a la definición de la función del componente `DeferredValue` y, justo debajo del estado `filteredMessages`, agregue esta línea:

```tsx
const deferredMessages = useDeferredValue(filteredMessages);
```

Observe que el Hook `useDeferredValue` toma el estado `filteredMessages` como su propio parámetro. Ahora vaya al JSX y reemplace la variable `filteredMessages` con la variable de estado `deferredMessages` de `useDeferredValue`. Si ahora guarda e intenta escribir nuevamente, debería ver una capacidad de respuesta significativamente mejor a medida que escribe.

Este ejemplo muestra que el Hook `useDeferredValue` permite interrumpir las renderizaciones de cambio de estado normales reemplazando la variable de estado original, en este caso `filteredMessages`, con su propia variable de estado intermediaria, `deferredMessages`. Al hacerlo, este Hook puede retrasar el renderizado normal retrasando cuándo cambia el valor de su propia variable de estado.

A continuación, veamos un ejemplo del Hook `useTransition`. Tenga en cuenta que este ejemplo será bastante complejo y tendremos que pasar por varias iteraciones del código para comprender completamente cómo funciona `useTransition`, pero también sus limitaciones.

Cree un archivo llamado `Transitioner.tsx` y agregue este código, que crea un nuevo componente `UserItem`:

```tsx
import { useState, useTransition, MouseEvent } from "react"; import { UserType } from "./Home"; export function UserItem({ user }: { user: UserType }) { const start = Date.now(); while (Date.now() - start < 10) {} return <div>{user.title}</div>; }
```

Aquí hemos creado un componente llamado `UserItem` que mostrará el título de un solo objeto de usuario. Sin embargo, también estamos introduciendo un pequeño retraso, `while (Date.now() - start < 10){}`, antes de permitir que regrese nuestra interfaz de usuario JSX. Dado que esta es una acción síncrona, "bloqueará" temporalmente nuestra pantalla y evitará que se ejecute cualquier otra cosa.

En el mismo archivo, creemos ahora un componente principal que creará múltiples instancias de nuestro componente `UserItem`. Llamémoslo `UsersLoader` y, justo encima de `UserItem`, impleméntelo de esta manera:

```tsx
export function UsersLoader() { const users = []; for (let i = 0; i < 200; i++) { users.push({ userId: i, id: i, title: "Title" + i, body: "Body" + i, }); } return ( <> {users?.map((user) => ( <UserItem key={user.id} user={user} /> ))} </> ); }
```

Este componente `UsersLoader` parece extraño porque no estamos usando el estado local ni las props al definir la variable `users`. En su lugar, definimos una matriz normal de JavaScript llamada `users` en la raíz de la definición de la función. Además, insertamos 200 instancias de `UserType` en ella y luego la pasamos directamente al JSX de la instrucción return mediante la función `map`. Sin embargo, es importante recordar esta variable y explicaré por qué muy pronto. Por ahora, solo tenga en cuenta que la gran instanciación de componentes `UserType` y su retraso incorporado harán que nuestra interfaz de usuario no responda deliberadamente.

Ahora creemos un pequeño componente periférico llamado `ShowMessage`, que usaremos para intentar interrumpir las representaciones de nuestros usuarios mostrando un mensaje en su lugar:

```tsx
export function ShowMessage() { return <div>Interrupt!</div>; }
```

El componente `ShowMessage` solo muestra `"Interrupt!"`.

Creemos ahora nuestro componente principal, `Transitioner`. Este componente activará nuestra función `startTransition` desde nuestro Hook `useTransition` y demostrará la capacidad de interrupción de las renderizaciones al usar `useTransition`. Primero, en la parte superior de nuestro archivo `Transitioner.tsx`, agregue el enum `SelectedItem`:

```tsx
enum SelectedItem { Default, Users, Message, }
```

Este enum es un tipo que tiene campos que representan una sola condición. En este caso, tendremos tres estados para la pantalla: un estado predeterminado tras la primera carga, un estado que muestra los datos del usuario y, finalmente, un estado que muestra un mensaje. El enum nos permite seleccionar un estado distinto de una manera segura en cuanto a tipos. A continuación, creemos el componente `Transitioner` en sí. Agregue este código después del enum:

```tsx
export default function Transitioner() { const [selectedItem, setSelectedItem] = useState(SelectedItem.Default); const [_isPending, startTransition] = useTransition();
```

Aquí hemos declarado el nombre de nuestro componente y luego creamos dos variables de estado. La primera variable es nuestro estado local `selectedItem`, que es de tipo enum `SelectedItem` que cambiará nuestra interfaz de usuario para mostrar el elemento deseado. La segunda variable es nuestro disparador de transición, que se compone de dos variables: `_isPending`, que indica el estado de finalización booleano de la transición, pero no la estamos usando, y `startTransition`, que es lo que desencadena las actualizaciones de estado interrumpibles.

A continuación, agregue el controlador de eventos `onClickUsers` como se muestra:

```tsx
const onClickUsers = (e: MouseEvent<HTMLButtonElement>) => { e.preventDefault(); // startTransition(() => { setSelectedItem(SelectedItem.Users); // }); };
```

Aquí hemos agregado la función `onClickUsers` que maneja los clics de los botones. El tipo `MouseEvent` indica qué tipo de evento ocurrió y `HTMLButtonElement` indica qué tipo de elemento desencadenó este evento. A continuación, usamos nuevamente la función `preventDefault()` para no permitir ninguna actividad estándar no deseada. Luego tenemos nuestro Hook `startTransition`, actualmente comentado, que activaría la función `setSelectedItem`, aunque aquí llamamos a `setSelectedItem` directamente. `setSelectedItem` cambia el estado actual de `selectedItem` a `SelectedItem.Users`. Como se indicó, la llamada a `startTransition` está comentada, pero veremos por qué en un momento.

El siguiente controlador de eventos, `onClickMessage`, es básicamente el mismo, excepto que cambia `selectedItem` a `SelectedItem.Message`, como se muestra aquí:

```tsx
const onClickMessage = (e: MouseEvent<HTMLButtonElement>) => { e.preventDefault(); // startTransition(() => { setSelectedItem(SelectedItem.Message); // }); };
```

Ahora agregue el siguiente código para configurar nuestra interfaz de usuario JSX devuelta:

```tsx
return ( <div> <div style={{ display: "flex", justifyContent: "space-between", width: "400px", }} > <button onClick={onClickUsers}>get users</button> <button onClick={onClickMessage}>show message</button> </div> <div> {selectedItem===SelectedItem.Default&&<div>Start here</div>}{" "} {selectedItem===SelectedItem.Users&&<UsersLoader />} {selectedItem===SelectedItem.Message&&<ShowMessage />} </div> </div> ); }
```

Este código tiene una sola etiqueta `div` principal y dos etiquetas secundarias. La primera etiqueta secundaria `div` contiene nuestros dos botones que permiten la selección de nuestro `selectedItem` actual, que nuevamente es un mensaje o `UserType`. La siguiente etiqueta `div` contiene la interfaz de usuario que se mostrará según el botón en el que se haya hecho clic.

Ahora bien, esta es la razón de la complejidad de este ejemplo: se supone que un Hook `useTransition` permite una interrupción del renderizado para el estado que se establece dentro de la función `startTransition`. Para demostrar esta funcionalidad, nuestro ejemplo tiene dos botones que desencadenan un cambio de estado que hace que se renderice su propia interfaz de usuario específica: el botón asociado a `SelectedItem.Users` y el botón asociado a `SelectedItem.Message`.

El resultado deseado de este ejemplo es que cuando primero hacemos clic en el botón Users y luego inmediatamente hacemos clic en el botón Message, deberíamos poder interrumpir el renderizado de la interfaz de usuario de Users y en su lugar renderizar la interfaz de usuario de Message. Ahora, este ejemplo demostrará que si no usamos el Hook `useTransition`, intentar interrumpir el renderizado del botón Users fallará, pero cuando usamos el Hook, tendrá éxito.

Probemos esto. Recuerde que para esta primera ejecución nuestra función `startTransition` está comentada, por lo que deberíamos ver el comportamiento donde nuestro clic en el botón Message se ignora. Cambie el componente devuelto en el JSX del archivo `App.tsx` para usar `<Transitioner />`, guarde y ejecute el proyecto nuevamente. Debería ver esta interfaz de usuario:

> **Figura 5.5** – Ejemplo del Hook useTransition

Haga clic en el botón 'get users' y luego intente inmediatamente hacer clic en el botón 'show message'. Si hacer clic en el botón 'show message' hubiera funcionado, debería haber visto el mensaje `"Interrupt!"`, pero no funcionará, porque la representación de los datos de los usuarios se ha apoderado de la pantalla. En su lugar, después de un retraso, debería ver una columna de título y el texto del número de índice.

Ahora descomentemos la función `startTransition` en ambos eventos de clic de botón. Guarde y vuelva a ejecutar el proyecto. Ahora, si hace clic en el botón 'get users' y luego inmediatamente en el botón 'show message', hacer clic en el botón 'show message' debería detener la llamada a 'get users' y mostrar el mensaje `"Interrupt"`. Como puede ver, usar `startTransition` para tareas costosas de interfaz de usuario puede ayudar a mantener la interfaz de usuario utilizable y receptiva.

Por lo tanto, `useTransition` es bastante útil, pero hay una limitación. `useTransition` solo interrumpirá las renderizaciones desencadenadas por cambios de estado que se llaman directamente desde la función `startTransition`, es decir, su parámetro de cierre. Esto significa, por ejemplo, que si hay otro estado involucrado en la ruta del código, `useTransition` no podrá interrumpir esas representaciones. Veamos un ejemplo rápido de este problema antes de continuar.

Vaya a nuestro componente `UsersLoader` y actualícelo de esta manera:

```tsx
export function UsersLoader() { const [users, setUsers] = useState<UserType[]>([]); useEffect(() => { const users = []; for (let i = 0; i < 200; i++) { users.push({ userId: i, id: i, title: "Title A", body: "Body A", }); } setUsers(users); }, []); return ( <> {users?.map((user) => ( <UserItem key={user.id} user={user} /> ))} </> ); }
```

Primero, puede ver que hemos modificado la variable `users` para usar el estado local. A continuación, tenemos una llamada a `useEffect`, pero no tiene elementos de estado en su segundo parámetro de matriz. Esto indica que el código de nuestro controlador `useEffect` solo debe ejecutarse cuando este componente se monta por primera vez en la pantalla. La lógica del controlador `useEffect` es idéntica a cómo se construyó la matriz `users` anteriormente, excepto que ahora establecemos nuestros resultados en nuestra nueva variable de estado `users` usando la función `setUsers`.

Si ahora guarda y ejecuta el proyecto nuevamente e intenta hacer clic en el botón 'get users' y luego inmediatamente en el botón 'show message', verá que nuestro botón 'show message' ya no responde. Esto sucede a pesar de que todavía estamos llamando a la función `startTransition` desde nuestros controladores de clics. La razón es que nuestro `useEffect` se ejecuta después de la fase de confirmación (*commit phase*) y llama a `setUsers` fuera de cualquier `startTransition`. Debido a que esta actualización de estado no está envuelta en una transición, React la trata como una actualización urgente y el renderizado resultante (que incluye los 200 componentes lentos `UserItem`) no es interrumpible. En otras palabras, no importa dónde se declare la variable de estado, sino si la actualización de estado en sí se llama dentro de un `startTransition`.

---

#### Formularios y Hooks

Los **Formularios HTML** son uno de los elementos más utilizados en el desarrollo web. Si proviene de un entorno nativo, los formularios pueden ser un concepto nuevo, pero son fáciles de entender. Un formulario HTML agrega campos relacionados y permite enviarlos juntos. Por ejemplo, si necesitamos ingresar la información de un nuevo empleado en una base de datos, tendría sentido tener un solo formulario que requiera ciertos campos específicos, sin importar quién sea el empleado. De esta manera no seguimos reinventando la rueda cada vez que un nuevo empleado se une a la empresa. Si el equipo de recursos humanos de una empresa estuviera incorporando a docenas de nuevos empleados, usar un solo formulario consistente ahorraría muchísimo tiempo.

En React 19, el equipo de React ofrece varias mejoras para crear formularios que simplifican enormemente su desarrollo. Veamos un ejemplo ahora.

Antes de construir nuestro primer componente, creemos un objeto de datos que contendrá nuestros datos de usuario. Cree un archivo `UserData.ts` y agregue este código:

```typescript
import { UserType } from "./Home"; export const usersData: UserType[] = [ { userId: 1, id: 1, title: "Title A", body: "Body A", }, { userId: 2, id: 2, title: "Title B", body: "Body B", }, { userId: 3, id: 3, title: "Title C", body: "Body C", }, ];
```

Esta matriz de usuarios se ampliará cada vez que un nuevo usuario se una al sistema.

Cree un nuevo archivo llamado `UserForm.tsx` y comencemos definiendo nuestro componente `UserForm`:

```tsx
import { useActionState, useState } from "react"; import { UserType } from "./Home"; import { usersData } from "./UserData"; export default function UserForm() { const [users, setUsers] = useState(usersData); const [_formState, action, isPending] = useActionState( async (_previousArgs: UserType, formData: FormData) => { const user: UserType = { userId: Number(formData.get("userId")?.toString() || 0), id: Number(formData.get("id")?.toString() || 0), title: formData.get("title")?.toString() || "", body: formData.get("body")?.toString() || "", }; await new Promise((res) => { setTimeout(() => { usersData.push(user); setUsers(usersData); res(null); }, 1000); }); return user; }, { userId: 0, id: 0, title: "", body: "", } );
```

Después de nuestras importaciones, declaramos nuestro componente `UserForm`. En `UserForm` comenzamos definiendo un nuevo estado llamado `users` que se inicializa en nuestra matriz `usersData`.

A continuación, después de la variable de estado `users`, tenemos nuestro primer uso de un Hook relacionado con formularios: `useActionState`. Este Hook asocia una función de acción a nuestro formulario que envía las actualizaciones que nos gustaría realizar. Además, este Hook proporciona el estado del formulario y, por lo tanto, no tenemos que crear por separado variables `useState` individuales para cada uno de los campos de nuestro formulario. Este es un gran beneficio ya que un formulario grande puede contener docenas de campos.

Ahora, si miramos la implementación de nuestra llamada a `useActionState`, podemos ver que están sucediendo algunas cosas. Primero, podemos ver que la matriz devuelta por el Hook `useActionState` tiene múltiples variables: son `_formState`, actualmente sin usar (el guion bajo evita que el linter se queje de que el campo no se usa), `action` e `isPending`. La variable `_formState` contiene el último estado del formulario, es decir, los valores de los campos de nuestro formulario. La variable `action` es la función de envío que se asociará a nuestro formulario. Cuando el clic de un botón envía el formulario, se ejecutará esta acción. Y finalmente, `isPending` simplemente indica si se ha completado un envío.

A continuación, si miramos los parámetros del Hook `useActionState`, el primer parámetro es una función flecha asíncrona que crea un nuevo objeto de usuario y lo agrega a nuestro estado `users`.

> [!NOTE]
> Esta función flecha no está realizando una llamada de red real, ya que aún no nos han presentado la creación de servicios de API. Por ahora crearemos una nueva Promesa y la esperaremos. Esta Promesa agrega nuestro nuevo usuario a la matriz `users` y luego lo devolvemos, por lo que actualiza nuestra propiedad `_formState`. A continuación, tenemos el segundo parámetro de `useActionState`, y este es solo un valor inicial para nuestro valor `_formState`.

Ahora, veamos la definición de nuestro formulario real:

```tsx
return ( <form action={action} style={{ display: "flex", flexDirection: "column", alignItems: "center", }} >
```

Primero, declaramos nuestra etiqueta `form` y asociamos nuestra función de envío `action` a nuestro formulario. Nuestra función de acción es realmente el primer parámetro de nuestro Hook `useActionState`, la función flecha asíncrona, pero usamos la variable `action` que devolvió ese Hook al asociarla a un formulario.

A continuación, como hijos del formulario, definimos varias etiquetas `div` que contienen las etiquetas `label` e `input` asociadas con cada campo de nuestro objeto `UserType`. Agreguémoslas a continuación:

```tsx
<div style={{ width: "250px", display: "flex", justifyContent: "space-between", }} > <label htmlFor="userId" style={{ marginRight: "5px" }}> UserId </label> <input id="userId" name="userId" /> </div> <div style={{ width: "250px", display: "flex", justifyContent: "space-between", }} > <label htmlFor="id" style={{ marginRight: "5px" }}> Id </label> <input id="id" name="id" /> </div> <div style={{ width: "250px", display: "flex", justifyContent: "space-between", }} > <label htmlFor="title" style={{ marginRight: "5px" }}> Title </label> <input id="title" name="title" /> </div> <div style={{ width: "250px", display: "flex", justifyContent: "space-between", }} > <label htmlFor="body" style={{ marginRight: "5px" }}> Body </label> <input id="body" name="body" /> </div> <button type="submit" disabled={isPending}> submit </button> {JSON.stringify(users)} </form> ); }
```

Parece complicado, pero si revisa los elementos, verá que en su mayoría se repiten y son bastante evidentes. Sin embargo, observe que cada `input` no tiene una propiedad `value` ni `onChange`. Todo ese código repetitivo es manejado por nuestro Hook `useActionState`.

Y finalmente, después de los campos de nuestro formulario, hemos agregado un botón llamado `submit` para activar nuestra acción. Observe que el botón es de tipo `submit` y también se deshabilitará si la acción está pendiente. También muestro el contenido de la matriz `users` en una llamada a `JSON.stringify`, para que podamos ver el nuevo usuario agregado en tiempo real.

Ahora actualice el archivo `App.tsx` y cambie el JSX devuelto para que devuelva nuestro componente `UserForm`. Si ejecuta la aplicación ahora, debería ver esto:

> **Figura 5.6** – Ejemplo de UserForm

Aquí podemos ver un formulario con cada uno de nuestros campos de `UserType` enumerados, un botón de envío y luego la versión serializada en cadena de nuestra matriz `users`. Si completa los campos de arriba a abajo de esta manera: `4`, `4`, `"Title D"`, `"Body D"`, debería ver lo siguiente después de un retraso de un segundo:

> **Figura 5.7** – Ejemplo de adición de nuevos datos en UserForm

Como puede ver, tenemos nuestros datos recién agregados que se muestran en la parte inferior de nuestra lista serializada de usuarios.

Por significativo que fuera este ejemplo, está claro que en una aplicación de producción las cosas serían considerablemente más sofisticadas. Por ejemplo, en una aplicación de producción, probablemente tendremos componentes reutilizables de una biblioteca para botones. Pero si creamos un componente separado para ese botón, ¿cómo se deshabilitará ese botón a medida que cambia el estado del formulario? Bueno, hay un nuevo Hook, `useFormStatus`, que puede proporcionar datos de estado del formulario siempre que el componente sea un hijo de nuestro formulario. Construyamos ese componente de botón ahora.

Primero, cree un nuevo archivo `SubmitButton.tsx` y agregue este código:

```tsx
import { useFormStatus } from "react-dom"; export default function SubmitButton() { const { pending } = useFormStatus(); return ( <button type="submit" disabled={pending}> submit </button> ); }
```

La mayor parte de este código no necesita explicación ya que es solo una copia de nuestro botón del componente `UserForm`. Sin embargo, una cosa que es diferente es el uso del Hook `useFormStatus`, que proviene del paquete `react-dom`. El paquete `react-dom` es un paquete complementario que contiene servicios de React específicos para HTML y el DOM.

Este Hook `useFormStatus` puede recibir el estado del formulario en nombre del componente principal. Por lo tanto, no es necesario enviar props a nuestro componente `SubmitButton`.

Ahora regrese a nuestro componente `UserForm` y reemplace el botón de envío sin formato con el componente `SubmitButton` de esta manera: `<SubmitButton />`, y agregue una importación para nuestro `SubmitButton` en la parte superior del archivo `UserForm.tsx`. Probemos esta actualización guardando los cambios. Ahora intente agregar un nuevo usuario, pero esta vez, después de hacer clic en el botón de envío, intente hacer clic nuevamente de inmediato. Debería ver que no insertamos dos instancias de nuestro nuevo usuario, lo que indica que la deshabilitación de nuestro botón está funcionando.

Terminemos esta sección mostrando el Hook `useOptimistic`. El Hook `useOptimistic` está diseñado para permitirle mostrar un valor posible inmediatamente antes de que sea devuelto por una llamada asíncrona. En este sentido, es optimista ya que asume que el valor deseado finalmente será devuelto. Esto parece trivial de entender, pero la mayoría de la gente se confunde cuando ve el código de ejemplo, así que repasemos el siguiente ejemplo lentamente. Usaremos un ejemplo de mensajería para comprender mejor cómo funciona `useOptimistic`.

Cree un archivo llamado `OptimisticMessages.tsx` y comience agregando este código:

```tsx
import { useOptimistic, useState, MouseEvent, ChangeEvent, useTransition } from "react"; type Message = { id: number; message: string }; export function OptimisticMessages() { const [message, setMessage] = useState(""); const [ messagesRetrievedFromApi, setMessagesRetrievedFromApi ] = useState<Message[]>([]);
```

Aquí tenemos un tipo que usaremos, `Message`, que representa nuestros mensajes, y el comienzo de nuestro componente `OptimisticMessages`. El componente comienza creando dos variables de estado. La primera variable `message` representa una cadena que contendrá la entrada del mensaje del usuario. La segunda variable es `messagesRetrievedFromApi`. Esta variable actúa como el almacén local de nuestros datos de la API de mensajes. Para simplificar las cosas, no realizaremos una llamada real a una API: solo fingiremos que lo hacemos y luego agregaremos esos datos a `messagesRetrievedFromApi`. Tenga en cuenta que esta variable de estado jugará un papel importante en nuestro ejemplo.

Ahora creemos un Hook `useOptimistic`:

```tsx
const [optimisticMessages, addOptimisticMessage] = useOptimistic< Message[], string >(messagesRetrievedFromApi, (currentMessages, message) => { return [ ...currentMessages, { id: currentMessages.length + 1, message } ]; });
```

Como se indicó al principio de esta sección, el Hook `useOptimistic` nos permite usar inmediatamente un valor esperado incluso en nuestra interfaz de usuario, aunque es posible que aún no haya regresado de la fuente real. Entonces, en este código, la variable de estado para `useOptimistic` es la variable `optimisticMessages`, que es lo que usaremos en nuestro JSX, y el definidor es `addOptimisticMessage`. Además, podemos ver que la llamada a `useOptimistic` tiene anotaciones de tipo: el primer tipo dado, `Message[]`, indica el tipo de la variable de estado `optimisticMessages`. El segundo tipo, `string`, representa el tipo del mensaje de entrada ingresado por el usuario.

Lo siguiente que debe notar es que nuestro Hook `useOptimistic` también tiene una función flecha implementada. Esta función recibe la lista actual de mensajes, `currentMessages`, y el último mensaje de entrada del usuario. La función se activa llamando a `addOptimisticMessage` y la ejecución de la función actualiza nuestra variable de estado `optimisticMessages`, que luego actualiza nuestra interfaz de usuario. Tenga en cuenta que las cosas se volverán confusas rápidamente, por lo que es importante que recuerde que es `optimisticMessages` el que se usará en nuestro JSX y no `messagesRetrievedFromApi`.

El Hook `useOptimistic` es parte del sistema de **Acciones Asíncronas** (*Async Actions*) nuevo en React 19. Por lo tanto, para que esto funcione, debemos llamar a nuestros definidores relacionados desde un `startTransition`. Agreguemos ese código ahora de esta manera:

```tsx
const [_isPending, startTransition] = useTransition();
```

Como puede ver, tenemos una variable `_isPending`, que no necesitamos usar para este ejemplo, y luego la llamada `startTransition` que usaremos para activar nuestra actualización optimista.

Ahora comencemos a explicar cómo debemos configurar nuestros definidores para que este mecanismo funcione correctamente. Nuestro Hook Optimista, como se mencionó, está diseñado para mostrar el resultado final de una llamada asíncrona de inmediato. Por lo tanto, para hacer esto necesitamos dos rutas de código: una que establece nuestro `optimisticMessages` sincrónicamente, para que pueda mostrarse de inmediato, y otra que establece nuestro `messagesRetrievedFromApi` asincrónicamente (ya que estamos fingiendo que se llama desde una API). En otras palabras, nuestro Hook `useOptimistic` actúa como un espejo que conoce el futuro y lo muestra antes de que realmente suceda. Por eso es optimista y solo se puede utilizar en escenarios en los que se conoce la carga útil que viene.

Comencemos creando primero el código de configuración para el definidor `messagesRetrievedFromApi`, de esta manera:

```tsx
const addNonOptimisticMessage = async (message: string) => { await new Promise((res) => setTimeout(() => { const id = messagesRetrievedFromApi.length + 1; console.log( "updating messagesRetrievedFromApi with id!", id ); setMessagesRetrievedFromApi([ ...messagesRetrievedFromApi, { id, message, }, ]); setMessage(""); res(null); }, 2000) ); };
```

Esta función primero ejecuta una Promesa esperada que actualiza la variable de estado `messagesRetrievedFromApi` y también borra nuestra variable de estado `message`. Nuevamente, debemos hacer esto para dar cuenta del resultado verdadero no optimista. Continuemos:

```tsx
const onChange = (e: ChangeEvent<HTMLInputElement>) => { e.preventDefault(); setMessage(e.target.value); };
```

Aquí definimos nuestro controlador `onChange`, que establece nuestro estado `message` cuando el usuario escribe en el elemento de entrada. A continuación, creemos el controlador `onClick`, que desencadenará la actualización de nuestros mensajes optimistas y no optimistas:

```tsx
const onClick = async (e: MouseEvent<HTMLButtonElement>) => { e.preventDefault(); startTransition(async () => { addOptimisticMessage(message); await addNonOptimisticMessage(message); }); };
```

Aquí hemos configurado el controlador de eventos `onClick` que llama a la función `startTransition`. Observe que el parámetro de esta función es una función flecha asíncrona. Debe ser asíncrona para poder llamar y esperar nuestra función `addNonOptimisticMessage`. Observe también que la función `addOptimisticMessage` se llama primero. Esto tiene sentido ya que el objetivo del Hook `useOptimistic` es presentar nuestro valor deseado primero incluso antes de que se complete el trabajo para establecer ese valor.

Terminemos ahora nuestro código con nuestro JSX devuelto:

```tsx
return ( <div> <input value={message} onChange={onChange} /> <button onClick={onClick}>add</button> <ul style={{ listStyleType: "none" }}> {optimisticMessages.map((m, i) => ( <li key={i}>{m.message}</li> ))} </ul> </div> ); }
```

El componente concluye devolviendo nuestro JSX. Este JSX es una etiqueta principal `div` que contiene un `input`, un `button` y una lista `ul` de mensajes. El `input` acepta el mensaje del usuario. El botón desencadena la adición del nuevo mensaje a la lista completa de mensajes. Y finalmente, la lista `ul` muestra todos los mensajes. Observe que la lista `ul` se crea a partir del objeto de estado `optimisticMessages`, no del objeto `messagesRetrievedFromApi`.

Actualicemos ahora el JSX devuelto del archivo `App.tsx` con nuestro nuevo componente `OptimisticMessages`, guardemos y ejecutemos el proyecto. Una vez que se cargue el proyecto, inicie el depurador de Chrome y abra la pestaña Consola. Si escribe en el elemento de entrada y hace clic en `add`, debería ver que el texto ingresado aparece de inmediato. Además, después de dos segundos, debería ver el mensaje de registro con el ID más reciente en el registro de la consola:

> **Figura 5.8** – Ejemplo de useOptimistic

Observe que no hubo esperas por el valor esperado. `useOptimistic` lo cargó de inmediato y luego recibimos el valor real más tarde.

Hemos completado nuestra introducción a los Hooks de React 19. Usaremos estos Hooks a lo largo de nuestra aplicación final. A continuación, finalicemos este capítulo analizando el nuevo compilador de React.

---

### Sección 3: Compilador de React

React 19 introdujo una nueva característica de compilador: **React Compiler**. React Compiler es una herramienta en tiempo de compilación que memoriza (*memoizes*) automáticamente el código de la aplicación. La memorización reduce el procesamiento innecesario y la asignación de memoria al almacenar en caché los resultados si nada significativo ha cambiado.

React Compiler alcanzó la versión estable (v1.0) en octubre de 2025 y ha sido probado en batalla en las principales aplicaciones de producción en Meta. Cuando el compilador está habilitado, puede aplicar automáticamente las optimizaciones que los desarrolladores anteriormente tenían que hacer a mano usando `useCallback`, `useMemo` y `memo`. Sin embargo, dado que no todos los proyectos han adoptado el compilador todavía, es importante comprender estas herramientas de memorización manual, ya que las encontrará en las bases de código existentes. Aquí hay un resumen de cada una:

- **useCallback**: En JavaScript, la implementación de una función también puede crear nuevas funciones. Esto significa que cada vez que se llama a la función principal, instanciará cada función que haya definido en su implementación. En el caso de React, esto no es bueno para el uso de la memoria, porque como parte de su proceso de renderizado, React llama a las funciones de sus componentes cada vez que cambia cualquiera de sus estados asociados. Esto puede dar lugar a una gran cantidad de asignaciones de memoria innecesarias que luego debe recolectar el recolector de basura (*Garbage Collector*). El Hook `useCallback` permite al desarrollador asociar un grupo de variables de estado relacionadas con una definición de función. Y React solo permitirá que la función se vuelva a crear si cambian una o más de esas variables de estado asociadas.

Aquí está la firma de este Hook:

```typescript
useCallback(fn, dependencies[])
```

- **useMemo**: Este Hook es similar a `useCallback`. Sin embargo, se utiliza para guardar el resultado de un cálculo de larga duración. Este Hook también mantiene un conjunto de dependencias relacionadas y solo vuelve a ejecutar el cálculo si la matriz de dependencias ha cambiado.

Aquí está la firma de este Hook:

```typescript
useMemo(computeValue, dependencies[])
```

- **memo**: Esta es una función y no un Hook. `memo` toma un componente como parámetro. En el caso de `memo`, el conjunto de dependencias asociadas son las props que se envían al componente que está envolviendo. Solo cuando cambian esas props, `memo` permite que el componente se vuelva a renderizar.

Aquí está la firma de esta función:

```typescript
memo(component, optional comparisonFn)
```

En la práctica, el compilador va más allá de lo que puede lograr la memorización manual: analiza el flujo de datos y la mutabilidad de su componente en tiempo de compilación y puede insertar la memorización incluso en rutas de código condicionales (como después de un retorno anticipado) donde no se pueden usar `useMemo` y `useCallback`. Los resultados de producción han sido alentadores: Meta informó cargas iniciales hasta un 12% más rápidas y interacciones más de 2.5 veces más rápidas en la aplicación Quest Store, mientras que Wakelet vio una mejora del 10% en Largest Contentful Paint y aproximadamente un 15% en Interaction to Next Paint.

Dicho esto, el compilador no es magia: requiere que su código siga las Reglas de React (los componentes deben ser funciones puras de sus props y su estado) y omitirá silenciosamente los componentes que no pueda analizar de forma segura. Para proyectos nuevos, Expo, Vite y Next.js ofrecen plantillas de inicio con el compilador habilitado de fábrica. Para las bases de código existentes, el equipo de React recomienda una adopción incremental, habilitando el compilador en partes de su aplicación a la vez mientras confía en pruebas de extremo a extremo para verificar la corrección.

---

### Sección: Resumen

En este capítulo, cubrimos los componentes básicos del desarrollo moderno de React. Comenzamos con los componentes funcionales y vimos cómo no son solo contenedores de interfaz de usuario, sino una parte integral del pipeline de renderizado de React: cada vez que cambia el estado asociado, React llama a la función del componente nuevamente, compara el nuevo DOM virtual con el anterior y confirma solo los cambios necesarios en el DOM real del navegador.

Luego exploramos el sistema de Hooks de React en profundidad. Usamos `useState` para la gestión del estado local, `useEffect` para sincronizarnos con sistemas externos como APIs, y vimos cómo la API `use` y `Suspense` ofrecen un enfoque más limpio y declarativo para la obtención de datos. Examinamos características de concurrencia como `useDeferredValue` y `useTransition` que mantienen la interfaz de usuario receptiva durante renderizados costosos. También creamos formularios utilizando `useActionState` y `useFormStatus` de React 19, y aprendimos cómo `useOptimistic` puede proporcionar comentarios instantáneos a los usuarios antes de que se completen las operaciones asíncronas.

Finalmente, analizamos **React Compiler**, que automatiza el trabajo de memorización que los desarrolladores antes manejaban manualmente con `useCallback`, `useMemo` y `memo`.
