# Parte 2: Desarrollo Frontend con React

## Capítulo 7: Pruebas con Vitest y React Testing Library

### Sección: Introducción

En este capítulo, aprenderemos sobre las pruebas en aplicaciones React. Comenzaremos aprendiendo **Vitest**, un ejecutor de pruebas (*test runner*) con una API compatible con Jest que se integra perfectamente con proyectos basados en Vite. Luego aprenderemos **React Testing Library**, que fomenta la escritura de pruebas desde la perspectiva del usuario en lugar de probar detalles de implementación, lo que da como resultado pruebas que se mantienen confiables incluso cuando se refactoriza el código subyacente. Y finalmente veremos una descripción general de las herramientas de **Chrome Debugger**.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión de las pruebas del lado del cliente en React
- Aprendizaje del mocking
- Depuración de aplicaciones web con Chrome

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También debe estar familiarizado con los conceptos de pruebas unitarias (*Unit Testing*) y simulación (*Mocking*). También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap7`.

Veamos cómo configurar Vitest antes de comenzar:

1. Vaya a su carpeta `FullStackTypeScript` y cree una nueva carpeta llamada `Chap7`.
2. En su terminal o línea de comandos, vaya a la carpeta `FullStackTypeScript/Chap7` y ejecute el siguiente comando:

```bash
npm create vite@latest
```

3. Cuando se le solicite, establezca el nombre en `vitest`, el framework en **React** y la variante en **TypeScript + SWC**.
4. Ejecute `cd vitest` para cambiar a la nueva carpeta del proyecto y ejecute este comando para instalar los paquetes base:

```bash
npm install
```

5. Ahora instalemos Vitest con este comando:

```bash
npm install -D vitest
```

> [!NOTE]
> Observe que hemos utilizado la bandera `-D`, que le indica a npm que coloque este paquete en la sección `devDependencies` de `package.json`.

6. Ahora instale React Testing Library con este comando:

```bash
npm install -D @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom jsdom
```

7. Y finalmente, creemos un nuevo script en la sección `scripts` del archivo `package.json` agregando esto:

```json
"test": "vitest"
```

Este script ejecutará nuestros scripts de prueba.

> [!TIP]
> El código fuente del libro generalmente se establece en el estado final del código. Es mejor tanto para el aprendizaje como para evitar confusiones no depender del código fuente, sino seguirlo y escribir el código usted mismo. Por ejemplo, la versión final del proyecto de prueba define el script de prueba como `"test": "vitest --ui"`. Tómese el tiempo adicional para codificar junto con el libro; valdrá la pena.

Ahora comencemos a aprender sobre Vitest.

---

### Sección 1: Comprensión de las pruebas del lado del cliente en React

En el ecosistema de JavaScript, las pruebas son ejecutadas por ejecutores de pruebas (*test runners*). Los ejecutores de pruebas son aplicaciones de línea de comandos que examinan nuestro proyecto y ejecutan todas las pruebas existentes en él. Durante muchos años, el ejecutor de pruebas más popular ha sido Jest, y sigue siendo el más descargado en general. Sin embargo, en este libro usaremos **Vitest**. Se eligió Vitest porque es un ejecutor de pruebas moderno construido sobre Vite, nuestro sistema de compilación. Al compartir el mismo pipeline de transformación, Vitest elimina la configuración independiente que Jest normalmente requiere para ESM y TypeScript, y se ejecuta significativamente más rápido (las pruebas comparativas suelen mostrar mejoras de 3 a 5 veces con respecto a Jest). Vitest también es en gran medida compatible a nivel de API con Jest, por lo que casi todos los patrones que aprenda aquí se transferirán directamente si se encuentra con un proyecto basado en Jest.

Comencemos esta sección proporcionando un ejemplo simple de prueba con Vitest.

Cree un nuevo archivo llamado `CanDrive.test.ts`. Tenga en cuenta que todas las pruebas en Vitest deben tener `test` o `spec` en el nombre del archivo o el ejecutor de pruebas las ignorará. En general, `test` se utiliza para indicar pruebas unitarias y `spec` se utiliza para pruebas de integración. A continuación, agregue este código:

```typescript
import { expect, test } from "vitest";
```

Para este ejemplo, comencemos en la parte superior del archivo. Lo primero que vemos es una importación del paquete Vitest. Importamos las dos funciones `expect` y `test`. La función `expect` se utiliza para realizar afirmaciones (*assertions*) y la función `test` contiene nuestra implementación de prueba.

Agreguemos ahora una función que probaremos:

```typescript
function areYouOldEnoughToDrive(age: number) { if (age < 18) return false; return true; }
```

Aquí hemos definido una función `areYouOldEnoughToDrive` que verifica la edad de la persona para determinar si tiene la edad suficiente y, si no la tiene, devuelve `false`; de lo contrario, devuelve `true`.

A continuación, creemos nuestra prueba real:

```typescript
test("Check whether person is old enough to drive", () => { const oldEnough = areYouOldEnoughToDrive(33); expect(oldEnough).toBe(true); });
```

Aquí tenemos nuestra primera prueba y observe que estamos usando la función `test` como contenedor para nuestra prueba. Esta es una práctica común al realizar pruebas en JavaScript. Separamos nuestras pruebas en secciones distintas y evitamos que la lógica de cada prueba se filtre a otras pruebas. Cuando se hace correctamente, esto garantiza que cada prueba solo afecte sus propios resultados y no se vea afectada por otras pruebas en ejecución.

Si desglosamos nuestra función `test`, podemos ver que toma dos parámetros: el primer parámetro es simplemente una etiqueta que describe lo que está probando esta prueba. El segundo parámetro es la lógica real de nuestra prueba.

Nuestra prueba es simple: llamamos a la función `areYouOldEnoughToDrive` y recibimos su resultado en la variable `oldEnough`. La variable `oldEnough` es un booleano y nos dice si alguien de cierta edad tiene la edad suficiente para conducir o no. Después de obtener el valor `oldEnough`, usamos la función `expect` para comparar ese valor con otro valor. Entonces, la línea `expect(oldEnough).toBe(true)` se puede leer como *"esperar que la variable oldEnough sea igual a true"*.

> [!NOTE]
> En la mayoría de los demás lenguajes, se realiza una afirmación utilizando la palabra clave `assert`, pero en Vitest y Jest usamos la palabra clave `expect`. Vitest tiene una API `assert` que es compatible con otro framework de pruebas llamado Chai, pero en este libro utilizaremos la API compatible con Jest, ya que es la más utilizada.

Ejecutemos ahora nuestra prueba utilizando el script `test` de `package.json` que habíamos creado anteriormente durante la configuración del proyecto. Utilice este comando: `npm run test`, y debería ver el siguiente resultado:

> **Figura 7.1** – Primera ejecución de prueba

Podemos ver que el resultado nos indica el estado de aprobación o reprobación de nuestras pruebas. Nos indica exactamente cuántas pruebas tuvimos que ejecutar y de esas pruebas cuántas pasaron. Además, observe que el ejecutor de pruebas no sale inmediatamente después de completarse. Esto es para permitir cambios en nuestras pruebas o código si fallan algunas pruebas. Si tuviéramos pruebas fallidas y las corrigiéramos, al guardar nuestros archivos modificados nuestras pruebas se ejecutarían automáticamente de nuevo. Tenga en cuenta que solo se vuelven a ejecutar las pruebas afectadas.

Hagamos una pequeña actualización en nuestra prueba para mostrar qué sucede si una prueba falla. Deje el ejecutor de pruebas en ejecución y dentro de la función de prueba busque la línea `expect` y actualícela así: `expect(oldEnough).toBe(false)`. Observe que hemos cambiado la comprobación `toBe` a un valor de `false`. Si guarda el archivo, la prueba debería ejecutarse de inmediato nuevamente, pero esta vez resultará en una falla que se ve así:

> **Figura 7.2** – Primer fallo de prueba

Como puede ver, la ejecución ha fallado. Sin embargo, esta vez el ejecutor no solo indica el recuento de fallos, sino que también nos da el motivo del fallo al indicar el valor esperado (*Expected*) como `false` y el valor recibido (*Received*) como `true`.

Vitest se ejecutará automáticamente de nuevo si se actualizan las pruebas. Sin embargo, cuando se ejecuta de nuevo debido a una actualización de archivo, solo mostrará los resultados de la prueba afectada. Si necesita volver a ejecutar todas las pruebas, puede presionar la letra **"a"**.

Vitest es nuestro ejecutor de pruebas. Es una herramienta que ejecuta nuestras pruebas en la línea de comandos, pero también es una biblioteca que proporciona muchas utilidades para ayudarnos a escribir nuestras pruebas. Por lo tanto, usemos algunas de las otras características comunes de Vitest para construir una prueba más realista.

En una base de código real, tendríamos múltiples funciones relacionadas para lograr algún objetivo final. Así que comencemos creando primero un código de muestra más complejo. Esto nos permitirá crear múltiples conjuntos de pruebas relacionados, lo que se conoce como una **Suite de Pruebas** (*Test Suite*).

Lo primero que haremos es restablecer el valor de `toBe` en nuestro archivo `CanDrive.test.ts` a `true` y luego en la terminal presione la letra **q** para que nuestro ejecutor de pruebas se detenga. Necesitamos detener temporalmente nuestro ejecutor de pruebas porque, aunque editar pruebas existentes y guardar hará que el ejecutor de pruebas se ejecute automáticamente de nuevo, la adición de nuevos archivos de prueba no se detectará.

A continuación, podemos crear un nuevo archivo que contenga nuestro código que se va a probar. Cree un archivo llamado `User.ts` y agregue este código:

```typescript
type User = { id: number; userName: string; fullName: string; }; export let allUsers: User[] = [];
```

Lo primero que creamos es un nuevo tipo llamado `User` que representa a los usuarios que tenemos que gestionar. Una vez definido ese tipo, creamos una matriz de usuarios llamada `allUsers` que eventualmente llenaremos con nuevos usuarios que creemos.

Ahora definamos una función que cree un nuevo usuario:

```typescript
export function newUser( id: number, userName: string, fullName: string ): User { const user = { id, userName, fullName, }; allUsers.push(user); return user; }
```

Esta nueva función `newUser` toma valores que coinciden con los campos del tipo `User` y la usamos para tomar esos valores y crear un nuevo objeto de usuario. Además, esta función agrega el usuario recién creado a la lista de `allUsers` y luego devuelve el objeto.

Ahora que podemos crear usuarios, construyamos una función que pueda recuperar un usuario:

```typescript
export function getUser(id: number) { return allUsers.find((usr) => usr.id === id); }
```

La función `getUser` recupera un solo usuario de la lista `allUsers` filtrando por `id`. La función utiliza el método `find`, sobre el cual aprendimos en el Capítulo 3, para seleccionar un usuario en función de su `id`.

A continuación, creemos una función más:

```typescript
export function getLatestId() { return Math.max(...allUsers.map((usr) => usr.id)) + 1; }
```

La última función que creamos es `getLatestId`. Esta función mapea nuestra lista de usuarios y obtiene cada ID de usuario. Luego utiliza el objeto global `Math` y su método `max` para recibir la lista de todos los ID de usuario y obtener el más grande. Luego tomamos el valor más grande, le sumamos 1 y lo devolvemos. Usaremos esta función para incrementar los valores de ID al crear nuevos usuarios. Esto completa el código que necesitamos para comenzar a probar.

Creemos ahora nuestras pruebas.

Cree un nuevo archivo llamado `User.test.ts`. Nombrar nuestro archivo de prueba con el mismo nombre que el archivo de código que se está probando es una práctica estándar. Agregue este código al archivo de prueba:

```typescript
import { beforeAll, describe, expect, it } from "vitest"; import { allUsers, getLatestId, newUser } from "./User";
```

Lo primero que agregamos son nuestras importaciones y, como puede ver, tenemos algunas funciones nuevas de nuestro paquete `vitest`, así como algunos de los miembros de nuestro archivo `User.ts`. Veamos cómo estamos usando estos elementos:

```typescript
describe("Check User", () => {
```

Primero, creamos un contenedor de nivel superior llamando a nuestra función `describe`. Esta función está diseñada para ser un descriptor de varios conjuntos de pruebas relacionados. Como puede ver, tiene una etiqueta, `"Check User"`, que describe qué grupo de elementos estamos intentando probar y un segundo parámetro que actúa como contenedor para nuestras pruebas reales. Continuemos con el siguiente conjunto de código:

```typescript
beforeAll(() => { const newUsers = [ { id: 1, userName: "dave", fullName: "Dave Choi", }, { id: 2, userName: "linda", fullName: "Linda Smith", }, { id: 3, userName: "jack", fullName: "Jack Johnson", }, { id: 4, userName: "pam", fullName: "Pamela Benson", }, ]; newUsers.forEach((usr) => allUsers.push(usr)); });
```

Aquí tenemos el uso de la función `beforeAll`. Esta función, como su nombre indica, se ejecuta una vez antes de que todas las pruebas en nuestra función `describe` tengan la oportunidad de ejecutarse. El propósito de esta función es inicializar o establecer cualquier requisito previo que puedan necesitar todas nuestras pruebas. En nuestro caso, está poblando la matriz `allUsers` con datos de prueba.

> [!NOTE]
> También hay una función llamada `beforeEach` que proporciona una funcionalidad similar pero está diseñada para ejecutarse antes de cada prueba individual. Además, hay funciones como `afterAll` y `afterEach` que se ejecutan después de todas las pruebas o después de cada prueba, respectivamente.

A continuación, veamos la primera prueba en nuestro conjunto de pruebas:

```typescript
it("newUser function creates a new User object", async () => { const id = getLatestId(); const userName = "tim"; const fullName = "Timothy Green"; const user = newUser(id, userName, fullName); expect(user.id).toBe(id); expect(user.userName).toBe(userName); expect(user.fullName).toBe(fullName); });
```

Como puede ver, usamos la función `it` para contener nuestra prueba. La función `it` es efectivamente la misma que la función `test` que usamos anteriormente, pero está diseñada para usarse dentro del contenedor `describe` como parte de una suite de pruebas diferentes pero relacionadas.

Si observa la implementación de la prueba, llamamos a la función `newUser` del archivo `User.ts` y obtenemos un objeto llamado `user`. Luego usamos la función `expect` en ese objeto para verificar que los valores de sus campos coincidan con los valores de los campos que pasamos a la función `newUser`.

Si guarda y ejecuta las pruebas nuevamente, debería ver pasar dos pruebas: nuestra prueba original de `CanDrive` y esta nueva.

Ahora, como se muestra, usamos un método llamado `toBe` para realizar afirmaciones específicas. Estos se llaman **Matchers** (emparejadores) y hay una gran variedad entre los que podemos elegir. Continuemos actualizando nuestra suite de pruebas con algunos de los otros Matchers disponibles.

Abra el archivo `User.test.ts` nuevamente y, debajo de la primera función `it`, agregue una nueva función `it` de esta manera:

```typescript
it( "newUser function creates a new User object with valid fields", async () => { const lastId = Math.max(...allUsers.map((usr) => usr.id)); const id = getLatestId(); const userName = "will"; const fullName = "William Banks"; const user = newUser(id, userName, fullName); expect(user.id).toBeGreaterThan(lastId); expect(user.fullName).toContain(" "); expect(user.fullName).not.toBeFalsy(); });
```

Como puede ver, esta prueba tiene varios Matchers nuevos y una nueva palabra clave `not`. Repasemos esta nueva prueba `it`: lo primero que notamos es que se crea una variable `lastId` que toma el valor de ID más grande que existe actualmente. Inmediatamente después de esa línea, ejecutamos nuestra función `getLatestId` para obtener el nuevo valor de ID adecuado. Luego creamos nuestro nuevo usuario como lo hicimos antes, usando `newUser`.

Repasemos ahora cada Matcher: el primer Matcher `toBeGreaterThan` obviamente verifica si `user.id` es mayor que la variable calculada `lastId`, lo cual por supuesto debería ser. El siguiente Matcher `toContain` verifica que nuestro campo `fullName` tenga un nombre y apellido adecuados separados por espacios en blanco. Y finalmente tenemos nuestro último Matcher, que es un poco inusual: entre las funciones `expect` y `toBeFalsy` vemos la palabra clave modificadora `not`. Aquí estamos indicando que queremos lo opuesto al significado normal de nuestro Matcher. En otras palabras, en este caso, queremos encontrar un valor que no sea *falsy*. Recuerde del Capítulo 3 que un valor falsy puede ser una cadena vacía. En este caso nuestro valor no está vacío y por tanto es válido. Si guarda su archivo, la prueba debería tener éxito.

Esta fue una introducción a la API `expect` de Vitest. Esta API será la base de nuestras pruebas unitarias del lado del cliente de React. Tenga en cuenta que hay muchos más Matchers disponibles y, a medida que continuemos este capítulo y comencemos nuestros capítulos de creación de proyectos, usaremos más de ellos. Analicemos ahora React Testing Library, una biblioteca muy importante de herramientas de prueba que nos ayuda a probar nuestros componentes de React.

---

### Sección 2: React Testing Library

**React Testing Library** es un conjunto de paquetes npm que proporcionan utilidades específicamente para probar componentes de React. El objetivo declarado del proyecto es permitir que las pruebas se realicen de una manera similar a cómo un usuario usaría los componentes de una página. Exploremos cómo se ve esto en términos de código.

Lo primero que debemos hacer es actualizar nuestro archivo `vite.config.ts`. La razón de esto es que Vitest tiene dos modos de ejecución: el modo predeterminado es ejecutarse en un entorno Node.js. Desafortunadamente, esto no funcionaría para probar aplicaciones web, por lo que debemos cambiar a otro modo, que se llama **jsdom**. Este modo significa que cuando se ejecuta Vitest, simula un entorno de navegador.

Abra su archivo `vite.config.ts` y actualícelo de esta manera:

```typescript
/// <reference types="vitest" /> import { defineConfig } from "vite"; import react from "@vitejs/plugin-react-swc";
```

Observe la referencia en la parte superior. Esto está ahí para que los tipos asociados de TypeScript para las configuraciones de prueba se puedan manejar sin mostrar errores.

```typescript
// https://vitejs.dev/config/ export default defineConfig({ plugins: [react()], test: { globals: true, environment: "jsdom", }, });
```

En la función `defineConfig`, agregamos una nueva propiedad llamada `test` debajo de la propiedad `plugins` (cuando seleccionamos React durante nuestra instalación de Vite, Vite agregó el complemento de React a esta configuración). La propiedad `test` tiene dos subpropiedades: `globals` y `environment`. La propiedad `globals` sirve para permitir la compatibilidad con bibliotecas como Testing Library, que asumen que la API de Jest está disponible globalmente en todas las pruebas de la aplicación (esto se refiere a funciones como `expect`). La propiedad `environment` nos permite cambiar del entorno Nodejs a un entorno de simulación de navegador llamado `jsdom`. Tenga en cuenta que instalamos `jsdom` y otras dependencias relacionadas con Testing Library cuando configuramos nuestro proyecto inicialmente.

Ahora, comencemos a usar React Testing Library. Primero actualice el archivo `App.tsx` con este nuevo código:

```tsx
import "./App.css"; function App() { return ( <a href="https://react.dev/learn">Learn React</a> ); } export default App;
```

Realmente no hay nada nuevo que ver aquí. Nuestro componente `App` ahora simplemente devuelve una sola etiqueta de ancla que envía al usuario al sitio web de documentación de React. Continuemos.

Cree un nuevo archivo llamado `App.test.tsx` y agregue este código:

```tsx
import { test, expect } from "vitest"; import { render } from "@testing-library/react"; import "@testing-library/jest-dom"; import App from "./App";
```

Primero, en las importaciones, puede ver que importamos el miembro `render` de `@testing-library/react`. La función `render` es lo que crea o renderiza nuestro componente actualmente probado.

Después de esa importación, vemos la importación de todo el paquete `@testing-library/jest-dom`. Este paquete contiene Matchers adicionales que funcionan con Testing Library para realizar afirmaciones.

A continuación, veamos nuestra prueba real:

```tsx
test('renders learn react link', () => { const { getByText } = render(<App />);
```

Comenzamos creando una etiqueta descriptiva para nuestra prueba utilizando la función `test`. A continuación, llamamos a la función `render` para instanciar nuestro componente `App` y renderizar su HTML. `render` también nos proporciona funciones de utilidad a las que podemos llamar que dan acceso a cualquier elemento que se encuentre en el HTML renderizado. La función `getByText` es una de las funciones más utilizadas y su propósito es buscar elementos por cualquier contenido de texto que puedan tener.

Llamemos a `getByText` a continuación:

```tsx
const linkElement = getByText(/learn react/i);
```

Como puede ver, hemos llamado a la función `getByText` pasando una expresión regular. Las dos barras diagonales indican una expresión regular, el texto entre las barras es el término de búsqueda y la `i` significa que no distingue entre mayúsculas y minúsculas (*case-insensitive*). El retorno de la función se establece en la variable `linkElement`. Si pasa el cursor sobre `linkElement`, notará que no es un valor anulable. Esto significa que la función `getByText` siempre devolverá el elemento coincidente o, si falla, fallará su prueba.

```tsx
expect(linkElement).toBeInTheDocument();
```

Y finalmente, tenemos nuestra afirmación `expect`. Observe que esta afirmación utiliza el comparador `toBeInTheDocument`. Este comparador comprueba si nuestro elemento `linkElement` existe en el componente `App` renderizado. Esta comprobación es un poco redundante ya que `getByText` fallaría si no se encontrara el texto. Sin embargo, lo usamos aquí para presentar el comparador `toBeInTheDocument`. También tenga en cuenta que el comparador `toBeInTheDocument` es parte del paquete `@testing-library/jest-dom` y no parte de Vitest o Jest propiamente dichos. Y por último, recuerde cerrar la función:

```tsx
});
```

Ahora, si guardamos y volvemos a ejecutar nuestras pruebas, deberíamos ver esto:

> **Figura 7.3** – Primera ejecución de prueba de React Testing Library

En este libro, utilizaremos un patrón de creación de archivos de prueba donde nuestros archivos de prueba existen dentro del mismo directorio que el archivo que se está probando. Este no es el único estilo de creación de archivos de prueba. También verá proyectos donde los archivos de prueba se colocan en una carpeta dedicada, generalmente `__tests__`. Cualquiera de los dos estilos es válido. Pero lo que debe ser consistente es la inclusión de la palabra `test` o `spec` en el nombre del archivo.

Ahora hemos aprendido a escribir pruebas básicas utilizando Vitest y React Testing Library. Sin embargo, nuestro conocimiento actual no sería suficiente para probar aplicaciones complejas. Por lo tanto, veamos ahora cómo hacemos simulaciones (*mocking*) en JavaScript.

---

### Sección 3: Aprendizaje de Mocking

En Vitest, existen múltiples métodos para realizar simulaciones en nuestras pruebas. Podemos simular archivos de módulos completos. Podemos simular funciones individuales. E incluso podemos espiar (*spy*) nuestros mocks y obtener métricas como cuántas veces han sido llamados. Echemos un vistazo a algunos ejemplos específicos de mocking con Vitest.

Para hacer las cosas un poco más fáciles, hagamos primero una configuración adicional. En la carpeta `src`, cree un archivo `setupVitest.ts` y agregue esta instrucción de importación:

```typescript
import "@testing-library/jest-dom";
```

Como puede ver, hemos agregado una importación para el paquete de extensión `jest-dom`. Al agregar esto a un archivo de configuración global, ya no necesitamos importarlo en cada prueba. A continuación, abra el archivo `vite.config.ts` y actualice la propiedad `test` de esta manera:

```typescript
test: { globals: true, environment: "jsdom", setupFiles: "./src/setupVitest.ts", },
```

Ahora hemos configurado nuestra configuración de Vitest para que, al cargar el ejecutor, ejecute el archivo `setupVitest.ts` e importe globalmente el paquete `jest-dom`.

Continuemos creando nuestros archivos de código que vamos a probar. Primero, creemos un archivo de API que contenga las diversas consultas que utilizarán nuestros componentes. Cree el archivo `Api.ts` y agregue este código:

```typescript
export type User = { id: number; name: string; username: string; email: string; }; export type Todo = { userId: number; id: number; title: string; completed: boolean; };
```

Primero, hemos creado dos nuevos tipos, `User` y `Todo`, que contienen la información de tipado relevante que necesitamos para los elementos devueltos de nuestras consultas de API. Definamos ahora nuestra primera función de consulta:

```typescript
export async function getUsers() { const url = "https://jsonplaceholder.typicode.com/users"; const response = await fetch(url); if (response.ok) { const users: User[] = await response.json(); return users; } return []; }
```

Aquí hemos definido la función `getUsers` que nos devuelve una colección de usuarios. Como puede ver, llamamos a `fetch` a JSONPlaceholder para obtener una matriz de usuarios y devolverlos.

```typescript
export async function getTodos() { const url = "https://jsonplaceholder.typicode.com/todos"; const response = await fetch(url); if (response.ok) { const todos: Todo[] = await response.json(); return todos; } return []; }
```

Aquí hemos creado la función `getTodos`, que nuevamente consulta JSONPlaceholder para obtener una matriz de elementos de tareas pendientes (*todos*).

Creemos ahora nuestro archivo de componente que utilizará estas funciones de API. Cree el archivo `UserList.tsx` y agregue este código:

```tsx
import { User } from "./Api"; export interface UserListProps { users: User[]; } export function UserList({ users }: UserListProps) { return ( <ul> {users.map((usr) => ( <UserItem key={usr.id} user={usr} /> ))} </ul> ); }
```

El primer componente que hemos creado es el componente `UserList`. Toma `UserListProps` como su parámetro de props y usa la propiedad `users` para crear una lista de componentes `UserItem`. Veamos la definición del componente `UserItem` a continuación:

```tsx
export interface UserItemProps { user: User; } export function UserItem({ user }: UserItemProps) { return <li data-testid={`li-${user.id}`}>{user.name}</li>; }
```

El componente `UserItem` toma un solo usuario y crea un `li` que muestra el nombre completo del usuario. Observe la nueva propiedad llamada `data-testid`. Establecemos esta propiedad en una cadena que comienza con el texto `"li-"` y agrega el número de ID del usuario. Esta propiedad se consultará y utilizará más adelante una vez que ejecutemos nuestras pruebas.

Ahora creemos nuestras pruebas que usan mocks. Primero cree el archivo `UserList.test.tsx` y agregue este código:

```tsx
import { describe, expect, it, vi } from "vitest"; import { render } from "@testing-library/react"; import { getUsers, User } from "./Api"; import { UserList, UserListProps } from "./UserList"; describe("Testing UserList", () => {
```

Aquí agregamos nuestro descriptor que nos dice qué grupo de pruebas estamos a punto de ejecutar en nuestro conjunto. Ahora, debido a que el mocking puede ser bastante complicado, en el caso de este ejemplo, agregaré solo una prueba a la vez a la función `describe`.

Comencemos explicando una función especial llamada `vi.fn`. Esta función se utiliza con mucha frecuencia y proporciona la capacidad de simular una sola función directamente. En otras palabras, podemos usar la función `fn` para reemplazar la implementación de una función con una específica para las pruebas.

Creemos un ejemplo, como se muestra a continuación:

```tsx
it("use an fn", async () => { const getUsers = vi.fn<() => Promise<User[]>>(async () => [ { id: 1, name: "David Choi", username: "dave", email: "dave@test.com", }, ]); const users = await getUsers();
```

Aquí hemos creado un mock de nuestra función de API `getUsers` existente mediante el uso de `vi.fn`. Ahora, como usamos TypeScript, estamos proporcionando una anotación de tipo específica, `vi.fn<() => Promise<User[]>>`, ya que la función de simulación `fn` no sabe qué tipo de función estamos intentando implementar. Luego pasamos una implementación personalizada de nuestra función `getUsers` como único parámetro de `vi.fn`. Nuestra implementación de prueba devuelve solo un objeto de usuario en una matriz. Y finalmente, llamamos a la función simulada `getUsers` y recibimos su valor devuelto en la variable `users`.

Veamos ahora el código de afirmación:

```tsx
const { getByTestId } = render(<UserList users={users} />); const li = getByTestId("li-1"); expect(li).toBeInTheDocument();
```

Aquí estamos renderizando el componente `UserList` pasándole la prop `users`, que tiene nuestros datos simulados con un solo registro de usuario. Luego tomamos la función `getByTestId` disponible para buscar un ID con el valor `"li-1"`. `getByTestId` busca una propiedad `data-testid` que tenga el valor de cadena coincidente. Recordará que esta propiedad ya estaba configurada en nuestro componente `UserItem`.

Luego finalmente ejecutamos nuestra llamada `expect` que intenta afirmar que la variable `li` está de hecho en el documento renderizado. Ahora cierre la función de prueba:

```tsx
}); });
```

Ahora, si guardamos y ejecutamos la prueba, deberíamos ver esto:

> **Figura 7.4** – Primera prueba de Mock

Suponiendo que dejó su ejecutor de pruebas en ejecución, verá esta pantalla, pero si lo reinició, debería ver que todas las pruebas se ejecutan nuevamente, incluida esta. Tenga en cuenta que el ejecutor de pruebas indica a qué prueba se refiere proporcionando tanto la etiqueta `describe` como la etiqueta `it` de la prueba, que en este caso es `"use an fn"`.

Ahora, debajo de la primera función `it`, agreguemos otra prueba como esta:

```tsx
it("use an fn twice", async () => { const getUsers = vi .fn<() => Promise<User[]>>() .mockImplementationOnce(async () => [ { id: 1, name: "David Choi", username: "dave", email: "dave@test.com", }, ]) .mockImplementationOnce(async () => [ { id: 1, name: "David Choi", username: "dave", email: "dave@test.com", }, { id: 2, name: "John Lee", username: "jon", email: "jon@test.com", }, ]);
```

Como puede ver, esta prueba también simula la función `getUsers`, sin embargo, utiliza una sintaxis nueva. El método `mockImplementationOnce` significa que puede cambiar la implementación de la función una vez por cada vez que se utiliza esta función. En este caso queremos ejecutar nuestra función `getUsers` dos veces, por lo que estamos llamando al método `mockImplementationOnce` dos veces en `vi.fn`. En su primera ejecución nos dará solo un registro. Y en la segunda ejecución nos devolverá dos registros.

Continuemos con las afirmaciones reales:

```tsx
const users1 = await getUsers(); const { getByTestId: getByTestIdFirst } = render( <UserList users={users1} /> ); const li1 = getByTestIdFirst("li-1"); expect(li1).toBeInTheDocument();
```

En este código hemos llamado a nuestra función `getUsers` por primera vez. Por lo tanto, debemos asumir que debe existir un elemento `li` con un `data-testid` de `"li-1"`. Se afirma que este elemento existe mediante la línea `expect(li1).toBeInTheDocument()`. Cuando ejecutemos nuestra prueba, veremos si esto realmente funciona.

```tsx
const users2 = await getUsers(); const { getByTestId: getByTestIdSecond } = render( <UserList users={users2} /> ); const li2 = getByTestIdSecond("li-2"); expect(li2).toBeInTheDocument(); expect(getUsers).toHaveBeenCalledTimes(2); });
```

Y luego, en este conjunto final de pruebas, llamamos a nuestra función `getUsers` por segunda vez y, por lo tanto, esperamos que exista un elemento `li` con `data-testid` de `"li-2"`. Creemos que esto será cierto ya que configuramos nuestro mock para devolver dos registros en la segunda llamada, y uno de esos registros tiene un ID de 2. Probamos esa afirmación utilizando la misma función `toBeInTheDocument` que nuestra prueba anterior.

Además de esa prueba, notará que tenemos una afirmación adicional: la línea `expect(getUsers).toHaveBeenCalledTimes(2)`. Esta línea cuenta cuántas veces se ha ejecutado nuestra función `getUsers` y confirma que son exactamente dos veces.

Si guardamos nuestro archivo de prueba actualizado, deberíamos ver esto:

> **Figura 7.5** – Segunda prueba de Mock usando fn

La salida confirma dos pruebas aprobadas en un archivo, y la lista de pruebas aprobadas incluye la etiqueta `"use an fn twice"`.

A continuación, hagamos una simulación a nivel de módulo (*module level mocking*). En el mismo archivo de prueba, vaya hacia la parte superior del archivo justo debajo de la última instrucción de importación y agregue esta línea:

```typescript
vi.mock("./Api");
```

Aquí hemos agregado un mock a nivel de archivo para el archivo del módulo `Api.ts` sin definir explícitamente cuáles son las implementaciones simuladas todavía. Recuerde que un mock es una especie de mecanismo de anulación (*override*). Nos permite cambiar la implementación de miembros de módulos importados. Tenga en cuenta también que llamar a `vi.mock` desde cualquier lugar dentro del archivo tendrá un efecto global en todo el archivo para el módulo simulado. Esto se debe a que cualquier llamada a `vi.mock` se eleva (*hoisted*) de manera invisible a la parte superior del archivo, antes de cualquier instrucción de importación y, por lo tanto, afecta cualquier instrucción de importación estática para el mismo módulo. Mostraré un ejemplo de cómo hacer un mock específico para un caso de prueba más adelante.

Además, usar `vi.mock` significa que actualmente los miembros del módulo importado no tienen definición y por lo tanto son `undefined`. Pero más adelante definiremos implementaciones según sea necesario dentro de nuestras pruebas. Cuando llama a `vi.mock` solo con la ruta del módulo y sin una función de fábrica, Vitest simulará automáticamente el módulo (*automock*), reemplazando todas las funciones exportadas con stubs vacíos `vi.fn()` que devuelven `undefined` de forma predeterminada. Si desea mantener intactas las implementaciones originales y al mismo tiempo poder rastrear llamadas y, opcionalmente, anular el comportamiento más adelante, puede pasar `vi.mock("./Api", { spy: true })`. Esto envuelve cada exportación en un espía sin reemplazar la lógica subyacente.

Ahora sigamos adelante y definamos una nueva prueba donde agregamos una implementación de simulación específica para el módulo `Api`. Después de nuestra segunda prueba `it`, agregue otra prueba como esta:

```tsx
it("use a mock", async () => { vi.mocked(getUsers).mockImplementation(async () => [ { id: 1, name: "Dave Choi", username: "dave", email: "dave@test.com", }, ]); const users = await getUsers();
```

En esta nueva prueba hemos creado un nuevo mock. Sin embargo, observe que no usamos `vi.fn` para hacerlo. En su lugar, usamos `vi.mocked`. La llamada a `vi.mocked` toma cualquier miembro del módulo que simulamos usando `vi.mock`, lo cual acabamos de hacer en la parte superior de nuestro archivo.

Ahora, como sabemos que el módulo `Api` contiene la función `getUsers` como miembro, pasamos esa función a la llamada `vi.mocked` y luego llamamos a `mockImplementation` sobre ella con nuestros datos simulados. Luego, estos datos se devuelven y se utilizan para completar la variable `users`.

A continuación, construyamos nuestras afirmaciones:

```tsx
expect(users[0].username).toBe("dave"); expect(getUsers).toHaveBeenCalled(); expect(getUsers).toHaveReturned(); });
```

Aquí tenemos tres afirmaciones `expect`: la primera comprueba el primer usuario de la matriz y verifica que su nombre de usuario sea `"dave"`. Luego afirmamos que la función simulada `getUsers` fue llamada al menos una vez. Y finalmente afirmamos que `getUsers` devolvió algo. Nuevamente, guardar el archivo debería ejecutar nuestras pruebas con éxito. Sigamos adelante.

Esta vez agreguemos un mock parcial (*partial mock*). Un mock parcial significa que estamos simulando solo algunos de los miembros de un módulo. Debajo de nuestra última prueba `it`, agregue esta nueva prueba:

```tsx
it("use a partial mock", async () => { vi.doMock("./UserList", async () => { const actual = await vi.importActual("./UserList"); return { ...actual, UserList: ({ users }: UserListProps) => { return ( <ul> <li>John Right</li> </ul> ); }, }; }); const mod = await import("./UserList");
```

Hemos definido una nueva prueba etiquetada como `"use a partial mock"` y llamamos a `vi.doMock` para configurar nuestra simulación. Ya hemos visto el uso de la función `vi.mock`, que proporciona un módulo simulado que es global para todo el archivo. En este caso, el uso de `vi.doMock` nos permite simular un módulo solo dentro de un contenedor específico, actualmente nuestra prueba `it`. Además, cada vez que hacemos un mock, ya sea un `doMock` o un mock normal, podemos anular inmediatamente la implementación existente pasando una función.

Entonces, en el segundo parámetro de nuestro `vi.doMock`, la función, comenzamos llamando a `vi.importActual`. Como su nombre indica, esta llamada importa la implementación real del archivo del módulo `UserList`. Y en este caso, queremos la implementación completa y real del módulo porque pretendemos simular solo un subconjunto de las funciones. A continuación, en la declaración de retorno, tomamos la variable real del módulo y usamos el operador de propagación (*spread*) para que sus miembros pasen a formar parte de un nuevo objeto devuelto. Luego creamos una nueva implementación del componente `UserList` que tiene un retorno JSX codificado que incluye un elemento `li` con el contenido `"John Right"`. Esta implementación simulada de `UserList` anulará la `UserList` original.

Para reiterar, esta configuración nos dará todos los miembros de `UserList.tsx` tal como están, excepto el componente `UserList` en sí, que hemos anulado.

Y finalmente, tenemos nuestra importación dinámica del módulo `UserList` simulado. Una importación dinámica, a diferencia de las importaciones estándar que hemos estado usando, se puede declarar en cualquier lugar que permita el uso de `async`/`await`. Y esa importación existirá solo dentro de ese contexto, que en este caso sería nuestra prueba `it`.

Simulemos ahora la función `getUsers` nuevamente:

```tsx
const getUsers = vi.fn<() => Promise<User[]>>(async () => [ { id: 1, name: "David Choi", username: "dave", email: "dave@test.com", }, ]); const users = await getUsers();
```

Como puede ver, la hemos simulado usando `vi.fn` y devuelve algunos valores codificados, pero observe que el valor para `name` es deliberadamente diferente del `"John Right"` que habíamos puesto en nuestro mock de `UserList`. Veremos cuál de estos valores contrastantes se devuelve en un momento:

```tsx
const { getByText } = render(<mod.UserList users={users} />); const li = getByText("John Right"); expect(li).toBeInTheDocument(); });
```

Y ahora renderizamos nuestro componente `UserList` simulado y le pasamos la lista simulada de usuarios. Luego intentamos encontrar un elemento `li` utilizando la función `getByText` y utilizando el texto `"John Right"` como parámetro. Y una vez que establecemos el `li`, llamamos a `expect` sobre él y confirmamos que existe en el documento renderizado. Si guarda este archivo nuevamente, debería ejecutarse exitosamente y darle cuatro pruebas aprobadas.

Ahora hemos visto algunas de las formas de realizar simulaciones con Vitest. Pero no hemos investigado la simulación de funciones que se llaman internamente, dentro de los miembros de un módulo. Dado que las funciones se ejecutan dentro del módulo, necesitaremos usar una estrategia diferente para simularlas. Veamos a continuación cómo simular funciones internas utilizando `vi.spyOn`.

Esta vez, me gustaría hacer que este ejemplo sea similar pero un poco más complejo y realista. Así que preparemos la situación antes de comenzar a escribir código. En este ejemplo tendremos dos componentes: `DisplayTodos` y `UserTodos`. `DisplayTodos` contendrá un formulario y un componente `Suspense`. Su propósito principal es cargar los `UserTodos`. El componente `UserTodos` llamará a la función `use` para cargar una Promesa y devolverá una lista desordenada basada en una lista de elementos de tareas pendientes. Tenga en cuenta que para mostrar todas las capacidades de Vitest, nuestro primer intento en esta prueba fallará y luego haremos algunos cambios para que funcione. Veamos el código.

Primero debemos actualizar el archivo `Api.ts`. Agregue este nuevo tipo justo debajo del tipo `Todo`:

```typescript
export type UserTodo = { id: number; userId: number; username: string; title: string; };
```

Hemos creado un nuevo tipo `UserTodo` que es un agregado de un usuario y una tarea. Ahora agregue esta nueva función al final del archivo:

```typescript
export const getUsersTodos = async ( username: string ): Promise<UserTodo[]> => { const users = await getUsers(); const userByUserName = users.find((usr: User) => { return usr.username.toLowerCase() === username; }); if (userByUserName) { const todos = await getTodos(); const usersTodos = todos.filter((todo: Todo) => { return todo.userId === userByUserName.id; }); return usersTodos.map((todo) => ({ id: todo.id, userId: todo.userId, username: userByUserName.username, title: todo.title, })); } return []; };
```

La función `getUsersTodos` agrega un objeto de usuario y todos sus datos de tareas pendientes asociados: primero, la función toma un nombre de usuario como parámetro. Luego usa la función `getUsers` para obtener todos los usuarios y luego hace un `find` en esa lista de usuarios para obtener solo un usuario con un nombre de usuario coincidente. El usuario encontrado se establece en la variable `userByUserName` y si esa variable tiene datos la función pasa al siguiente paso.

El siguiente paso es llamar a `getTodos` y completar la variable `todos`. Luego, la variable `todos` se filtra por el campo `userByUserName.id`. Y finalmente, la lista filtrada `usersTodos` se utiliza para asignar un conjunto de objetos agregados de usuario y tareas y devolverlos.

A continuación, creemos el componente secundario `UserTodos.tsx`. Cree ese archivo y agregue este código:

```tsx
import { use } from "react"; import { UserTodo } from "./Api"; interface UserTodosProps { todosPromise: Promise<UserTodo[]> | null; }
```

Primero, comenzamos creando `UserTodosProps` y, como puede ver, tiene solo una propiedad: `todosPromise`. `todosPromise` se pasará a una función `use` local:

```tsx
const UserTodos = ({ todosPromise }: UserTodosProps) => { const todos=todosPromise&&use(todosPromise);
```

A continuación, creamos nuestro componente `UserTodos` y toma nuestro tipo `UserTodosProps` como parámetro. Una vez que se recibe la prop, verificamos que no sea nula y, si no lo es, pasamos `todosPromise` como parámetro a la función `use`. Una vez que la función `use` regresa, establece la variable `todos` con el resultado de la Promesa, que es de tipo `UserTodo[] | null`. Veamos ahora el JSX devuelto:

```tsx
return ( <> <div>{todos&&todos[0].username}</div> <ul style={{ marginTop: "1rem", listStyleType: "none" }}> {todos?.map((todo: UserTodo) => { return ( <li key={todo.id}> <div>{todo.title}</div> </li> ); })} </ul> </> ); }; export default UserTodos;
```

Aquí estamos devolviendo un `div` y un `ul`. El elemento `div` nos muestra el nombre de usuario del usuario. El elemento `ul` contiene una lista de elementos `li` de tareas pendientes asociados con el usuario actual. Construimos esta lista `ul` haciendo una llamada a `map` en la matriz `todos`. Cada iteración de la función `map` devuelve un elemento `li` que contiene el título de la tarea asociada.

Ahora creemos el archivo `DisplayTodos.tsx`. Cree ese archivo y agregue este código:

```tsx
import { ChangeEvent, MouseEvent, Suspense, useState } from "react"; import UserTodos from "./UserTodos"; import { getUsersTodos } from "./Api"; const DisplayTodos = () => { const [txt, setTxt] = useState(""); const [msg, setMsg] = useState(""); const [todoControl, setTodoControl] = useState<ReturnType<typeof UserTodos>>();
```

Aquí tenemos los comienzos de nuestro componente `DisplayTodos`. Configuramos la variable de estado `txt` para contener la entrada del usuario, el nombre de usuario. La variable de estado `msg` sirve para contener el mensaje de bienvenida que se mostrará a los usuarios. Y `todoControl` contendrá el componente `UserTodos`. La razón por la que la llamada a `useState` que crea `todoControl` parece extraña es porque un componente es solo una función. Por eso se tipa utilizando el tipo de utilidad `ReturnType`.

```tsx
const onChangeTxt = (e: ChangeEvent<HTMLInputElement>) => { setTxt(e.target.value); };
```

Aquí tenemos nuestro controlador de eventos `onChangeTxt` que actualizará la variable de estado `txt` a medida que el usuario escribe en la entrada.

```tsx
const onClickShowMsg = async (e: MouseEvent<HTMLButtonElement>) => { e.preventDefault(); setMsg(`Welcome to React testing, ${txt}`); setTodoControl(<UserTodos todosPromise={getUsersTodos(txt)} />); };
```

Aquí tenemos el controlador de eventos `onClickShowMsg` que activa la configuración de la variable de estado `msg` y el componente `UserTodos`. Observe que al crear el componente `UserTodos`, primero llamamos a la función `getUsersTodos` para que se le pueda pasar una `todosPromise`. Preste atención a esta sección de código, ya que volveremos a ella para corregir nuestra prueba.

```tsx
return ( <form> <div> <label>Enter your username</label> </div> <div> <input data-testid="user-input" value={txt} onChange={onChangeTxt} /> <div> <button data-testid="input-submit" onClick={onClickShowMsg}> Show Message & Data </button> </div> <div> <label data-testid="final-msg">{msg}</label> </div> <Suspense fallback={<div>Loading user's todos ...</div>}> {todoControl} </Suspense> </div> </form> ); }; export default DisplayTodos;
```

Aquí tenemos nuestro JSX, que es bastante fácil de entender: tenemos una entrada para recibir la entrada del nombre de usuario. Tenemos un botón para activar la solicitud. Tenemos la etiqueta que mostrará un mensaje al usuario. Y finalmente tenemos un componente `Suspense` que esperará a nuestro componente secundario `UserTodos` que se establece dentro de la variable de estado `todoControl`.

Ahora actualice el archivo `App.tsx` de esta manera:

```tsx
import "./App.css"; import DisplayTodos from "./DisplayTodos"; function App() { return <DisplayTodos />; } export default App;
```

Hemos importado el componente `DisplayTodos` y lo devolvemos como el JSX del componente `App`. Por ahora, debemos deshabilitar la prueba existente en `App.test.tsx` ya que hemos cambiado el JSX de `App.tsx` para que ya no devuelva el texto que estaba buscando. En lugar de comentar la prueba, puede usar `test.skip` (o `it.skip`) para omitirla temporalmente. Esto le indica al ejecutor de pruebas que ignore la prueba sin eliminar el código, y aparecerá como "omitida" (*skipped*) en los resultados de la prueba, lo que hace que sea fácil recordar volver a visitarla más tarde.

Si guarda y ejecuta esta aplicación, debería ver esto:

> **Figura 7.6** – DisplayTodos

Como puede ver, escribimos `bret` en la entrada, hicimos clic en el botón y obtuvimos la lista de tareas del usuario Bret.

Comencemos ahora a escribir nuestras pruebas. Cree un archivo `DisplayTodos.test.tsx` y agregue este código:

```tsx
import { describe, expect, it, vi } from "vitest"; import * as ApiModule from "./Api"; import { render, screen } from "@testing-library/react"; import userEvent from "@testing-library/user-event"; import DisplayTodos from "./DisplayTodos";
```

Repasemos algunas de las importaciones, ya que esta vez son significativamente diferentes: primero observe cómo la importación del archivo `Api.ts` usa `* as ApiModule`. Esto significa que todas las exportaciones de este módulo se están agregando a `ApiModule` y se usarán a partir de ese objeto importado.

A continuación, observe que nuestra importación de `@testing-library/react` incluye un objeto llamado `screen`. Explicaremos este objeto en breve. Y por último, observe que tenemos una nueva importación llamada `userEvent` del paquete `@testing-library/user-event`. Este paquete es muy útil ya que nos permite simular eventos iniciados por el usuario, como clics en botones.

Ahora creemos nuestra prueba real:

```tsx
describe("Test DisplayTodos", () => { it("spy on getUsersTodos", async () => { const user = userEvent.setup();
```

Primero, envolvimos nuestra prueba dentro de una nueva llamada a `describe` con la etiqueta `"Test DisplayTodos"`. A continuación, tenemos nuestra primera y única prueba `it` con la etiqueta `"spy on getUsersTodos"`. La implementación de esta prueba comienza con la llamada al método `setup` del objeto `userEvent`. Necesitamos hacer esta llamada para que Testing Library pueda inicializar nuestro entorno y hacer que actúe como lo haría un navegador.

```tsx
const spy = vi .spyOn(ApiModule, "getUsersTodos") .mockImplementation(async (username) => { console.log("getUsersTodos spy called"); return [ { id: 1, userId: 1, username, title: "test@test.com", }, ]; });
```

Aquí hemos creado nuestro mock de espionaje real llamado `spy`. La llamada a `vi.spyOn` está haciendo dos cosas principales: primero, crea un mock de espionaje para la función `getUsersTodos` del módulo `Api.ts`. Es un mock de espionaje porque inyectará la implementación simulada y reemplazará la implementación original con nuestro mock. En segundo lugar, nos permite la capacidad de simular y, por lo tanto, cambiar la implementación de nuestra función `getUsersTodos`. Y hacemos uso de esta segunda capacidad pasando una función que devuelve un valor codificado para la matriz de elementos `UserTodo`.

```tsx
render(<DisplayTodos />);
```

A continuación, renderizamos nuestro componente `DisplayTodos`, pero esta vez no desestructuramos ningún miembro de su valor de retorno. La razón de esto es que en esta prueba usaremos la sintaxis alternativa, que es usar el objeto `screen` y llamar a sus métodos de consulta.

```tsx
await user.type(screen.getByTestId("user-input"), "bret"); await user.click(screen.getByText("ShowMessage&Data")); await screen.findByRole("list");
```

Aquí tenemos tres llamadas únicas y, como puede ver, todas usan el objeto `screen` para ejecutar varias consultas para encontrar elementos en nuestra pantalla virtual. Desglosémoslas: podemos ver que las dos primeras llamadas activan la ejecución de eventos. El primer evento es `user.type`. Este método primero encuentra un elemento y luego escribe texto en él. En este caso encontramos el elemento de entrada, denominado `"user-input"`, y escribimos `"bret"` en él. El segundo evento es el evento de clic del ratón, `user.click`. Este método toma un elemento que admite clics, nuestro botón, y hace clic en él.

Ahora observe que nuestra tercera llamada tiene un nombre ligeramente diferente para el parámetro de consulta que el que usamos anteriormente. Nuestras consultas anteriores comenzaban con `get`, pero nuestra tercera consulta comienza con `find`. Las consultas `find` son `async`/`await` y esperarán hasta que aparezca el elemento deseado.

```tsx
expect(spy).toBeCalled();
```

Por último, tenemos nuestra afirmación que asegura que nuestro espía simulado realmente se ejecutó. Y luego terminamos con nuestra última función llamada `spy.mockRestore`, que simplemente restablece los mocks para que este mock no se filtre a otras pruebas:

```tsx
spy.mockRestore(); }); });
```

Ahora guarde este archivo y nuestra prueba debería fallar. ¿Pero por qué? (Tenga en cuenta que si no estuvo siguiendo el código y simplemente usó el código fuente, debería funcionar, ya que el código fuente es la versión final).

Esta pregunta es difícil de responder porque no podemos ver la interfaz de usuario mientras se ejecutan las pruebas. Así que no está claro qué está sucediendo. Obtengamos una imagen más clara habilitando el modo de interfaz de usuario integrado de Vitest. Detenga su ejecutor de pruebas y luego abra su archivo `package.json`. Actualice el script de prueba de esta manera:

```json
"test": "vitest --ui"
```

La bandera `--ui` utiliza el paquete `@vitest/ui`, que Vitest instalará automáticamente en la primera ejecución si aún no está presente, por lo que no es necesario instalarlo manualmente. Ahora ejecute `npm test` nuevamente y debería ver lo siguiente:

> **Figura 7.7** – Solicitud de instalación de la UI de Vitest

Seleccione **y** y se instalará el paquete `@vitest/ui`. Una vez instalado, deberá ejecutar `npm test` nuevamente. Cuando ejecute la prueba nuevamente, nuestra prueba seguirá fallando; sin embargo, también debería ver una nueva ventana del navegador que se ve así:

> **Figura 7.8** – UI de Vitest

Observe en la columna de la izquierda que tenemos algunos errores. Haga clic en el enlace `"spy on getUsersTodos"` y debería ver una visualización de nuestro React DOM como esta (es posible que deba desplazarse un poco hacia abajo):

> **Figura 7.9** – Error en la UI de Vitest

Recordará que cuando ejecutamos nuestra aplicación vimos una lista de elementos que mostraban tanto un mensaje de bienvenida para Bret como un texto de lorem ipsum. Claramente, esto falta en el HTML resultante. Por lo tanto, la prueba falla en la línea `screen.findByRole("list")`, ya que esta función está buscando una lista desordenada.

Solucionar este problema es bastante sencillo: recordará del Capítulo 5 que los componentes relacionados con Suspense que están asociados con el estado requieren el uso de un Action Hook.

Hagámoslo ahora: abra el archivo `DisplayTodos.tsx` y agregue `useTransition` a la importación de React. A continuación, agregue esto justo debajo del último `useState`:

```tsx
const [_isPending, startTransition] = useTransition();
```

Luego, en el controlador de eventos `onClickShowMsg`, actualice la llamada a `setTodoControl` de esta manera:

```tsx
startTransition(async () => { setTodoControl( <UserTodos todosPromise={getUsersTodos(txt)} /> ); });
```

Como puede ver, nuestro configurador de estado ahora se ejecuta dentro de una acción `startTransition`. Si guarda y ejecuta, la prueba debería funcionar.

Esto completa nuestra sección sobre mocking. Como ha visto, Vitest y Testing Library proporcionan una gran cantidad de funciones sofisticadas para pruebas y simulaciones. Fue una sección bastante compleja. Si le resulta difícil, le recomiendo revisar los ejemplos nuevamente y probar diferentes permutaciones de las pruebas, ya que le ayudará a mejorar su comprensión.

---

### Sección 4: Depurador de Chrome (Chrome Debugger)

El navegador Chrome proporciona herramientas de desarrollo integradas, conocidas como **Chrome DevTools**, para el desarrollo y la depuración web. Estas incluyen la capacidad de inspeccionar todo el HTML y CSS de una página, ver mensajes de registro de la consola, establecer puntos de interrupción (*breakpoints*) en el código en ejecución y monitorear las llamadas de red realizadas por el navegador. Más allá de estas características principales, DevTools también ofrece:

- Un panel de **Rendimiento** (*Performance*) para perfilar cuellos de botella en tiempo de ejecución, como renderizados lentos y problemas de diseño.
- Una pestaña de **Lighthouse** para auditorías automatizadas que cubren rendimiento, accesibilidad y mejores prácticas de SEO.
- Un **Modo de Dispositivo** (*Device Mode*) para simular ventanas gráficas móviles e interacciones táctiles.
- Un panel de **Aplicación** (*Application*) para inspeccionar cookies, almacenamiento local y service workers.
- Herramientas de creación de perfiles de memoria para rastrear fugas de memoria.

Incluso sin ningún complemento, es bastante extenso. Para muchos desarrolladores frontend, Chrome DevTools es la herramienta principal para solucionar problemas en sus aplicaciones.

En esta sección, nos centraremos en las pestañas más relevantes para el desarrollo diario de React. Exploremos estas herramientas usando nuestro proyecto actual y aprendamos algunos de los conceptos básicos:

1. Si ha apagado la última versión de nuestro proyecto Vitest, iníciela nuevamente ejecutando `npm run dev`. Una vez en la página, abra su depurador de Chrome presionando la tecla **F12** o yendo a **Configuración de Chrome | Más herramientas | Herramientas para desarrolladores**. En el depurador, que probablemente se mostrará en la parte inferior de la pantalla de Chrome, debería ver la pestaña **Elements** de esta manera:

> **Figura 7.10** – Pestaña Elements de Chrome Debugger

La pestaña Elements es una de las muchas pestañas que forman una fila en la parte superior de la pantalla del depurador. Como puede ver en el contenido HTML, tenemos nuestra etiqueta raíz original `div` donde reside nuestra aplicación. Y en esta captura de pantalla, podemos ver el último estado de nuestra aplicación donde realizamos nuestra llamada a la API web para obtener tareas para el usuario Bret. Además de lo que es visible aquí, si hace clic derecho en cualquier elemento HTML, verá un menú que le permite agregar o modificar esa etiqueta. Esta es una forma conveniente de experimentar rápidamente con cambios de HTML. También puede hacer esto para los estilos moviendo el mouse hacia la derecha, debajo de la pestaña **Styles**, y seleccionando o agregando cualquier estilo. Cubriremos el estilo CSS en los próximos capítulos.

Antes de continuar con la siguiente pestaña, actualicemos ligeramente nuestro archivo `UserTodos.tsx` agregando un registro de consola a la función `map` de esta manera:

```tsx
return ( <> <div>{todos&&todos[0].username}</div> <ul style={{ marginTop: "1rem", listStyleType: "none" }}> {todos?.map((todo: UserTodo) => { console.log("todo:", todo); return ( <li key={todo.id}> <div>{todo.title}</div> </li> ); })} </ul> </> );
```

Como sabe por otros capítulos, agregar un registro de consola imprime información en el depurador. Debería ver esto en la pestaña **Console** (Nota: algunas versiones de Chrome solo pueden mostrar un Objeto en el que debe hacer clic para mostrar sus datos):

> **Figura 7.11** – Pestaña Console de Chrome Debugger

Aquí hemos agregado las iteraciones individuales de la función `map` y estamos mostrando cada objeto `UserTodo`. Esto nos permite verificar que estamos obteniendo los valores que esperamos en nuestro código.

Con Chrome Debugger es posible detenerse en el código en ejecución. Abra la pestaña **Sources** y luego haga clic en la subpestaña **Page**. Luego, en el menú de la izquierda, busque y haga clic en el archivo `UserTodos.tsx`. Dentro de ese archivo, busque el componente `UserTodos` y haga clic en el número junto a la declaración de retorno, que debería ser 11. Al hacer clic en ese número de línea, se debería crear un punto de interrupción (*breakpoint*), que debería ser azul. Si vuelve a ejecutar el código haciendo clic en el botón 'Show Message & Data', debería ver esta pantalla:

> **Figura 7.12** – Pestaña Sources de Chrome Debugger

La ejecución se ha pausado justo en nuestro punto de interrupción, marcado por el resaltado en la línea 11. Si pasa el cursor sobre las variables, podrá ver sus valores actuales, incluso cuando contienen objetos como otros componentes. Esta es una característica útil para depurar problemas en el código.

En este punto quizás se pregunte cómo estamos viendo el código TypeScript mientras el proyecto se está ejecutando. Esto está habilitado por algo llamado **Source Maps** (mapas de origen). Los Source Maps son archivos que mapean o vinculan el código fuente con el código de tiempo de ejecución minificado. Se crean y envían al navegador durante el tiempo de desarrollo y permiten la capacidad de detenerse y ver los valores de las variables durante el tiempo de ejecución.

Antes de continuar, elimine el punto de interrupción haciendo clic en él nuevamente. Luego reanude la ejecución moviendo el mouse cerca de la parte superior de la página y haciendo clic en el botón de reproducción azul junto al texto *"Paused in debugger"*.

Pasemos ahora a la pestaña **Network**. Esta pestaña muestra todas las conexiones de red realizadas por nuestro navegador. Esto incluye no solo llamadas para recursos de red como datos, sino que puede incluir llamadas para obtener imágenes o archivos estáticos como archivos HTML. Si abrimos esta pestaña y luego hacemos nuestra llamada para obtener tareas para el usuario Bret, deberíamos ver esto:

> **Figura 7.13** – Pestaña Network de Chrome Debugger

Chrome DevTools puede ser una herramienta útil para solucionar problemas en nuestras aplicaciones web. Solo cubrimos las pestañas más utilizadas aquí, pero como mencionamos anteriormente, DevTools también ofrece perfiles de rendimiento, auditorías de accesibilidad, emulación de dispositivos y más. A medida que se familiarice más con estas capacidades, podrá aprovecharlas mejor. Usaremos DevTools a medida que desarrollemos nuestro proyecto principal.

Vale la pena señalar que Chrome no es el único navegador con herramientas de desarrollo: **Firefox DevTools** ofrece un conjunto muy similar de paneles y es particularmente fuerte en áreas como la inspección de CSS Grid y la evaluación de accesibilidad. El **Inspector Web de Safari** proporciona una funcionalidad principal equivalente y es esencial al depurar en macOS e iOS, ya que es la única forma de inspeccionar páginas que se ejecutan en dispositivos Apple. **Edge**, al estar basado en Chromium, comparte casi las mismas DevTools que Chrome. Las habilidades que aprende en las herramientas de desarrollo de un navegador se transfieren directamente a los demás, por lo que debería sentirse cómodo depurando en cualquier navegador que utilicen sus usuarios.

---

### Sección: Resumen

En este capítulo, cubrimos las herramientas y técnicas esenciales para probar aplicaciones React. Comenzamos con **Vitest**, un ejecutor de pruebas moderno que comparte la mayor parte de su API con Jest y al mismo tiempo ofrece una ejecución más rápida y una integración perfecta con Vite. Aprendimos cómo estructurar pruebas en suites, configurar el estado compartido con funciones de ciclo de vida y escribir afirmaciones utilizando una variedad de matchers.

Luego presentamos **React Testing Library**, que fomenta las pruebas desde la perspectiva del usuario. Verificamos que nuestros componentes produzcan el resultado esperado en un entorno de navegador simulado impulsado por `jsdom`, utilizando consultas que buscan por contenido de texto, ID de prueba y roles.

La sección más grande del capítulo se centró en el **mocking**. Exploramos `vi.fn` para funciones simuladas independientes, `vi.mock` para reemplazar módulos completos y `vi.spyOn` para interceptar llamadas internas. Estas tres estrategias nos permiten aislar el código bajo prueba y verificar el comportamiento sin depender de llamadas de red reales o servicios externos.

Finalmente, recorrimos el **Depurador de Chrome**, aprendiendo cómo inspeccionar HTML renderizado, leer la salida de la consola, establecer puntos de interrupción en la ejecución de TypeScript a través de Source Maps y monitorear solicitudes de red.

Las pruebas son una parte fundamental de la creación de aplicaciones con calidad de producción. Los patrones que aprendimos aquí se aplicarán ampliamente a medida que construyamos nuestro proyecto principal. En el próximo capítulo, pasaremos al lado del servidor y aprenderemos sobre **Node.js**, comprendiendo cómo nos permite crear servicios web de alto rendimiento y por qué es más que un simple framework de servidor.
