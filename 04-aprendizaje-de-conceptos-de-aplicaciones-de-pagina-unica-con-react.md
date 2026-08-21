# Parte 2: Desarrollo Frontend con React

## Capítulo 4: Aprendizaje de conceptos de aplicaciones de página única con React

### Sección: Introducción

En este capítulo, aprenderemos sobre las **Aplicaciones de Página Única** (*Single Page Applications* o **SPAs**). También revisaremos los métodos anteriores de creación de aplicaciones web y por qué se crearon las aplicaciones de estilo SPA. Luego aprenderemos cómo React puede ayudarnos a construir este estilo de aplicación de una manera eficiente y de alto rendimiento.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Comprensión del modelo clásico renderizado en el servidor
- Comprensión de los beneficios y atributos de las SPA
- Comprensión de cómo React ayuda a construir SPA

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code**. Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap4`.

Para este capítulo, configuraremos nuestro proyecto después de presentar React.

---

### Sección 1: Comprensión del modelo clásico renderizado en el servidor

En esta sección, investigaremos las razones de la creación de la programación de estilo SPA revisando los métodos originales para diseñar y escribir páginas web. Tener este conocimiento nos ayudará a comprender el motivo del cambio hacia las SPA.

Inicialmente, la web eran solo páginas HTML estáticas creadas para compartir documentos entre científicos. Cuando ingresaba una URL en su navegador, recibía de vuelta un solo documento, un archivo real del servidor.

A medida que los sitios web se volvieron más sofisticados, muchos desarrolladores web querían tener un mejor control sobre sus documentos web. Querían generar dinámicamente el diseño y el contenido de las páginas web en el servidor. Esto dio lugar a la creación de la **Interfaz de Puerta de Enlace Común** (*Common Gateway Interface* o **CGI**). CGI habilitó las primeras formas de **Renderizado del Lado del Servidor** (*Server-Side Rendering* o **SSR**), una técnica de renderizado donde las solicitudes de los navegadores se procesan dinámicamente en el servidor y se envía un archivo HTML completo de vuelta al navegador.

Sin embargo, ya sea que el sitio web utilizara una página HTML estática o renderizara sus páginas en un servidor, el énfasis estaba en enviar a los navegadores un archivo HTML completo. El modelo basado en páginas siguió siendo el mismo.

Esta fue también la era en la que los navegadores comenzaron a competir por los usuarios, y Netscape, uno de los principales fabricantes de navegadores, creía que la web necesitaba un lenguaje de scripting para hacer que el contenido de la página fuera más dinámico e interactivo en el lado del cliente. Crearon JavaScript exactamente para este propósito. CSS y JavaScript juntos ayudaron a que la web se viera mejor y se sintiera más dinámica, pero no cambiaron el modelo fundamental centrado en páginas: cada cambio de contenido significativo todavía requería una recarga completa de la página.

Este modelo basado en páginas es diferente de las aplicaciones nativas, ya sea en computadoras de escritorio o dispositivos móviles. En el modelo nativo, toda la aplicación se descarga e instala en el dispositivo del usuario. Cuando el usuario abre la aplicación, está lista para usarse en su totalidad. Cualquier control que deba dibujarse en la pantalla se realiza a partir del código que ya está allí, y no se necesitan llamadas adicionales a un servidor backend (aparte de las llamadas para enviar u obtener datos). Esto hace que las aplicaciones se sientan notablemente más receptivas y rápidas que las aplicaciones web clásicas.

Este es el estilo de desarrollo de aplicaciones que aprenderemos en este libro. Construiremos aplicaciones web que se sientan como aplicaciones nativas.

En esta sección, revisamos cómo se construían tradicionalmente los sitios web. El enfoque estaba en generar y servir archivos de documentos HTML individuales llamados páginas. Vimos cómo existen limitaciones con este estilo de programación, especialmente en comparación con las aplicaciones nativas, y que las aplicaciones de estilo SPA son un intento de abordar esas limitaciones y hacer que las aplicaciones web se sientan como aplicaciones nativas. En la siguiente sección, verá qué son las aplicaciones SPA y cómo pueden mejorar el modelo centrado en páginas de la web clásica.

---

### Sección 2: Comprensión de los beneficios y atributos de las SPA

En esta sección, aprenderemos cuáles son los beneficios y atributos de las SPA. Al aprender sobre estos atributos, nos ayudarán a comprender algunas de las decisiones arquitectónicas que se tomaron durante la creación de React.

Como se mencionó anteriormente, la razón por la que creamos aplicaciones de estilo SPA es para hacer que nuestras aplicaciones web se vean y se sientan más como aplicaciones nativas. Las aplicaciones web de estilo clásico pueden parecer lentas ya que cualquier cambio en la página requiere una llamada al servidor para obtener una nueva pantalla. Sin embargo, las aplicaciones de estilo SPA redibujan partes de la pantalla de inmediato sin esperar a que regrese un nuevo archivo del servidor. Por lo tanto, en lo que respecta al usuario, una aplicación SPA se comporta como una aplicación nativa.

Construir SPAs puede ser complejo, con muchos componentes y bibliotecas que deben usarse, aunque las herramientas modernas han reducido significativamente esta sobrecarga. Sin embargo, ya sea que usemos Angular, Vue, React o algún otro framework, existen ciertas características y requisitos que siempre serán comunes.

Comprendamos algunos de estos requisitos:

- **Página HTML única**: Como sugiere el nombre, toda la aplicación vive en una sola página HTML. A diferencia de las aplicaciones HTML estándar, que utilizan páginas separadas para mostrar diferentes pantallas, la primera página es la única página que se carga en una aplicación SPA.
- **Renderizado del lado del cliente** (*Client-Side Rendering*): El único archivo HTML que se descarga está casi totalmente vacío de contenido y se utiliza JavaScript para renderizar la pantalla dinámicamente en el navegador del usuario. Tenga en cuenta que los frameworks modernos como Next.js y React Router (anteriormente Remix) difuminan esta línea al combinar el renderizado del lado del cliente con el renderizado del lado del servidor para la carga inicial de la página.
- **Recursos precargados** (*Preloaded Assets*): Los scripts y otros recursos necesarios para ejecutar la aplicación se descargan normalmente al recuperar el archivo HTML principal, aunque las SPA modernas a menudo utilizan división de código (*code splitting*) y carga diferida (*lazy loading*) para posponer la carga de fragmentos no críticos hasta que sean necesarios.
- **Enrutamiento virtual** (*Virtual Routing*): El enrutamiento de URL se maneja de manera diferente para las SPA. Las SPA utilizan enrutamiento virtual. El enrutamiento virtual es una técnica que hace que parezca que se están realizando llamadas de URL del lado del servidor, pero todo el "enrutamiento" ocurre en el navegador del cliente. No se realizan llamadas al servidor para la navegación de páginas y, en su lugar, se utilizan rutas de URL para separar lógicamente una aplicación en diferentes pantallas. Por ejemplo, en el enrutamiento tradicional, cuando un usuario escribe una URL en su navegador, debe presionar Enter para que el envío se devuelva al servidor. Sin embargo, en el caso del enrutamiento virtual, la ruta del servidor indicada por la URL no existe y, por lo tanto, nunca se activa el reenvío (*postback*). En su lugar, la aplicación utiliza la URL como un contenedor lógico para secciones de la aplicación y para activar comportamientos cuando se cargan ciertas URL. Veremos ejemplos de esta técnica en capítulos futuros.

En esta sección, hemos aprendido sobre los atributos que componen una SPA. Cubrimos las diferentes técnicas utilizadas para trabajar en un entorno donde solo hay un único archivo disponible para toda la aplicación. En la siguiente sección, profundizaremos en los detalles sobre cómo React habilita las SPA y las decisiones que tomó el equipo de React para crear este estilo de aplicación.

---

### Sección 3: Comprensión de cómo React ayuda a construir SPAs

En esta sección, aprenderemos sobre React a un alto nivel. Esta comprensión nos ayudará a construir mejores aplicaciones basadas en React.

Una aplicación web comienza con un archivo HTML, que es un documento basado en texto. El navegador analiza este archivo y crea un árbol lógico llamado **Modelo de Objetos del Documento** (*Document Object Model* o **DOM**). Este árbol representa todos los elementos HTML del archivo, su orden y su ubicación en la estructura. Todos los sitios web tienen una estructura DOM en sus páginas, ya sea que utilicen el estilo SPA o no. Sin embargo, React aprovecha el DOM de formas únicas para ayudar a crear aplicaciones.

En su núcleo, React se basa en algunas ideas clave:

- **Componentes**: Una aplicación de React está compuesta por componentes: piezas de interfaz de usuario reutilizables y autónomas. Los componentes pueden ser tan pequeños como un botón o tan grandes como una página completa, y se componen juntos para construir la aplicación.
- **Renderizado declarativo**: En lugar de decirle imperativamente al navegador cómo actualizar el DOM paso a paso (como con JavaScript puro o jQuery), declara cómo debería verse la interfaz de usuario para un estado determinado, y React se encarga de hacer que el DOM real coincida con esa descripción. Esta es una de las características definitorias de React.
- **DOM virtual y reconciliación**: React mantiene su propia representación en memoria de la interfaz de usuario, históricamente llamada **DOM virtual** (la implementación interna moderna se llama árbol *fiber*, pero el concepto es el mismo). Cuando el estado cambia, React construye un nuevo DOM virtual, lo compara con el anterior y aplica solo los cambios necesarios al DOM real del navegador. La comparación (*diffing*) ocurre completamente entre los dos árboles internos de React, no contra el DOM del navegador. Esta comparación se conoce como la **fase de renderizado** (*render phase*), y la actualización real del DOM es la **fase de confirmación** (*commit phase*). Un error común es pensar que el DOM virtual hace que React sea más rápido que la manipulación directa del DOM; en términos de rendimiento bruto, a menudo es ligeramente más lento. Su verdadero valor radica en habilitar un modelo de programación declarativo y abstraer el destino de renderizado (que es la forma en que React también puede impulsar interfaces de usuario que no son de navegador, como React Native).
- **Estado y props**: Los componentes pueden mantener su propio estado local (datos que pueden cambiar con el tiempo) y recibir *props* (datos transmitidos desde un componente padre). Cuando el estado o las *props* cambian, React vuelve a renderizar los componentes afectados y ejecuta la reconciliación para actualizar el DOM según sea necesario. Tenga en cuenta que "volver a renderizar" aquí significa que React llama a la función del componente nuevamente para producir un nuevo DOM virtual; no significa necesariamente que se reescriba el DOM real.

Históricamente, React se introdujo alrededor de 2013 principalmente como una biblioteca de DOM virtual centrada en el renderizado del lado del cliente, y los primeros materiales de aprendizaje a menudo describían que React solo tenía dos conceptos principales: un DOM virtual y el estado de los componentes. Desde entonces, React ha evolucionado significativamente. El React moderno (versión 18 y posteriores) también incluye renderizado concurrente (*concurrent rendering*, que permite a React pausar y reanudar el trabajo para mantener la aplicación receptiva), Suspense (para manejar datos asíncronos y carga de código de manera declarativa) y, más recientemente, Componentes de Servidor (*Server Components*) y Acciones de Servidor (*Server Actions*, que difuminan la línea entre el renderizado del lado del cliente y del lado del servidor). Es útil saber que el ecosistema de React ahora cubre mucho más que solo el modelo original de DOM virtual.

Para hacer que estos conceptos sean más concretos, veremos un ejemplo de una aplicación simple de React. Pero antes de hacer eso, revisemos de qué está "hecho" un proyecto de React.

---

#### Atributos de una aplicación React

En esencia, una aplicación React moderna necesitará algunas funciones básicas para funcionar. Necesitaremos npm (o alternativas como pnpm y yarn) para ayudarnos a administrar las dependencias de la aplicación. Como ha visto en nuestros ejercicios anteriores, npm es tanto un administrador de paquetes (una herramienta CLI) como el registro predeterminado para paquetes de JavaScript, lo que nos permite descargar dependencias y usarlas en nuestra aplicación. También necesitaremos una herramienta para hacer lo que se llama empaquetado (*bundling*). Un sistema de empaquetado es un servicio que agrega todos nuestros archivos de script y recursos, como archivos `.js` y `.css`, y los reduce a un conjunto mucho más pequeño de archivos. Este proceso se conoce como **minificación** y elimina los espacios en blanco y otro contenido innecesario de nuestros scripts para que los archivos que se descargan sean lo más pequeños posible.

Para obtener todas estas funciones en un solo sistema, podemos utilizar **Vite**. Vite nos ofrece un sistema de compilación completo que incluye el sistema de empaquetado, compatibilidad con npm y un servidor web integrado para fines de desarrollo. Usemos esta herramienta para crear nuestra primera aplicación:

1. Abra VSCode y en su terminal o línea de comandos, vaya a la carpeta `FullStackTypeScript/Chap4` y ejecute el siguiente comando:

```bash
npm create vite@latest
```

Una vez que ejecute este comando, es posible que se le solicite que instale una versión específica de Vite. Responda sí a esa solicitud. Llamaremos a nuestro proyecto `try-react`. Nuestro framework seleccionado será **React**, y la variante será **TypeScript + SWC** (SWC es un transpilador rápido basado en Rust que se utiliza aquí en lugar de Babel). Tenga en cuenta que a partir de Vite 8 (marzo de 2026), Vite ahora utiliza **Rolldown**, un empaquetador basado en Rust, de forma predeterminada, reemplazando la arquitectura anterior de esbuild + Rollup; la variante TypeScript + SWC que seleccione aquí controla la capa del transpilador, que es independiente del empaquetador. Una vez completado, debería ver algo como esto:

> **Figura 4.1** – La creación de nuestro proyecto Vite

Una vez que se complete este comando, creará una carpeta `try-react` dentro de la carpeta `Chap4`. En la terminal, haga `cd` en la carpeta `try-react` y ejecute el siguiente comando para instalar todas las dependencias enumeradas dentro del archivo `package.json`:

```bash
npm install
```

Vite comprende sus comandos de configuración y agrega las dependencias necesarias para compilar aplicaciones que usan esas configuraciones. En este punto tiene dos opciones. Para el desarrollo normal, ejecutaría `npm run dev`, que inicia el servidor de desarrollo de Vite con recarga en caliente (*hot reloading*); esto es lo que usará la mayor parte del tiempo mientras trabaja en la aplicación. Para producir los archivos optimizados finales para implementar, ejecutaría `npm run build`, que crea una compilación de producción y la coloca en una carpeta llamada `dist`. Como queremos inspeccionar la estructura del proyecto generado aquí, ejecutemos la compilación una vez:

```bash
npm run build
```

Una vez completada la compilación, debería ver la mayor parte de la siguiente estructura de carpetas en VSCode:

> **Figura 4.2** – try-react

Echemos un vistazo a lo que nos brinda Vite, comenzando desde arriba:

- **dist**: La carpeta `dist` es el destino de todos nuestros archivos de producción finales empaquetados y minificados. Se han reducido mediante técnicas como la minificación, la eliminación de código muerto (*tree shaking*) y la división de código para que sean lo más pequeños y eficientes posible, y también se ha eliminado la información de depuración.
- **node_modules**: A continuación, tenemos la carpeta `node_modules`, que contiene todas nuestras dependencias que descargamos del repositorio npm.
- **public**: Luego, tenemos la carpeta `public`, que es una carpeta para recursos estáticos necesarios para ejecutar nuestra aplicación.
- **src**: A continuación, tenemos lo que es la carpeta más importante, llamada `src`. Como sugiere el nombre abreviado, esta es la carpeta que contiene todos nuestros scripts de origen. Cualquier archivo con una extensión `.tsx` indica un componente de React. Los archivos `.ts` son archivos TypeScript normales. Finalmente, los archivos `.css` tienen nuestros atributos de estilo. Los archivos `.d.ts` son archivos que contienen información de tipado de TypeScript que el compilador utiliza para determinar las comprobaciones de tipo estático que debe realizar.
- **package.json**: El `package.json` sirve para configurar nuestro proyecto y declarar nuestras dependencias, así como para almacenar configuraciones para nuestros scripts de compilación, prueba y ejecución. El archivo `package-lock.json` registra las versiones resueltas exactas de cada dependencia instalada para garantizar instalaciones reproducibles en diferentes entornos.
- **tsconfig.json**: Por último, tenemos nuestro archivo `tsconfig.json`, que analizamos en el Capítulo 2, *Explorando TypeScript*. En Vite también tenemos dos archivos adicionales: `tsconfig.app.json` y `tsconfig.node.json`. El primero contiene los ajustes de compilación para el código de nuestra aplicación que se ejecuta en el navegador, mientras que el segundo contiene los ajustes para los propios archivos de configuración de Vite (como `vite.config.ts`) que se ejecutan en Node.js. Tenga en cuenta que a medida que Vite se sigue actualizando, algunos de estos archivos pueden cambiar. Sin embargo, esta lista sigue siendo actualmente una buena guía general sobre qué archivos esperar en un proyecto de Vite.

Ahora que hemos hecho este inventario rápido de nuestro proyecto, veamos el contenido de algunos de nuestros archivos. Comenzaremos con el archivo `package.json` y veremos algunas de las secciones más importantes:

- **dependencies**: La sección `dependencies` contiene los paquetes que nuestra aplicación utilizará para ciertas funciones. Estas dependencias incluyen paquetes como React, Redux y React Router.
- **devDependencies**: Hay otra sección de dependencias, `devDependencies`, que almacena dependencias en tiempo de desarrollo, que no están incluidas en la compilación final. Una vez que comencemos a construir en serio, verá muchas dependencias con el prefijo `@types`. Estas dependencias contienen los archivos de definición de TypeScript. Los archivos de definición de TypeScript almacenan información de tipado estático para paquetes de dependencias que están escritos en TypeScript. En otras palabras, estos archivos le dicen al compilador de TypeScript la forma de los tipos que utiliza un framework para que se puedan realizar anotaciones y comprobaciones de tipos.
- **scripts**: La sección `scripts` sirve para almacenar scripts que administran la aplicación. Por ejemplo, el script `dev` se utiliza para iniciar nuestra aplicación mediante un servidor de desarrollo. También podemos agregar nuestros propios scripts, como haremos más adelante.

Ahora, además de todos los elementos mencionados, también puede ver dentro de la sección de dependencias que **React 19** ya se ha instalado. Esta es otra ventaja de utilizar un sistema de compilación como Vite: muchas dependencias principales como React y TypeScript estarán preinstaladas como parte del proyecto.

Veamos algunos de los archivos de código. Abra el archivo `main.tsx` de la carpeta `src` y verá lo siguiente:

```tsx
import { StrictMode } from 'react' import { createRoot } from 'react-dom/client' import './index.css' import App from './App.tsx' createRoot(document.getElementById('root')!).render( <StrictMode> <App /> </StrictMode>, )
```

Comenzamos con el archivo `main.tsx` porque este es el punto de entrada de React para la aplicación. Es donde React inicializa su proceso de compilación en tiempo de ejecución. Ahora, si comenzamos desde arriba, podemos ver que se está utilizando la sintaxis del módulo ES6 para importar dependencias. Se están importando React y módulos relacionados, incluido el módulo principal `App`, que exploraremos en breve. Después de las importaciones, podemos ver que la función `createRoot` obtiene y establece nuestro elemento raíz que tiene un id HTML de `"root"`. Una vez que se establece el elemento, renderiza nuestros componentes de React comenzando con el componente base llamado `App`. Este componente `App` será el primer componente funcional real de React, y todos los demás componentes de la aplicación estarán contenidos aquí. Además, como puede ver, el componente `App` está envuelto con un componente llamado `StrictMode`. Este componente es simplemente una ayuda para el desarrollo. Al compilar en modo de producción, no tiene ningún efecto y no afecta el rendimiento. Sin embargo, en el modo de desarrollo, proporciona información adicional sobre posibles problemas en nuestro código, por ejemplo, el uso de API obsoletas o errores en nuestro código.

A continuación, echemos un vistazo al archivo `App.tsx`:

```tsx
import { useState } from 'react' import reactLogo from './assets/react.svg' import viteLogo from '/vite.svg' import './App.css' function App() { const [count, setCount] = useState(0) return ( <> <div> <a href="https://vitejs.dev" target="_blank"> <img src={viteLogo} className="logo" alt="Vite logo" /> </a> <a href="https://react.dev" target="_blank"> <img src={reactLogo} className="logo react" alt="React logo" /> </a> </div> <h1>Vite + React</h1> <div className="card"> <button onClick={() => setCount((count) => count + 1)}> count is {count} </button> <p> Edit <code>src/App.tsx</code> and save to test HMR </p> </div> <p className="read-the-docs"> Click on the Vite and React logos to learn more </p> </> ) } export default App
```

Tenga en cuenta que la sintaxis JSX, en la declaración `return`, no es en realidad HTML. Es una sintaxis personalizada de JavaScript creada por el equipo de React. React eventualmente convierte esta sintaxis en JavaScript puro. Su objetivo es que sea más fácil y rápido de programar que utilizar JavaScript en línea.

Además, tenga en cuenta que en cualquier momento en que los atributos HTML entren en conflicto con las palabras clave de JavaScript, React utiliza otro nombre. Por ejemplo, `class` es una palabra clave reservada en JavaScript. Por lo tanto, React utiliza `className` en su lugar para representar el atributo de clase.

Aunque el archivo `main.tsx` es el punto de partida para React, los componentes reales que construiremos residen en el archivo `App.tsx`. Por lo tanto, este es un archivo muy importante para nosotros.

Analicemos algunos elementos en este código:

- **Dependencias de npm**: Estamos importando React desde la dependencia npm de React. Si mira dentro de la carpeta `node_modules`, encontrará una subcarpeta llamada `react`, y esa carpeta es a lo que se refiere esta instrucción de importación. Cualquier importación de código que no hayamos creado nosotros mismos estará en la carpeta `node_modules`.
- **Importaciones de archivos**: Como puede ver, importamos algunos archivos de logotipos. Por ejemplo, la importación de `reactLogo`. Los recursos de imagen se importan en una variable de JavaScript, en este caso, la variable `reactLogo`. Además, dado que este no es un módulo npm, requiere una referencia de punto (ruta relativa) en la ruta `from`. Los módulos npm no requieren una ruta relativa porque el sistema sabe en qué carpeta comenzar a buscar, es decir, `node_modules`. Después de eso tenemos otro logo, `viteLogo`, que funciona de la misma manera.
- **Estilos CSS**: A continuación, importamos `App.css`. Este archivo es el archivo de estilos y, por lo tanto, no tiene una variable de JavaScript asociada. Y como no es un paquete npm, también requiere una ruta relativa en `from`.
- **Componente App**: El componente `App` es un **Componente Funcional** (*Functional Component*), lo que significa que es un componente de interfaz de usuario de React construido mediante el uso de una función. Aprenderemos más sobre componentes funcionales en el Capítulo 5. El componente `App` es el componente padre raíz para toda la aplicación. La instrucción `return` es el contenido renderizado y utiliza JSX.
- **Llaves en los atributos JSX**: Las llaves dentro de los atributos JSX indican que se está pasando código, no cadenas. Por ejemplo, el atributo `src` de la primera etiqueta `img` toma una variable de JavaScript, `viteLogo`, como su valor. Para pasar cadenas a los atributos, utilice comillas.

Iniciemos nuestra aplicación en modo de desarrollo para ver cómo se ve esta pantalla básica. Ejecute el siguiente comando:

```bash
npm run dev
```

Una vez que ejecute el comando, debería ver lo siguiente en su terminal:

> **Figura 4.3** – Ejecutar dev

Presione Control y haga clic, o copie y pegue la URL proporcionada para abrir la página del navegador. Una vez abierta, debería ver esto:

> **Figura 4.4** – Inicio de la aplicación

Como puede ver, se muestran el texto y los logotipos de nuestro archivo `App.tsx`. Observe que no tuvimos que configurar nuestro propio servidor web. Vite nos proporcionó esa capacidad. Además, una vez que comencemos a codificar, podemos dejar este servidor en ejecución y, cuando guardemos cualquier archivo de script, la página se actualizará automáticamente, lo que nos permitirá ver nuestros cambios en tiempo real.

Para familiarizarse mejor con la creación de componentes en React, así como con el funcionamiento del enrutamiento de React, creemos nuestro primer componente simple:

1. Cree un nuevo archivo en la carpeta `src` llamado `Home.tsx` y agregue el siguiente código:

```tsx
import { FC } from "react"; const Home: FC = () => { return <div>Hello World! Home</div>; }; export default Home;
```

Ahora, como puede ver, estamos creando un componente llamado `Home` que devuelve una etiqueta `div` con las palabras `Hello World! Home`. También debe notar que estamos utilizando la declaración `FC` (*Functional Component*) para tipar nuestro componente. Los componentes funcionales son la única forma de crear componentes cuando se utilizan React Hooks, a diferencia del estilo de clases más antiguo.

2. Ahora, para que nuestro componente se muestre en la pantalla, debemos agregarlo a nuestro archivo `App.tsx`. Reemplace el código de ese archivo así:

```tsx
import "./App.css"; import Home from "./Home"; function App() { return <Home />; } export default App;
```

Como puede ver, hemos eliminado muchas de las líneas que ya no usamos. Comencemos a revisar este código cerca de la parte superior. Primero, agregamos la importación para nuestra exportación de componente predeterminada llamada `Home`. Observe cómo debemos indicar la carpeta actual usando `"./Home"` cuando hacemos la importación. Después de eso, observe que nuestro componente `App` ahora solo devuelve un único elemento de componente sin las etiquetas envolventes `<></>` (esta sintaxis se llama un **Fragmento de React** o *React Fragment*). Las etiquetas envolventes se pueden hacer de diferentes elementos como `div`, pero solo son necesarias cuando tiene más de un elemento raíz para devolver de su componente.

Esta fue solo una breve introducción al desarrollo de React. En el Capítulo 5, *Desarrollo de React con Hooks*, profundizaremos en los componentes funcionales y los Hooks. En esta sección, aprendimos cómo configurar un proyecto básico utilizando Vite y aprendimos sobre los conceptos básicos del ciclo de vida de React.

---

### Sección: Resumen

En este capítulo, rastreamos la evolución del desarrollo web desde páginas HTML estáticas y aplicaciones renderizadas en el servidor hasta las aplicaciones modernas de página única (*Single Page Applications*). Vimos por qué el modelo basado en páginas de la web clásica parecía lento en comparación con las aplicaciones nativas, y cómo las SPA abordan esto renderizando y enrutando en el lado del cliente, utilizando un solo archivo HTML como punto de entrada. Luego presentamos React, una de las bibliotecas más utilizadas para crear SPAs, y examinamos sus ideas centrales: componentes, renderizado declarativo, el DOM virtual y el proceso de reconciliación, y cómo el estado y las props impulsan las actualizaciones de la interfaz de usuario. También configuramos un proyecto de React real utilizando Vite y recorrimos su estructura generada para comprender de qué está hecha una aplicación de React moderna.

En el próximo capítulo, nos basaremos en este conocimiento y profundizaremos en la creación de componentes de React. Aprenderemos sobre la creación de componentes funcionales y el uso de Hooks.
