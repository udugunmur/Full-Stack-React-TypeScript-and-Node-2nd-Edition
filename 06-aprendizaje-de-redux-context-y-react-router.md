# Parte 2: Desarrollo Frontend con React

## Capítulo 6: Aprendizaje de Redux, Context y React Router

### Sección: Introducción

En este capítulo, aprenderemos sobre **Redux**, **React Context** y **React Router**. Redux (específicamente Redux Toolkit) ha sido durante mucho tiempo el estándar para gestionar el estado global en aplicaciones React, y sigue siendo una excelente opción para proyectos a gran escala que se benefician de sus patrones estrictos y potentes herramientas para desarrolladores. Sin embargo, alternativas más ligeras como Zustand han ganado una popularidad significativa en los últimos años por su mínimo código repetitivo (*boilerplate*) y su API más sencilla. Nos centraremos en Redux en este capítulo porque comprender sus conceptos (almacenes o *stores*, reductores o *reducers*, despacho de acciones o *dispatching actions*) proporciona una base sólida que se aplica a cualquier enfoque de gestión de estado. React Context es también una alternativa incorporada para necesidades de estado global más simples. React Router es el framework más popular para gestionar el enrutamiento de URL del lado del cliente.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Aprendizaje de Redux
- Aprendizaje de React Context
- Aprendizaje de React Router

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap6`.

---

### Sección 1: Aprendizaje de Redux

Redux ha sido durante mucho tiempo el framework preferido para crear y gestionar el estado global en aplicaciones React de nivel empresarial (aunque podemos usar Redux en cualquier aplicación JavaScript, no solo en React). Como mencionamos al comienzo de este capítulo, alternativas más ligeras como Zustand han ganado un impulso significativo, pero Redux sigue siendo ampliamente utilizado en el desarrollo empresarial a gran escala gracias a sus patrones estrictos, potentes herramientas para desarrolladores y un ecosistema maduro. Al principio, es posible que Redux le resulte difícil de entender. Sin embargo, una vez que lo aprendamos, veremos sus muchos beneficios y por qué a menudo es la opción elegida para aplicaciones React grandes y complejas.

Aprendimos sobre el estado de React en el Capítulo 4, *Comprensión de los conceptos de aplicaciones de página única y cómo React las habilita*, y en el Capítulo 5, *Desarrollo de React con Hooks*. Para recapitular brevemente: el estado es el principal impulsor de todos los cambios en la interfaz de usuario en React. Cuando el estado cambia, React vuelve a renderizar los componentes afectados y actualiza el DOM para que coincida. De ahí es de donde la biblioteca obtiene su nombre: la interfaz de usuario **reacciona** a los cambios en los datos. Sin embargo, React logra esto no a través de una reactividad granular (como lo hacen bibliotecas como Vue o Svelte), sino a través de un modelo declarativo donde usted describe cómo debería verse la interfaz de usuario y React calcula las actualizaciones mínimas del DOM necesarias.

El estado basado en componentes de React es potente y fundamental para el funcionamiento de React. Sin embargo, el estado basado en componentes puede ser limitante. Hay casos en los que el estado no es específico de un solo componente o incluso de una jerarquía de componentes. El estado a veces puede asociarse con varios componentes, en diferentes jerarquías, o incluso con otros servicios que no son componentes. Además, el estado local en React se transmite en una sola dirección: del padre hacia los hijos como props. Este comportamiento restringe aún más la forma en que se puede usar el estado en React. Redux, sin embargo, proporciona un mecanismo no solo para compartir el estado globalmente, sino también para permitir la inyección y actualización del estado en cualquier componente según sea necesario.

Demos un ejemplo para desarrollar esto un poco más: en una aplicación típica de nivel empresarial, siempre tendremos autenticación. Y una vez que un usuario se autentica, podemos recibir ciertos datos sobre el usuario, por ejemplo, el nombre completo del usuario, el ID de usuario, el correo electrónico, etcétera. No debería parecer descabellado pensar que estos puntos de datos pueden ser utilizados por una parte importante de los componentes dentro de una aplicación. Sería tedioso y propenso a errores, por lo tanto, hacer que cada componente solicite obtener estos datos y luego los guarde localmente en su propio estado. Hacerlo de esta manera significaría que habría múltiples copias de los datos y, a medida que cambiasen, los componentes podrían tener diferentes versiones de la misma información de perfil.

Por lo tanto, sería útil poder mantener estos datos en el cliente en un solo lugar y compartirlos con cualquier componente que los necesite. De esta manera, si estos datos alguna vez cambiasen, podríamos estar seguros de que todos los componentes, sin importar en qué sección de la aplicación se encuentren, obtendrían los datos válidos más recientes. El uso de Redux para hacer esto nos permite tener una **única fuente de verdad** (*single source of truth*) para toda la aplicación.

Entonces, Redux es una biblioteca de gestión de estado que mantiene todos los datos compartidos globalmente en nuestra aplicación React. Pero Redux proporciona no solo el almacén de datos en sí, sino también las funciones básicas necesarias para agregar, actualizar y compartir estos datos. Para hacer esto de manera más eficiente, en este libro utilizaremos **Redux Toolkit**. Redux Toolkit es un paquete adicional que proporciona funciones y patrones auxiliares repetibles y reutilizables que pueden hacer que la creación de aplicaciones habilitadas para Redux sea más fácil y consistente.

Veamos cómo configurar Redux Toolkit:

1. Vaya a su carpeta `FullStackTypeScript` y cree una nueva carpeta llamada `Chap6`.
2. En su terminal o línea de comandos, vaya a la carpeta `FullStackTypeScript/Chap6` y ejecute el siguiente comando:

```bash
npm create vite@latest
```

3. Cuando se le solicite, establezca el nombre en `redux`, el framework como **React** y la variante como **TypeScript + SWC**.
4. Ejecute este comando para instalar los paquetes base:

```bash
npm install
```

5. Ahora instalemos Redux con esto:

```bash
npm i react-redux @reduxjs/toolkit
```

Ahora que hemos realizado una configuración básica, debemos entender algunas cosas más sobre Redux antes de continuar. Redux se basa en reductores (*reducers*) y acciones (*actions*). Los reductores son funciones puras que determinan cómo cambia el estado en respuesta a las acciones, y las acciones describen qué sucedió. En Redux Toolkit, estos se agrupan en unidades llamadas **slices**, que veremos en breve. Comprendamos estas características.

---

#### Reductores y acciones

En una aplicación Redux, solo hay un único objeto que contiene todos los datos globales. Este objeto se llama **store** (almacén). Ahora bien, el problema con este diseño es que diferentes características de la aplicación requieren acceso a diferentes partes de los datos y, por lo tanto, la totalidad de los datos no siempre es relevante para todas las partes de la aplicación. Por lo tanto, el store se divide en secciones lógicas, cada una administrada por su propia función reductora (*reducer*). En Redux Toolkit, cada una de estas secciones se define usando `createSlice`, que agrupa el reductor, sus acciones y el estado inicial en un solo lugar.

Este diseño es una buena forma de separar las preocupaciones de datos. Pero también necesitamos alguna forma de decirle a Redux qué cambio realizar. Esto es lo que hacen las acciones. Una acción es un objeto simple con un campo `type` que describe lo que sucedió. Cuando se despacha una acción, Redux la envía a cada reductor y cada reductor decide si necesita actualizar su propia sección del store en respuesta.

Ahora que tenemos una visión de alto nivel de lo que son los reductores y las acciones, veamos un código de ejemplo.

Cree una nueva carpeta llamada `store` debajo de `src`. Luego, cree un archivo llamado `Store.ts`. Este archivo contendrá nuestro objeto reductor agregado llamado `store` de tipo `RootState`, que representa el estado global. Comencemos creando nuestro store:

```typescript
import { configureStore } from "@reduxjs/toolkit"; export const store = configureStore({ reducer: {}, });
```

Lo primero que hemos hecho es definir un objeto `store` utilizando la función `configureStore` del paquete `@reduxjs/toolkit`. Observe que el parámetro de la función llamado `reducer` actualmente no tiene reductores asociados, pero una vez que los construyamos, los agregaremos aquí. Continuemos:

```typescript
export type RootState = ReturnType<typeof store.getState>; export type AppDispatch = typeof store.dispatch;
```

A continuación, dado que usamos TypeScript, definimos los tipos del store que utilizaremos dentro de nuestra aplicación. Entonces, después de la llamada a `configureStore`, también configuramos los tipos `RootState` y `AppDispatch`.

El tipo `RootState` utiliza el tipo de utilidad `ReturnType`, sobre el cual aprendimos en el Capítulo 2, *Explorando TypeScript*, para crear una definición de tipo basada en el tipo de retorno de la función `getState` del store. Tenga en cuenta que a medida que agreguemos más reductores a nuestro store, el tipo `RootState` se actualizará automáticamente con los tipos de los nuevos reductores.

El segundo tipo que creamos es `AppDispatch`. Un despachador (*dispatcher*) es una función que envía los datos actualizados al store de Redux. Mostraremos un ejemplo de su uso pronto.

A continuación, creemos los hooks que necesitamos para recuperar reductores de nuestro store y realizar actualizaciones en ellos. Cree un archivo llamado `StoreHooks.ts` y agregue este código:

```typescript
import { TypedUseSelectorHook, useDispatch, useSelector } from "react-redux"; import { AppDispatch, RootState } from "./Store"; export const useAppDispatch = () => useDispatch<AppDispatch>();
```

Si comenzamos después de las importaciones, podemos ver que definimos un Hook llamado `useAppDispatch`. Este Hook devuelve una función llamada despachador que envía nuestros datos específicos al reductor correcto.

```typescript
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

Aquí tenemos el Hook `useAppSelector`. Este Hook nos permitirá seleccionar una pieza específica del estado del reductor del store, para que podamos concentrarnos solo en los datos que nos preocupan en ese momento.

Ahora definamos nuestro primer **slice**, que, como comentamos anteriormente, agrupa un reductor, sus acciones y su estado inicial. En la carpeta `store`, cree una nueva carpeta llamada `profile` y, en esa carpeta, cree un archivo llamado `ProfileSlice.ts`. Comencemos creando un tipo que represente el perfil de un usuario. Agregue este código:

```typescript
import { createSlice, PayloadAction } from "@reduxjs/toolkit"; export type Profile = { id: string; userName: string; fullName: string; email: string; description: string; } | null;
```

Primero comenzamos con nuestras importaciones necesarias, y luego notará que tenemos un nuevo tipo llamado `Profile`. Este tipo representa el tipo de objeto que llenará nuestro slice. Además, observe que el tipo que hemos definido es una Unión que puede ser la definición de `Profile`, pero también un `null`.

El siguiente elemento que agregaremos a nuestro archivo `ProfileSlice.ts` es la variable `initialState`. Esta variable es de tipo `Profile` y será el valor inicial de nuestro slice. Pero observe que comienza como `null` ya que nadie ha iniciado sesión todavía:

```typescript
const initialState: Profile = null;
```

Ahora que hemos definido nuestro `initialState`, podemos comenzar a construir nuestro slice. En Redux Toolkit, un slice es una unidad autónoma que representa una pieza lógica del estado global de su aplicación. Combina el valor inicial, las funciones reductoras que actualizan el estado y los tipos de acción que desencadenan esas actualizaciones, todo en un solo lugar. La función `createSlice` toma un nombre de slice, el estado inicial y un objeto de funciones reductoras, y a partir de ellos genera automáticamente los creadores de acciones correspondientes y las cadenas de tipo de acción, eliminando el código repetitivo que requería el Redux clásico. También utiliza una biblioteca llamada **Immer** bajo el capó, que le permite escribir actualizaciones de estado que parecen mutaciones directas mientras produce copias inmutables seguras entre bastidores. Llamamos a nuestro slice `profileSlice`. Comencemos llamando a la función `createSlice` de esta manera:

```typescript
const profileSlice = createSlice({ name: "profileSlice", initialState, reducers: { setProfileSlice: (state: any, action: PayloadAction<Profile>) => { state = action.payload; return state; }, }, });
```

Dado que ya cubrimos lo que hace `createSlice`, repasemos la configuración específica aquí: le damos al slice el nombre `"profileSlice"`, que Redux Toolkit utilizará como prefijo para las cadenas de tipo de acción generadas (por ejemplo, `profileSlice/setProfileSlice`). Pasamos el `initialState` que definimos anteriormente. Y luego definimos el objeto `reducers`, que actualmente contiene una única función reductora llamada `setProfileSlice`. Esta función recibe dos parámetros: el estado actual (con alcance exclusivo a este slice) y la acción. Gracias a Immer, podemos reasignar `state` directamente desde `action.payload` y devolverlo, y Redux manejará la actualización inmutable detrás de escena.

A continuación, exportaremos nuestra función `setProfileSlice` para que pueda usarse y también exportaremos el objeto reductor en sí para que podamos pasarlo al store de Redux, como se muestra a continuación:

```typescript
export const { setProfileSlice } = profileSlice.actions; export default profileSlice.reducer;
```

Observe que la exportación `profileSlice.reducer` es la exportación predeterminada del módulo.

Antes de continuar con el siguiente conjunto de código, usemos nuestro nuevo objeto reductor en nuestro archivo `Store.ts`. En ese archivo, agregue primero esta instrucción de importación:

```typescript
import ProfileReducer from "./profile/ProfileSlice";
```

A continuación, agregue el `ProfileReducer` importado al store de esta manera:

```typescript
export const store = configureStore({ reducer: { profile: ProfileReducer, }, });
```

Ahora nuestro almacén de reductores tiene al menos un reductor, llamado `profile`. A medida que cree más reductores, continuará agregándolos aquí con nombres únicos.

Ahora creemos otro archivo, `ProfileHooks.ts`, que contendrá nuestra función de Hooks que utilizarán nuestros componentes para obtener y establecer nuestro perfil. Cree este archivo y comience agregando este código:

```typescript
import { useAppDispatch, useAppSelector } from "../StoreHooks"; import { Profile, setProfileSlice } from "./ProfileSlice"; export function useProfile(): [ profile: Profile, setProfile: (profile: Profile) => void ] {
```

Después de las importaciones, lo primero que hacemos es declarar nuestra función Hook llamada `useProfile`. Observe que este Hook personalizado que creamos sigue la práctica estándar de devolver una matriz. En este caso, devolvemos un objeto `profile` y la función `setProfile`, que nos permitirá actualizar el reductor `profile` en nuestro store de Redux. Veamos la implementación de esta función:

Primero, tomamos el reductor `profile` de nuestro estado usando `useAppSelector` de esta manera:

```typescript
const profile = useAppSelector((state) => state.profile);
```

Aquí, `useAppSelector` se usa para seleccionar solo la pieza deseada de estado de nuestro store, en lugar de recuperar todo el árbol de estado. A continuación, obtenemos nuestra función de despachador de esta manera:

```typescript
const dispatch = useAppDispatch();
```

Nuestra función `dispatch` enviará el nuevo perfil a nuestro reductor `profile` en el store. A continuación, creemos nuestra función `setProfile`, que se utilizará para actualizar el perfil llamando internamente a nuestra función `dispatch`:

```typescript
const setProfile = (profile: Profile) => { const profileAction = setProfileSlice(profile); dispatch(profileAction); };
```

La función `setProfile` toma un `profile` como parámetro. Luego pasa ese perfil a `setProfileSlice`, que es el creador de acciones que `createSlice` generó automáticamente para nosotros. Al llamarlo, se devuelve un objeto de acción, `profileAction`, que contiene tanto la carga útil (*payload*) como un campo `type`. Cuando se despacha esta acción, cada reductor en el store la recibe, pero solo el cuyo tipo coincida procesará la actualización. Si pasa el cursor sobre `profileAction`, verá que el tipo se ve así:

```typescript
const profileAction: { payload: Profile; type: "profileSlice/setProfileSlice"; }
```

El `payload` es el objeto `Profile` real que se utilizará para establecer el reductor. El campo `type` incluye el nombre de nuestro `profileSlice`, que configuramos como `"profileSlice"`, y actúa para distinguir este payload de acción para que vaya al reductor adecuado.

Y por último, devolvemos desde nuestra función Hook el `profile` y la función `setProfile`, como se muestra aquí:

```typescript
return [profile, setProfile]; }
```

Ahora integremos nuestro código de Hooks de Redux en nuestra aplicación creando una interfaz de usuario de inicio de sesión en nuestro archivo `App.tsx`. Básicamente, lo que queremos hacer es tener un formulario de inicio de sesión para nuestro usuario y, una vez que inicie sesión, actualizaremos nuestro perfil de usuario en nuestro store de Redux para que contenga el perfil del usuario recién conectado. Comencemos a actualizar este archivo con las importaciones y un nuevo tipo llamado `Login`, de esta manera:

```typescript
import { useActionState } from "react"; import "./App.css"; import { useProfile } from "./store/profile/ProfileHooks"; type Login = { email: string; password: string; };
```

El nuevo tipo `Login` define los campos del formulario para iniciar sesión como usuario.

Ahora redefinamos el componente `App` para proporcionar una interfaz de usuario de inicio de sesión. Agregue este código inicial:

```tsx
function App() { const [profile, setProfile] = useProfile();
```

Comenzamos declarando nuestra función `App` y luego, en la primera línea de su implementación, usamos nuestro Hook `useProfile` recién creado para obtener nuestros miembros del Hook `profile` y `setProfile`.

Luego llamamos al Hook `useActionState`, donde su primer parámetro es nuestra definición de acción:

```tsx
const [_formState, action, isPending] = useActionState( async (_prevArgs: Login, formData: FormData) => { const loginUser = { email: formData.get("email")?.toString() || "", password: formData.get("password")?.toString() || "", }; const start = Date.now(); while (Date.now() - start < 1000) {} setProfile({ id: "1", userName: "dave", fullName: "Dave Choi", email: formData.get("email")?.toString() || "", description: "I am a programmer", }); return loginUser; }, { email: "", password: "" } );
```

Observe que para simplificar las cosas y concentrarnos en Redux, en la definición de la acción no estamos realizando una llamada real a una API. Ahora, lo primero que hacemos es crear un nuevo objeto `Login` `loginUser` y obtener los valores de sus campos de nuestro formulario, que por supuesto obtiene sus valores de la entrada del usuario. A continuación, usamos un bucle `while` para esperar un segundo y simular el retraso de una llamada a la API real, y luego actualizamos nuestro reductor `profile` de Redux llamando a `setProfile` con algunos valores codificados. Si hubiéramos realizado una llamada a una API real, nuestros datos de parámetros de `setProfile` habrían provenido de la llamada a la API.

Luego, finalmente, devolvemos nuestro objeto `loginUser`. Este objeto devuelto se establecerá en el objeto de Hook `_formState`, y puede confirmarlo pasando el cursor sobre `_formState` para ver que el tipo es el mismo que `loginUser`. Una vez que se completa nuestra definición de función, proporcionamos un segundo parámetro al Hook `useActionState` para establecer el valor inicial de `_formState` como cadenas vacías. Por lo tanto, el valor inicial de `_formState` lo proporciona el segundo parámetro y el valor cambiante lo proporciona la acción.

Ahora que hemos configurado nuestros Hooks, podemos terminar el componente definiendo el JSX devuelto. Termine el componente `App` con este código:

```tsx
return ( <> <form action={action}> <div> <label htmlFor="email">email</label> <input id="email" name="email" /> </div> <div> <label htmlFor="password">password</label> <input type="password" id="password" name="password" /> </div> <button type="submit" disabled={isPending}> submit </button> </form> <br /> {profile && JSON.stringify(profile)} </> ); } export default App;
```

Este JSX devuelve un formulario con campos que representan nuestro tipo `Login`: el correo electrónico y la contraseña. Una vez que el usuario proporciona estos valores, hace clic en el botón de envío, lo que activa la acción y ejecuta su lógica. Dado que sabemos que nuestra función de acción actualizará el reductor `profile`, muestro ese valor como una cadena inmediatamente después del formulario. La etiqueta `br` es solo un salto de línea.

Terminemos la codificación de esta sección actualizando el archivo `main.tsx`. Al usar Redux, debemos agregar un componente principal que resida en la parte superior de nuestra aplicación. Este componente principal hace que el estado global del store de Redux sea accesible para todos los elementos secundarios a través de React Context, de modo que cualquier componente en el árbol pueda recuperar el estado que necesita usando `useSelector`. Su archivo `main.tsx` debería verse así:

```tsx
import { StrictMode } from "react"; import { createRoot } from "react-dom/client"; import App from "./App.tsx"; import "./index.css"; import { Provider } from "react-redux"; import { store } from "./store/Store.ts"; createRoot(document.getElementById("root")!).render( <StrictMode> <Provider store={store}> <App /> </Provider> </StrictMode> );
```

Como podemos ver, tomamos el componente `Provider` del paquete `react-redux` y lo usamos para envolver nuestro componente `App`. Esta acción envolvente es lo que permite que todos los componentes secundarios dentro de la aplicación reciban acceso al store de Redux independientemente de dónde se encuentren en la jerarquía. Además de envolver con el componente `Provider`, el componente `Provider` también toma una propiedad llamada `store`. El store, por supuesto, proviene del objeto `store` que ya hemos creado en nuestro archivo `Store.ts`.

Ahora estamos listos para probar nuestros cambios. Si guarda y ejecuta la aplicación, debería ver el formulario de inicio de sesión y el botón de envío. Escriba los valores que desee y debería ver algo como esto después de hacer clic en el botón de envío y esperar un segundo:

> **Figura 6.1** – Actualización del perfil de Redux

Ahora hemos visto cómo Redux proporciona una forma centralizada y predecible de gestionar el estado global en una aplicación React. Su modelo de suscripción basado en selectores garantiza que solo los componentes que se preocupan por una pieza de estado en particular se vuelvan a renderizar cuando cambia, lo que lo hace muy adecuado para lógica empresarial compleja y datos que se actualizan con frecuencia. Sin embargo, no todas las piezas de estado compartido justifican la estructura que proporciona Redux. Para valores más simples y que cambian con menos frecuencia, como el tema actual, la configuración regional del usuario conectado o los indicadores de características (*feature flags*), React ofrece una alternativa incorporada más ligera llamada **Context**. En la práctica, muchas aplicaciones de producción utilizan ambos juntos: Redux para el estado del dominio y Context para la configuración a nivel de entorno. Aprendamos sobre Context a continuación y veamos dónde encaja.

---

### Sección 2: Context

Context resuelve el mismo problema fundamental que Redux, que es evitar la perforación de propiedades (*prop drilling*), pero lo hace de una manera diferente y con diferentes compensaciones. Context no es una biblioteca de gestión de estado; es un mecanismo de transporte integrado que le permite compartir valores en todo el árbol de componentes sin pasar props a través de cada nivel intermedio. Debido a que no requiere dependencias externas y muy poca configuración, puede parecer mucho más simple que Redux.

Sin embargo, hay una diferencia de rendimiento importante a tener en cuenta: como mencionamos al final de la sección de Redux, cuando cambia un valor de Context, cada componente que consume ese Context se volverá a renderizar, independientemente de si utiliza la pieza específica de datos que cambió. Redux evita esto a través de su modelo de suscripción basado en selectores, donde cada componente se suscribe solo al slice de estado que le importa. Esta es la razón por la que Context funciona mejor para valores que cambian con poca frecuencia, como el tema actual, la configuración regional o el estado de autenticación, mientras que Redux (o bibliotecas similares) es más adecuado para el estado de dominio que se actualiza con frecuencia.

React 19 también aporta un par de mejoras a Context: ahora puede renderizar `<Context>` directamente como un proveedor en lugar de escribir `<Context.Provider>`, y la API `use` que aprendimos anteriormente también puede leer valores de Context, con la flexibilidad adicional de ser invocable dentro de condicionales y bucles.

Para comprender mejor Context, veamos el problema específico que ayuda a resolver. Eche un vistazo a este diagrama:

> **Figura 6.2** – Paso de props

Si imaginamos esto como nuestra jerarquía de componentes, podemos ver que tenemos tres conjuntos de jerarquías de componentes verticales que se desprenden de nuestro componente Padre (*Parent*). El problema con el paso de props en escenarios como este es que si nos dirigimos, por ejemplo, a nuestro componente Hijo C (*Child C*), el estado del Padre primero debería pasarse a Hijo A.1, luego a Hijo B.1 antes de llegar a Hijo C. Y esto tendría que suceder para todas las jerarquías de componentes dentro de nuestra aplicación. Tanto Context como Redux pueden eliminar este tipo de código repetitivo. Ahora que entendemos qué problemas resuelve Context y dónde encaja en relación con Redux, veamos un ejemplo utilizando los últimos ayudantes de React 19.

Creemos un selector de temas para nuestra aplicación. Un selector de temas en este caso simplemente decidirá si estamos en modo oscuro o claro. Primero, cree un nuevo archivo `ThemeContext.tsx` y agregue este código inicial:

```tsx
import { createContext, ReactNode, useState } from "react"; type ThemeType = "dark" | "light"; export type ThemeContextType = { theme: ThemeType; setTheme: React.Dispatch<React.SetStateAction<ThemeType>>; }; export const ThemeContext = createContext< ThemeContextType | null >(null);
```

Si revisamos este código después de las importaciones, podemos ver un nuevo tipo llamado `ThemeType`. Este tipo define la propiedad que contendrá nuestro valor de tema actual, que es un tipo de Unión de `"dark"` o `"light"`. Ahora, después de la definición de `ThemeType`, usamos ese tipo en nuestro `ThemeContextType`. La razón por la que necesitamos ambos tipos es que nuestro Context contendrá tanto el valor del tema como una función que puede restablecer el valor. Por lo tanto, puede ver que nuestro `ThemeContextType` contiene dos miembros: `theme` y `setTheme`.

Después de crear nuestros tipos, creamos nuestro objeto Context real utilizando la función `createContext` del paquete React. Esta función será inicialmente `null`, pero se establecerá en un valor un poco más adelante en el código.

Ahora que hemos establecido esas características básicas, necesitamos crear un componente de React que se conoce como **Provider** (Proveedor). Necesitamos un componente de React para poder usar nuestro Context dentro de JSX. Y el siguiente código es cómo lo hacemos:

```tsx
interface ThemeProviderProps { children: ReactNode; } export default function ThemeProvider({ children }: ThemeProviderProps) { const [theme, setTheme] = useState<ThemeType>("light"); return <ThemeContext value={{ theme, setTheme }}> {children} </ThemeContext>; }
```

Nuestro componente `ThemeProvider` recibe `children` y los envuelve con el proveedor de Context, haciendo que el valor del tema sea accesible para cualquier descendiente. Observe la sintaxis `<ThemeContext value=...>` en lugar de `<ThemeContext.Provider value=...>`, que es la forma simplificada de React 19 que mencionamos anteriormente. Esto es conceptualmente similar a cómo funciona el `Provider` de Redux, aunque Redux usa Context solo para inyectar la instancia del store, mientras maneja las suscripciones de estado a través de su propio mecanismo interno.

La implementación de nuestro `ThemeProvider` es simple: primero, declaramos un objeto de estado llamado `theme` y su función correspondiente `setTheme`, ya que nuestro componente necesita poder mantener este valor. Y luego devolvemos nuestro objeto `ThemeContext` real en sí, con la propiedad `value` establecida en nuestro estado `theme`, que es la forma en que el estado del tema se proporciona a los hijos. Tenga en cuenta que en el código anterior a React 19, habría tenido que escribir algo como esto: `<ThemeContext.Provider ...>`, para que el JSX fuera válido. Ese requisito ya no existe en React 19.

Usemos ahora este componente `ThemeProvider`. Cree un nuevo archivo llamado `ThemeDisplay.tsx`. En ese archivo, agregue el siguiente componente:

```tsx
import { use } from "react"; import { ThemeContext } from "./ThemeContext"; export function ThemeDisplay() { const theme = use(ThemeContext);
```

Después de declarar las importaciones, declaramos el componente `ThemeDisplay`. Luego, lo primero que establecemos en el componente es el objeto `theme` mediante el uso de la nueva función `use` de React 19. Podemos hacer esto ya que la función `use` puede aceptar tanto una Promesa como un Context como parámetro. Con este objeto `theme`, ahora tenemos acceso al valor del tema y al definidor (*setter*). A continuación, crearemos un controlador de eventos `onClick`, que alternará el valor del tema entre los valores `"dark"` y `"light"`. Agregue este código a continuación:

```tsx
const onClick = () => { theme && theme.setTheme(theme.theme === "dark" ? "light" : "dark"); };
```

Aquí solo estamos alternando o cambiando el valor del tema a su valor opuesto. Y finalmente podemos configurar nuestro retorno JSX de esta manera:

```tsx
return ( <div style={{ border: "1px solid blue", padding: "25px", backgroundColor: theme?.theme === "dark" ? "black" : "white", color: theme?.theme === "light" ? "black" : "white", }} > <div>Hello World!</div> <button onClick={onClick}>toggle theme</button> </div> );
```

Este JSX devuelto proporciona un `div` raíz que tiene un estilo que cambia según el valor de la variable `theme`. Entonces, si el tema es `"dark"`, veremos un color de fondo negro y un color de primer plano blanco (el atributo `color` afecta el color de la fuente), y viceversa. Y luego, después del `div` principal, tenemos el texto `"Hello World!"` y un botón para activar la alternancia.

Agreguemos ahora los componentes `ThemeProvider` y `ThemeDisplay` a nuestra instrucción de retorno de `App.tsx` de esta manera (puede dejar el resto del código del componente `App` igual, ya que no se usan ahora):

```tsx
return ( <ThemeProvider> <ThemeDisplay /> </ThemeProvider> );
```

Una vez que haya realizado ese cambio, guarde sus archivos y debería ver esto en la pantalla:

> **Figura 6.3** – Alternar tema

Si hace clic en el botón 'toggle theme', debería ver que los colores de fondo y primer plano del área bordeada cambian entre blanco y negro.

Un detalle interesante a tener en cuenta: al ver el uso de `ThemeProvider` dentro del JSX del archivo `App.tsx`, es posible que haya notado que esto se parece bastante a cómo Redux proporciona su propio store. No es una coincidencia. El `Provider` de Redux utiliza React Context internamente, pero solo como un mecanismo de inyección de dependencias para que la instancia del store esté disponible en todo el árbol. Las suscripciones de estado reales en Redux evitan Context por completo y pasan por el propio sistema de suscripción de Redux, por lo que Redux puede volver a renderizar selectivamente solo los componentes cuyo estado seleccionado ha cambiado.

En esta sección, aprendimos cómo crear y consumir Context utilizando la sintaxis de proveedor simplificada `<Context>` de React 19 y la API `use`. Context es una forma ligera y sin dependencias de compartir valores estables en todo el árbol de componentes, y para muchas aplicaciones pequeñas y medianas, es toda la gestión de estado global que necesita.

---

### Sección 3: Aprendizaje de React Router

El enrutamiento es omnipresente en el desarrollo web. Es una característica esperada por los usuarios que les ayuda a navegar y utilizar aplicaciones web. **React Router** es el framework de enrutamiento frontend más utilizado. Una ruta en React Router es una ruta de URL y su componente de React asociado. Puede pensar en una URL como una ruta a un destino web, de la misma manera que un archivo en su sistema de archivos tiene una ruta que conduce a él. En el caso de React Router, el destino de la URL es un componente de React. Comprendamos esto mejor creando un ejemplo:

1. Siga las instrucciones anteriores de este capítulo para crear un nuevo proyecto. Pero nombre el proyecto `react-router`. No necesita agregar dependencias de Redux.
2. Una vez que se complete la configuración del proyecto, haga `cd` en la nueva carpeta `react-router`, luego instale este paquete:

```bash
npm i react-router
```

> [!NOTE]
> Tenga en cuenta que React Router tiene varias versiones llamadas Modos Framework, Data y Declarative. Usaremos **Declarative** ya que es simple y se integra bien con las aplicaciones React SPA.

3. Y finalmente, ejecute `npm i` para descargar todas las demás dependencias:

```bash
npm i
```

Ahora creemos el primer componente que usaremos para nuestras rutas. Cree el archivo `HomeA.tsx` y agréguele este código:

```tsx
export function HomeA() { return <div>HomeA</div>; }
```

Como puede ver, es un componente trivial que solo muestra el texto `"HomeA"`.

Ahora cree un segundo componente llamado `HomeB.tsx` de esta manera:

```tsx
export function HomeB() { return <div>HomeB</div>; }
```

Nuevamente, lo mismo aquí, excepto que este componente muestra `"HomeB"`.

Ahora, actualicemos nuestro archivo `App.tsx` para que incluya las rutas de nuestra aplicación. Actualice `App.tsx` de esta manera:

```tsx
import { Route, Routes } from "react-router"; import { BrowserRouter } from "react-router"; import { HomeA } from "./HomeA"; import { HomeB } from "./HomeB"; import "./App.css"; function App() { return ( <BrowserRouter> <Routes> <Route index element={<div>Home</div>} /> <Route path="/a" element={<HomeA />} /> <Route path="/b" element={<HomeB />} /> </Routes> </BrowserRouter> ); } export default App;
```

Después de las importaciones, podemos ver el componente principal `App`. El componente `App` es simple: tiene solo un elemento raíz, el `BrowserRouter`. El `BrowserRouter` es un componente de Context que proporciona servicios de enrutamiento a nuestra aplicación. Esto significa que proporciona datos de estado de enrutamiento a las rutas secundarias y sus componentes. A continuación, dentro de `BrowserRouter` podemos ver el componente `Routes`. Este componente actúa como un contenedor principal para las rutas reales. Las rutas secundarias contenidas actualmente dentro del componente `Routes` son bastante fáciles de entender. Por ejemplo, la ruta raíz se define como `<Route index element={<div>Home</div>} />`. La prop `index` indica que el elemento dado, un componente de React en línea, es la pantalla predeterminada para la ruta base. La prop `element` indica el componente que se mostrará cuando un usuario navegue a esta ruta, que en este caso es `<div>Home</div>`. Las otras dos rutas están estructuradas de manera similar, excepto que indicamos la ruta específica usando la prop `path` y pasamos los componentes personalizados que creamos anteriormente, `HomeA` y `HomeB`.

Guarde y ejecute este proyecto y abra el navegador en la URL dada. Debería ver una pantalla vacía con el texto `Home`:

> **Figura 6.4** – Raíz de React Router

Como puede ver, tenemos nuestro texto `Home` visible. Ahora actualicemos la entrada de URL e intentemos cambiar a esta URL: `http://localhost:5173/a` (su dominio raíz de la aplicación puede tener un número de puerto diferente). Debería ver esto:

> **Figura 6.5** – Ruta HomeA

Como puede ver, la aplicación carga nuestro componente `HomeA`. Intente cargar la ruta `"/b"` y experimente creando sus propias rutas.

Las rutas también se pueden anidar dentro de rutas principales. Agreguemos un componente más para demostrar las rutas anidadas. Cree un archivo llamado `HomeC.tsx` y agréguele este código:

```tsx
export function HomeC() { return ( <div>HomeC</div> ); }
```

Como puede ver, en realidad no hay nada diferente de los otros componentes de ruta. Pero los cambios importantes deben realizarse en los otros archivos.

Primero, necesitamos actualizar las definiciones de ruta de nuestros archivos `App.tsx`. Actualice el JSX de esta manera:

```tsx
<BrowserRouter> <Routes> <Route index element={<div>Home</div>} /> <Route path="/a" element={<HomeA />}> <Route path="c" element={<HomeC />} /> </Route> <Route path="/b" element={<HomeB />} /> </Routes> </BrowserRouter>
```

Como puede ver, el cambio es bastante pequeño. Hemos mantenido la ruta `"/a"` básicamente intacta, pero ahora le permitimos recibir hijos. Y el hijo que pasamos es nuestro componente `HomeC`. Observe también cómo la ruta de nuestro componente `HomeC` es `"c"` sin la barra inclinada. Esto es para indicar que `HomeC` es un hijo de `HomeA` y, por lo tanto, vive bajo la ruta `"/a"`.

Ahora bien, una ruta anidada, como su nombre indica, está anidada dentro de una ruta principal. Por lo tanto, cuando creamos rutas anidadas, estamos creando el componente dentro de un componente principal. En el caso de este ejemplo, estamos haciendo que el componente `HomeC` sea un hijo del componente `HomeA`. Por lo tanto, para que esto funcione, debemos hacer un pequeño cambio en el componente `HomeA`. Actualice el componente `HomeA` de esta manera:

```tsx
import { Outlet } from "react-router-dom"; export function HomeA() { return ( <div> <div>HomeA</div> <Outlet /> </div> ); }
```

Como puede ver, hemos agregado una importación del componente `Outlet` y lo hemos colocado debajo de la etiqueta `div` de `HomeA`, y ambas etiquetas `div` ahora están rodeadas por un solo `div` principal. Este componente ahora actúa como destino para cualquier ruta secundaria anidada. Entonces, en este caso, ese sería nuestro componente `HomeC`. Guarde sus archivos y cargue la ruta `http://localhost:5173/a/c`. Debería ver el texto que vimos la última vez, pero además, el texto `HomeC` de esta manera:

> **Figura 6.6** – Ruta anidada HomeC

Hemos mostrado una configuración de ruta básica, pero ¿qué pasa si queremos navegar a diferentes rutas dentro de nuestra aplicación sin escribir la URL? ¿Cómo hacemos eso?

En el desarrollo web estándar, podemos usar elementos llamados anclas (*anchors*). Un ancla se ve así: `<a href="http://something.com">path name</a>`, y se puede usar para pasar de una URL a otra. En React Router, hay dos formas principales.

El primer método que veremos es el componente llamado `Link`. Este componente emite una etiqueta de ancla pero también está integrado con el sistema de enrutamiento de React Router. Actualicemos nuestro ejemplo para usar `Link`.

Abra el archivo `HomeA.tsx` y actualícelo de esta manera:

```tsx
import { Link, Outlet } from "react-router-dom"; export function HomeA() { return ( <div> <Link to="/b">HomeA</Link> <Outlet /> </div> ); }
```

Como puede ver, hemos agregado el componente `Link` de React Router y hemos establecido su propiedad `to` para que sea igual a `"/b"`. Hacer clic en este enlace nos enviará al componente `HomeB`.

Actualicemos el componente `HomeB` ahora de esta manera:

```tsx
import { Link, Outlet } from "react-router-dom"; export function HomeB() { return ( <div> <Link to="/a">HomeB</Link> </div> ); }
```

Esta actualización también agrega el componente `Link` y nos envía de regreso al componente `HomeA`. Guarde estos cambios y debería poder alternar entre cada URL haciendo clic en los enlaces.

Usar enlaces es muy conveniente, pero a veces queremos más control sobre la navegación. React Router tiene un Hook `useNavigate` que podemos usar para la navegación programática. Veamos un ejemplo de cómo usar este Hook.

Primero, actualice el componente `HomeA` de esta manera:

```tsx
import { Link, Outlet, useNavigate } from "react-router-dom"; export function HomeA() { const navigate = useNavigate();
```

Como puede ver, hemos agregado el Hook `useNavigate`, que nos proporciona una variable llamada `navigate`. Veamos ahora cómo usamos esta variable agregando un controlador `onClick`:

```tsx
const onClick = () => { navigate(-1); };
```

El controlador de eventos `onClick` está utilizando la función `navigate` para regresar a la URL anterior. Esto es lo que indica el valor `–1`. El JSX devuelto ahora tiene un botón llamado `back` para activar el evento `onClick`:

```tsx
return ( <div> <button onClick={onClick}>back</button> <Link to="/b">HomeA</Link> <Outlet /> </div> ); }
```

Intentemos ahora ejecutar este código. En esta prueba, comencemos cargando la URL del componente `HomeB`. Una vez que se cargue, actualícela y haga clic en el enlace `HomeB` y debería ver esta pantalla:

> **Figura 6.7** – Navegar hacia atrás

Si hace clic en el botón `back`, debería volver a la URL del componente `HomeB`.

Para que quede claro, la función `navigate` no solo toma números como valores. También toma rutas de URL para que pueda ir directamente a la URL deseada. Actualicemos la llamada `navigate` en el controlador `onClick` de nuestro componente `HomeA` de esta manera:

```tsx
const onClick = () => { navigate("/a/c"); };
```

Como puede ver, reemplazamos el valor `–1` con la cadena `"/a/c"`. Observe que este valor no necesita incluir el nombre del dominio ya que la primera barra diagonal indica la raíz. El cambio a `navigate` ahora nos envía a la URL de `HomeC`. Si guarda esta actualización, va a la URL `"/a"`, actualiza la pantalla y luego hace clic en el botón `back`, debería ver esto (tenga en cuenta que debe actualizar la pantalla o obtendrá el código anterior):

> **Figura 6.8** – Navegar a HomeC

Recuerde, dado que `HomeC` es un hijo de `HomeA`, todavía vemos el contenido del componente `HomeA` además de `HomeC`.

Otra característica del enrutamiento que nos gustaría tener es la capacidad de pasar parámetros a nuestros destinos de ruta. Esto se conoce como **Segmentos Dinámicos** (*Dynamic Segments*) en React Router. Veamos un ejemplo.

Para habilitar parámetros en una ruta determinada, debemos habilitarlo con una sintaxis especial en la ruta. Abra el archivo `App.tsx` y actualice la ruta `HomeC` de esta manera:

```tsx
<Route path="c/:id?" element={<HomeC />} />
```

Notará que nuestra ruta `"c"` actualizada ahora tiene un valor de ruta de `"c/:id?"`. Este valor significa que nuestra ruta puede incluir un valor llamado `id` o ningún valor en absoluto, como lo representa el signo de interrogación. Si no se incluyera ningún signo de interrogación, significaría que la URL debe tener un valor.

Ahora abra el archivo `HomeC.tsx` y actualícelo de esta manera:

```tsx
import { Link, useParams } from "react-router-dom"; export function HomeC() { const { id } = useParams<{ id: string | undefined }>();
```

Primero, observe que tenemos un Hook llamado `useParams`, y usamos ese Hook con una anotación de tipo para el parámetro `id`. Ahora también notará que nuestro `id` es una Unión de TypeScript de tipo `string` o `undefined`, y esto se debe a que todos los parámetros en una URL son de tipo `string` de forma predeterminada. El tipo `undefined` está ahí porque también queremos permitir que no haya `id`.

A continuación, veamos qué JSX se devuelve. Agregue este código:

```tsx
return ( <div> <Link to="/a">HomeC</Link> <br /> <span>{`id: ${id}`}</span> </div> ); }
```

Observe que nuestro `div` `HomeC` es ahora un `Link` de React Router, y nuestro JSX también incluye un `span` que muestra el valor de `id` actual. Dado que no podemos agregar objetos directamente a JSX, usamos las llaves y la interpolación de cadenas para establecer nuestro valor de `id`.

Veamos qué hará esta actualización de código. Guarde sus cambios y cargue la URL `"/a/c"` sin ningún parámetro, y debería ver esto:

> **Figura 6.9** – Navegar a "/a/c"

Observe que no tenemos ningún valor para `id` dado en la URL y, por lo tanto, nuestro valor de `id` se muestra como `undefined`. Ahora, si hace clic en su URL e ingresa `a/c/22` (sin dos puntos), debería ver el valor `22`.

Probemos ahora un ejemplo que muestra el paso de objetos completos entre URL.

Abra su archivo `HomeA.tsx` y actualice el componente `Link` devuelto de esta manera:

```tsx
<Link to="/b" state={{ message: "Hello World" }}> HomeA </Link>
```

Observe la nueva propiedad llamada `state`, que contiene un objeto con una propiedad `message`. Ahora actualicemos nuestro componente `HomeB` para mostrar este mensaje. Actualice ese componente de esta manera:

```tsx
import { Link, useLocation } from "react-router-dom"; export function HomeB() { const { state } = useLocation();
```

Primero, notará que tenemos un nuevo Hook `useLocation`. Este Hook contiene una propiedad llamada `state` que es de tipo `any` y puede ser `undefined`. A continuación, veamos nuestro JSX devuelto. Agregue este código:

```tsx
return ( <div> <Link to="/a">HomeB</Link> <br /> <span>{state&&state.message}</span> </div> ); }
```

Puede ver que hemos agregado una nueva etiqueta `span` que toma nuestro `state`, confirma que no es `undefined` y luego obtiene su propiedad `message`. Guarde estos cambios de archivo y cambie a la URL `"/a"`. Una vez allí, actualice la página y haga clic en el enlace `HomeA`, que debería llevarlo a `HomeB` y mostrarle esta pantalla:

> **Figura 6.10** – Navegar a "/b" desde "/a"

El enrutamiento es una parte vital del desarrollo web. Las rutas ayudan a los usuarios a saber dónde se encuentran en la aplicación y pueden proporcionar una sensación de contexto. El enrutamiento también nos ayuda a nosotros, como desarrolladores, a estructurar las secciones lógicas de nuestra aplicación y agrupar elementos relevantes. React Router nos permite hacer todas estas cosas al proporcionar muchas funciones programáticas que nos permiten crear un enrutamiento sofisticado en nuestras aplicaciones. En este capítulo utilizamos el modo declarativo de React Router, que cubre los fundamentos del enrutamiento del lado del cliente. Sin embargo, React Router v7 ha evolucionado mucho más allá del enrutamiento básico desde su fusión con el framework Remix. Sus modos de datos y framework ofrecen capacidades como renderizado del lado del servidor, carga de datos con cargadores (*loaders*) y acciones, y pre-renderizado, lo que lo convierte en una solución full-stack viable para equipos que desean enrutamiento e integración de servidor bajo un mismo techo.

---

### Sección: Resumen

Este capítulo cubrió tres herramientas esenciales para crear aplicaciones React de producción. Aprendimos Redux a través de Redux Toolkit, configurando un store centralizado, definiendo slices que agrupan reductores y creadores de acciones generados automáticamente, y conectando componentes al store a través de hooks tipados como `useAppSelector` y `useAppDispatch`. Luego exploramos React Context, que no es una biblioteca de gestión de estado sino un mecanismo de transporte integrado para compartir valores estables y de baja frecuencia como temas en todo el árbol de componentes sin perforación de propiedades (*prop drilling*). Vimos cómo React 19 simplifica Context con la sintaxis de proveedor `<Context>` y la API `use`. Finalmente, trabajamos con React Router v7, creando rutas, rutas anidadas, segmentos dinámicos con `useParams` y navegación programática con `useNavigate`.

Juntas, estas herramientas nos brindan la capacidad de administrar el estado global, compartir la configuración a nivel de entorno y manejar la navegación del lado del cliente, que son los componentes básicos de cualquier aplicación React a gran escala. En el próximo capítulo, aprenderemos cómo probar nuestras aplicaciones React para asegurarnos de que funcionen correctamente a medida que crecen en complejidad.
