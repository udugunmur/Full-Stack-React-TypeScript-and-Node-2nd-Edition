# Parte 1: Fundamentos de TypeScript

## Capítulo 2: Explorando TypeScript

### Sección: Introducción

En este capítulo, profundizaremos en el lenguaje TypeScript. Aprenderemos sobre la sintaxis de declaración explícita de tipos de TypeScript, así como sobre los numerosos tipos integrados en TypeScript y su propósito. También aprenderemos a crear nuestros propios tipos.

Al final de este capítulo, tendrá una sólida comprensión del lenguaje TypeScript, lo que le permitirá leer y comprender el código TypeScript existente con facilidad.

En este capítulo, vamos a cubrir los siguientes temas principales:

- ¿Qué son los tipos?
- Exploración de tipos en TypeScript
- Comprensión de clases e interfaces
- Comprensión de la herencia
- Comprensión del polimorfismo
- Aprendizaje de genéricos
- Tipos de utilidad

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code (VSCode)**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap2`.

Antes de continuar, configuraremos nuestro proyecto base de manera similar a como lo hicimos en el Capítulo 1, *Comprensión de TypeScript*:

1. Vaya a su carpeta `FullStackTypeScript` y cree una nueva carpeta llamada `Chap2`.
2. Abra VSCode y vaya a **File | Open Folder**, y luego abra la carpeta `Chap2` que acaba de crear. Luego, seleccione **View | Terminal** y habilite la ventana de terminal dentro de su ventana de VSCode.
3. Escriba el comando `npm init` para inicializar el proyecto para npm y acepte todos los valores predeterminados.
4. En esta ocasión, instalemos TypeScript en nuestro proyecto en lugar de hacerlo globalmente. Escriba este comando:

```bash
npm install typescript
```

Como puede ver, esta vez omitimos el parámetro `-g`, y si mira dentro del archivo `package.json`, debería ver en la sección `dependencies` TypeScript 5.5 o superior. El parámetro `-g` significa instalar el paquete en la máquina y ponerlo a disposición de todos los proyectos, en lugar de instalarlo en el proyecto.

Ahora, antes de terminar esta vez, también agregaremos un archivo `tsconfig.json` a la raíz de nuestra carpeta `Chap2`. Habrá una sección dedicada más adelante en este capítulo que explicará el archivo `tsconfig.json`, que se encarga de configurar los ajustes de TypeScript, pero por ahora, simplemente copie el archivo `tsconfig.json` de la carpeta de código fuente `Chap2`.

Ahora estamos listos para comenzar.

---

### Sección 1: ¿Qué son los tipos?

Un tipo es un conjunto reutilizable de reglas que describe la forma (*shape*) de un valor. Un tipo puede definir campos y firmas de métodos. Se puede compartir y reutilizar repetidamente. Cuando utiliza un tipo, está describiendo cómo debe verse un objeto asignado a ese tipo. Ese objeto es un ejemplo de su tipo, con valores específicos para sus campos. Las instancias, en el sentido tradicional, provienen de clases. En TypeScript, como su nombre lo indica, los tipos son muy importantes. Son la razón principal por la que se creó el lenguaje en primer lugar. Echemos un vistazo a cómo funcionan los tipos en TypeScript.

---

#### ¿Cómo funcionan los tipos?

JavaScript tiene tipos. `number`, `string`, `Boolean`, `array`, etc., son todos tipos en JavaScript. Sin embargo, esos tipos no se establecen explícitamente durante la declaración; solo se infieren en tiempo de ejecución en función del valor asignado. Por ejemplo, en JavaScript usted escribe `let count = 5;` y el motor trata a `count` como un número, pero nada le impide escribir más tarde `count = "five";`. En TypeScript, los tipos se establecen normalmente durante la declaración, como `let count: number = 5;`, y a partir de ese momento el compilador rechazará `count = "five";`. Es posible permitir que el compilador infiera su tipo, pero esta característica existe por conveniencia, y una vez que se establece el tipo de una variable, no se puede cambiar. En general, en TypeScript establecerá explícitamente sus tipos. Además, junto con los tipos admitidos por JavaScript, TypeScript tiene sus propios tipos únicos y le permite crear sus propios tipos, que normalmente describen la forma de los objetos.

Veamos un ejemplo:

Cree un archivo llamado `shape.ts` y agregue el siguiente código:

```typescript
class Person { name: string = ""; } const jill: { name: string } = { name: "jill" }; const person: Person = jill; console.log(person);
```

Lo primero que debe notar es que tenemos dos formas de declarar el mismo tipo. Tenemos una clase llamada `Person` con un campo llamado `name`. Debajo de eso, verá que tenemos una variable llamada `jill` que es de tipo `{ name: string }`. Este segundo tipo es un poco extraño porque esta declaración de tipo no tiene un nombre dado; es más como una definición de tipo. Sin embargo, estos dos tipos son efectivamente equivalentes en TypeScript.

Ahora, debajo de esas líneas, puede ver que tenemos otra variable llamada `person` del tipo `Person`, y establecemos esa variable en `jill`. Nuevamente, el compilador no se queja y todo parece estar bien.

Aunque tanto el objeto `person` como `jill` tienen el mismo campo `name`, ¿no son diferentes? Algo en esto parece un poco fuera de lugar, pero continuemos y veamos si podemos entenderlo.

Compilemos este código y ejecutémoslo para ver qué sucede. Sin embargo, en este caso, hagamos las cosas un poco diferente. Como vio anteriormente en el capítulo, instalamos TypeScript directamente en el proyecto. Por lo tanto, también lo llamaremos desde dentro de las dependencias de nuestro proyecto. Abra el archivo de `Chap2` llamado `package.json` y agregue esta línea a la sección `scripts` justo debajo de `"test"` (asegúrese de agregar una coma después de la línea `"test"`):

```json
"build": "tsc"
```

La sección `scripts` nos permite agregar comandos de terminal para ejecutar varias tareas. En este caso, usamos el nombre estándar para crear una compilación, `"build"`, y luego ese nombre es ejecutable por npm. Este comando que acabamos de crear le dice a TypeScript que transpile todos los archivos en la raíz del proyecto. Compilemos y ejecutemos nuestro código usando estos dos comandos, ejecutados por separado:

```bash
npm run build
node shape
```

Observe que no necesitamos dar una extensión de archivo. Una vez que haya ejecutado los comandos, debería ver lo siguiente:

> **Figura 2.1** – La salida de shape.ts

Como puede ver, el código se compila y se ejecuta sin problemas y obtenemos la salida esperada. En TypeScript, a diferencia de la mayoría de los lenguajes principales con tipado estático, el compilador analiza la forma o estructura de un tipo y no le preocupa en absoluto su nombre. Este enfoque a menudo se denomina **tipado estructural** (*structural typing*) (o informalmente, tipado de pato /*duck typing*/: si camina como un pato y grazna como un pato, es un pato). Esta es la razón por la cual el compilador de TypeScript trata el tipo de `person` como compatible con el tipo de `jill`. Verá en capítulos posteriores, a medida que profundicemos en el sistema de tipos de TypeScript, por qué es tan importante ser consciente de este comportamiento.

TypeScript utiliza todos los tipos base de JavaScript y proporciona declaraciones de tipos que se pueden usar en anotaciones. Conozcamos ahora los tipos base de TypeScript.

---

### Sección 2: Exploración de tipos en TypeScript

En esta sección, veremos algunos de los tipos principales disponibles en TypeScript. El uso de la mayoría de estos tipos le proporcionará comprobación de errores y advertencias del compilador que pueden ayudar a mejorar su código. También proporcionarán información sobre su intención a otros desarrolladores de su equipo. Así que continuemos y veamos cómo funcionan estos tipos.

---

#### El tipo any

`any` es un tipo que desactiva la comprobación de tipo estático y se puede establecer en cualquier otro tipo. Si declara que una variable es de tipo `any`, esto significa que puede establecerla en cualquier cosa y luego restablecerla a cualquier otra cosa. En efecto, no es ningún tipo porque el compilador no verificará el tipo en su nombre. Hay un hecho clave que debe recordar sobre el tipo `any`: el compilador no intervendrá ni le advertirá sobre problemas en tiempo de desarrollo, y también permitirá que cualquier valor fluya hacia otras variables, desactivando silenciosamente la seguridad de tipos dondequiera que vayan. Por lo tanto, si es posible, se debe evitar el uso del tipo `any`. Por esta razón, la mayoría de los proyectos de TypeScript habilitan la opción de compilador `noImplicitAny`, que convierte los valores `any` accidentales y no anotados en errores.

En una aplicación grande, no siempre es posible que un desarrollador controle los objetos que se utilizan en su código. Por ejemplo, si un desarrollador depende de una llamada a la API de un servicio web para obtener datos, el tipo de esos datos puede estar controlado por algún otro equipo o incluso por una empresa completamente diferente. También es posible que el esquema de resultados de una API cambie con frecuencia. Situaciones como estas requieren flexibilidad de tipos y una vía de escape del sistema de tipos. El tipo `any` puede proporcionar esa vía de escape.

Es importante no abusar del tipo `any`. Debe tener cuidado de usarlo solo cuando no tenga otra forma de crear un tipo. Sin embargo, existen algunas alternativas al uso del tipo `any`, y el tipo `unknown` es una de ellas. A diferencia de `any`, `unknown` le obliga a comprobar el tipo antes de utilizar el valor, lo que lo convierte en una opción más segura. Cubriremos ese tipo a continuación.

---

#### El tipo unknown

`unknown` es un tipo lanzado en la versión 3 de TypeScript. Es similar a `any` en que una vez que se declara una variable de este tipo, se le puede asignar un valor de cualquier tipo. Posteriormente, ese valor se puede cambiar a cualquier otro tipo, al igual que el tipo `any`. Sin embargo, a diferencia de `any`, no puede realizar casi ninguna operación sobre un valor `unknown`, como acceder a sus propiedades, llamarlo o asignarlo a otra variable, sin confirmar primero qué tipo es realmente. El único momento en que puede asignar una variable `unknown` a otra variable, sin verificar primero su tipo, es cuando asigna un tipo `unknown` a otro `unknown` o a un tipo `any`.

Echemos un vistazo a un ejemplo de `any`, y luego veremos por qué el tipo `unknown` es preferible al uso del tipo `any` (de hecho, es recomendado por el equipo de TypeScript):

Primero, echemos un vistazo a un ejemplo del problema con el uso de `any`. Vaya a VSCode y cree un archivo llamado `any.ts`, y luego escriba el siguiente código:

```typescript
let val: any = 22; val = "string value"; val = new Array(); val.push(33); console.log(val);
```

Primero, la variable `val` se declara, se establece en el tipo `any` y se le da un valor de `22`, un número. Luego, esa misma variable se establece en `string`. Luego, se restablece a un `Array` vacío. Finalmente, se llama al método `push` en el `Array`, que añade un elemento con un valor de `33` al final del `Array`. Si ejecuta este código utilizando los siguientes comandos, verá este resultado:

> **Figura 2.2** – Resultado de ejecución de Any

Dado que `val` es del tipo `any`, podemos establecerlo en lo que queramos. Como puede ver, establecemos la variable en varios tipos diferentes. Pero una vez que se establece en un array, llamamos a `push` sobre él, ya que `push` es un método de `Array`. Sin embargo, esto es obvio solo porque nosotros, como desarrolladores, sabemos que `Array` tiene un método llamado `push`. ¿Qué pasa si llamamos accidentalmente a algo que no existe en `Array`? Reemplacemos el código anterior con lo siguiente:

```typescript
let val: any = 22; val = "string value"; val = new Array(); val.doesnotexist(33); console.log(val);
```

Como puede ver, el nuevo código contiene una llamada a una función llamada `doesnotexist` que claramente no es una función válida de `Array`.

Intentemos ejecutar el compilador de TypeScript nuevamente:

```bash
npm run build
```

El compilador tiene éxito sin errores, desafortunadamente, ya que hacer que algo sea del tipo `any` hace que el compilador ya no verifique el tipo. Además, también perdimos **IntelliSense**, el resaltador de código y verificador de errores en tiempo de desarrollo de VSCode. Cuando pasa el cursor del ratón sobre la función `doesnotexist`, todo lo que ve es el tipo `any`. Solo cuando intentamos ejecutar el código obtenemos alguna indicación de que hay un problema, lo cual nunca es lo que queremos. Veamos cuál es el error exacto cuando ejecutamos el código:

> **Figura 2.3** – Error al fallar Any

En una aplicación compleja, es un error fácil de cometer, incluso si el error es simplemente escribir mal algo.

Veamos un ejemplo similar usando `unknown`:

Primero, comente su código dentro de `any.ts` y elimine el archivo `any.js` (como usaremos los mismos nombres de variables, si no hace esto, causará errores de conflicto). Aprenderemos sobre algo llamado *namespaces* más adelante, lo que puede eliminar este tipo de conflictos.

Ahora, cree un nuevo archivo llamado `unknown.ts` y agréguele el siguiente código:

```typescript
let val: unknown = 22; val = "string value"; val = new Array(); val.push(33); console.log(val);
```

Notará que VSCode le da un error de inmediato, quejándose de la función `push`. Esto es extraño ya que, obviamente, `Array` tiene un método llamado `push`. Este comportamiento muestra cómo funciona el tipo `unknown`. Puede considerar que el tipo `unknown` es más como una etiqueta que como un tipo, y debajo de esa etiqueta está el tipo real. Sin embargo, el compilador no puede determinar el tipo por sí solo, por lo que debemos demostrar explícitamente el tipo al compilador nosotros mismos.

Usamos **protectores de tipo** (*type guards*) para demostrar que `val` es de un tipo determinado:

```typescript
let val: unknown = 22; val = "string value"; val = new Array(); if (val instanceof Array) { val.push(33); } console.log(val);
```

Como puede ver, hemos envuelto nuestra llamada a `push` con una prueba para ver si `val` es una instancia de `Array`.

Tenga en cuenta que aprenderemos más sobre `instanceof` en el Capítulo 3, *Construyendo mejores aplicaciones con características de ES6+*.

Una vez que hayamos realizado esta comprobación, la llamada a `push` puede continuar sin errores, como se muestra aquí:

> **Figura 2.4** – Resultado de Unknown

Este mecanismo es un poco engorroso ya que siempre tenemos que probar el tipo antes de llamar a los miembros. Sin embargo, sigue siendo preferible al uso del tipo `any` y mucho más seguro ya que es comprobado por el compilador.

---

#### Tipos de intersección y unión

¿Recuerda cuando comenzamos esta sección diciendo que el compilador de TypeScript se enfoca en la forma del tipo y no en el nombre? Este enfoque estructural hace que sea natural para TypeScript admitir lo que se denominan **tipos de intersección** (*intersection types*). Esto significa que TypeScript permite al desarrollador crear nuevos tipos combinando (o fusionando) múltiples tipos distintos. Tenga en cuenta que, a pesar del nombre, un tipo de intersección contiene todos los campos de los tipos combinados, no solo los comunes. La "intersección" se refiere al conjunto de valores que satisfacen ambos tipos a la vez. Esto es difícil de imaginar, así que déjeme darle un ejemplo. Si mira el siguiente código, puede ver una variable llamada `obj` que tiene lo que parecen ser dos tipos asociados con ella, donde cada tipo tiene un solo campo, `name` o `age`:

```typescript
let obj: { name: string } & { age: number } = { name: 'tom', age: 25 }
```

Lo que estamos haciendo en este código es fusionar dos tipos distintos en un nuevo tipo único mediante el uso del símbolo `&`. Es por eso que la variable `obj` se puede establecer en el valor que tiene los campos `name` y `age`.

Intentemos ejecutar este código y mostrar el resultado en la consola. Cree un nuevo archivo llamado `intersection.ts` y agréguele el siguiente código:

```typescript
let obj: { name: string } & { age: number } = { name: 'tom', age: 25 } console.log(obj);
```

Si compila y ejecuta este código, verá un objeto que contiene las propiedades `name` y `age` juntas:

> **Figura 2.5** – Resultado de intersección

Como puede ver, tanto IntelliSense como el compilador aceptan el código, y el objeto final tiene ambos campos. Este es un tipo de intersección.

Ahora hay otro tipo que es algo similar en sintaxis al tipo de intersección, pero opuesto en significado, y ese es el **tipo de unión** (*union type*). En el caso de las uniones, en lugar de combinar tipos, los usamos de manera "o" (*or*), donde es un tipo u otro. Veamos un ejemplo.

Cree un nuevo archivo llamado `union.ts` y agréguele el siguiente código:

```typescript
let unionObj: null | { name: string } = null; unionObj = { name: 'jon'}; console.log(unionObj);
```

La variable `unionObj` se declara como del tipo `null` o `{ name: string }`, mediante el uso del símbolo `|`. Si compila y ejecuta este código, verá que se compila y acepta ambos valores de tipo, solo que no al mismo tiempo. Esto significa que el valor de tipo puede ser `null` o una instancia de objeto del tipo `{ name: string }`. Tenga en cuenta que antes de que pueda usar de forma segura un valor de unión (por ejemplo, acceder a `unionObj.name`), TypeScript requerirá que primero reduzca el tipo (*narrow the type*), normalmente con una verificación como `if (unionObj !== null)`.

---

#### Tipos literales

Los **tipos literales** (*literal types*) le permiten restringir una variable a un valor específico codificado de forma rígida, como una cadena, número, booleano o bigint en particular. A menudo se combinan con tipos de unión para permitir un conjunto pequeño y fijo de valores.

Creemos otro archivo llamado `literal.ts` y agreguemos este ejemplo simple de tipos literales de cadena combinados en una unión:

```typescript
let literal: "tom" | "linda" | "jeff" | "sue" = "linda"; literal = "sue"; console.log(literal);
```

Como puede ver, tenemos un conjunto de cadenas codificadas de forma fija como el tipo. Esto significa que solo los valores que sean iguales a cualquiera de estas cadenas serán aceptados para la variable `literal`.

El compilador está encantado de recibir cualquiera de los valores de la lista, e incluso de que se restablezca. Sin embargo, no permitirá el establecimiento de un valor que no esté en la lista. Hacer eso dará un error de compilación. Veamos un ejemplo de esto. Actualice el código como se muestra restableciendo la variable `literal` a `john`:

```typescript
let literal: "tom" | "linda" | "jeff" | "sue" = "linda"; literal = "sue"; literal = "john"; console.log(literal);
```

Aquí, establecemos la variable `literal` en `john`, y la compilación da el siguiente error:

> **Figura 2.6** – Un error de tipo literal

Este tipo es excelente cuando tiene múltiples valores posibles para una variable, pero desea que sean específicos y limitados.

---

#### Alias de tipo

Los **alias de tipo** (*type aliases*) se utilizan con mucha frecuencia en TypeScript. Un alias de tipo no crea un nuevo tipo; simplemente le da a un tipo existente otro nombre, y a menudo se usa para proporcionar un nombre más corto y simple a algún tipo complejo, o para reutilizar el mismo tipo consistentemente en múltiples lugares. Tenga en cuenta que TypeScript también tiene `interface`, que puede servir para un propósito similar para formas de objetos; veremos las diferencias más adelante. Por ejemplo, aquí hay un uso posible:

```typescript
type Points = 20 | 30 | 40 | 50; let score: Points = 20; console.log(score);
```

En este código, tomamos un tipo literal numérico largo y le damos un nombre más corto: `Points`. Luego, declaramos `score` como el tipo `Points` y le damos un valor de `20`, que es uno de los valores posibles para `Points`. Y, por supuesto, si intentáramos establecer la puntuación en, digamos, `99`, la compilación fallaría.

Otro ejemplo de alias de tipo sería para declaraciones de tipos literales de objetos:

```typescript
type ComplexPerson = { name: string, age: number, birthday: Date, married: boolean, address: string }
```

Dado que la declaración de tipo es muy larga y no tiene un nombre, como lo tendría, por ejemplo, una clase, usamos un alias en su lugar. La creación de alias de tipos se puede utilizar para casi cualquier tipo en TypeScript, incluidas uniones, intersecciones, tuplas, funciones y genéricos, que exploraremos más adelante en el capítulo.

---

#### Tipos de retorno de funciones

En aras de la exhaustividad, quería mostrar un ejemplo de una declaración de retorno de función. Es bastante similar a una declaración de variable típica. Cree un nuevo archivo llamado `functionReturn.ts` y agréguele este código:

```typescript
function runMore(distance: number): number { return distance + 10; } console.log(runMore(20));
```

La función `runMore` toma un parámetro llamado `distance` de tipo `number` y devuelve un `number`. La declaración del parámetro es como cualquier declaración de variable, pero el retorno de la función viene después de los paréntesis e indica qué tipo devuelve la función. Declarar el tipo de retorno explícitamente no es solo por legibilidad; también permite que el compilador detecte casos en los que el cuerpo de la función devuelve accidentalmente el tipo incorrecto. Si compila y ejecuta esta función, por supuesto, mostrará `30` en la terminal.

Si una función no devuelve nada, puede omitir el tipo de retorno y dejar que TypeScript lo infiera, o puede declarar `void` para ser más explícito. Tenga en cuenta que `void` y `undefined` no son lo mismo en TypeScript: `void` es una señal de que quien llama no debe usar el valor devuelto, aunque en tiempo de ejecución dicha función todavía produce `undefined`. Veamos un ejemplo de devolución de `void`. Comente la función `runMore` y el console log, y luego compile y ejecute este código:

```typescript
function eat(calories: number) { console.log("I ate " + calories + " calories"); } function sleepIn(hours: number): void { console.log("I slept " + hours + " hours"); } let ate = eat(100); console.log(ate); let slept = sleepIn(10); console.log(slept);
```

Ambas funciones devuelven `void`, pero solo la función `sleepIn` es explícita al respecto. Aquí está la salida:

> **Figura 2.7** – Resultados de función void

Como puede ver, sus declaraciones `console.log` internas se ejecutan y muestran mensajes. Sin embargo, las dos variables, `ate` y `slept`, que aceptan los retornos de función, son ambas `undefined`, ya que `undefined` es el valor de JavaScript para algo que no tiene valor. Por lo tanto, la declaración del tipo de retorno de la función es bastante similar a las declaraciones de variables.

Ahora, si usamos tipos de funciones como tipos de parámetros, se ve un poco diferente. Echemos un vistazo a eso en la siguiente sección.

---

#### Funciones como tipos

Puede parecer un poco extraño al principio, pero en TypeScript, un tipo también puede ser una firma de función completa. Dado que las funciones son valores de primera clase en JavaScript, también necesitan sus propios tipos. En TypeScript, esta firma también puede actuar como un tipo para los campos de un objeto o los parámetros de otra función.

Echemos un vistazo a un ejemplo de esto. Cree un nuevo archivo llamado `functionSignature.ts` y agréguele el siguiente código:

```typescript
type Run = (miles: number) => boolean; let runner: Run = function (miles: number): boolean { if (miles > 10) { return true; } return false; } console.log(runner(9));
```

La primera línea nos muestra un tipo de función que utilizaremos en este código. El alias de tipo `Run` está ahí para darle a la firma de la función un nombre reutilizable. El tipo de función real es `(miles: number) => boolean`. Esta es la sintaxis de estilo flecha de TypeScript para tipos de funciones, y debería resultarle familiar si ha utilizado funciones de flecha en JavaScript. Por lo tanto, lo único que se necesita son los paréntesis para indicar los parámetros, el símbolo `=>`, que indica que se trata de una función, y luego el tipo de retorno. Tenga en cuenta que el nombre del parámetro (`miles`) en el tipo es solo para documentación; el compilador hace coincidir los parámetros por posición y tipo, no por nombre, por lo que una implementación es libre de usar un nombre de parámetro diferente.

En el código posterior a la línea de definición de la función, tiene la declaración de la variable `runner`, que es del tipo `Run`, nuestro tipo de función. Esta función simplemente verifica si la persona ha corrido más de 10 millas y devuelve `true` si lo ha hecho y `false` si no. Ahora, esto significa que nuestra variable `runner` es en realidad una función, y podemos llamarla como cualquier otra función usando paréntesis envueltos alrededor de un valor de parámetro, de esta manera: `runner(9)`. Esta llamada se pasa directamente a `console.log`, que escribe el resultado de la llamada a la función. Compile y ejecute este código y debería ver esto:

> **Figura 2.8** – Resultado del tipo de función

Llamar a `runner` con un parámetro de `9` haría que la función devuelva `false`, lo cual es correcto.

---

#### El tipo never

Un tipo llamado `never` parece bastante extraño a primera vista, así que intentemos entenderlo. El tipo `never` se utiliza como tipo de retorno para una función que nunca retorna en el sentido normal, ya sea porque siempre arroja un error o porque se ejecuta para siempre en un bucle infinito. Al principio, esto suena como el tipo `void`. Sin embargo, son bastante diferentes. En `void`, una función sí retorna, en el sentido completado de la palabra; simplemente no devuelve ningún valor (devuelve `undefined`, que es efectivamente ningún valor). En el caso de `never`, la función no finaliza en absoluto. Ahora, esto puede parecer totalmente inútil, pero en realidad es bastante poderoso para indicar la intención.

Veamos un ejemplo. Cree un archivo llamado `never.ts` y agregue el siguiente código:

```typescript
function oldEnough(age: number): never | boolean { if (age > 59) { throw Error("Too old!"); } if (age <= 18) { return false; } return true; }
```

Como puede ver, la función `oldEnough` o bien lanza un error (cuando `age` es superior a 59) o devuelve un valor booleano, que es lo que expresa `never | boolean`. Tenga en cuenta que la anotación es redundante, ya que `never` se absorbe en las uniones, por lo que es simplemente `boolean`. Por sí solo, `never` es el tipo de retorno de una función que nunca retorna (siempre arroja excepciones o se repite para siempre), documentando esa intención; el compilador también trata el código después de dicha llamada como inalcanzable.

En esta sección, aprendimos sobre los muchos tipos integrados en TypeScript. Pudimos ver por qué el uso de estos tipos puede mejorar la calidad de nuestro código y ayudarnos a detectar errores antes en el ciclo de codificación. En la siguiente sección, aprenderemos cómo podemos usar TypeScript para crear nuestros propios tipos y también seguir los principios de la programación orientada a objetos (POO).

---

### Sección 3: Comprensión de clases e interfaces

Ya hemos visto brevemente las clases y las interfaces en secciones anteriores. Echemos un vistazo más profundo y veamos por qué estos tipos pueden ayudarnos a escribir mejor código. Una vez que completemos esta sección, estaremos mejor preparados para escribir código más legible y reutilizable con menos errores.

---

#### Clases

A un nivel alto, las clases en TypeScript se parecen a las clases en JavaScript. Son un contenedor para un conjunto relacionado de campos y métodos que se pueden instanciar y reutilizar. El JavaScript moderno también admite clases con características como campos privados, pero TypeScript agrega características adicionales en tiempo de compilación para la encapsulación, como los modificadores `public`, `private`, `protected` y `readonly`, que veremos en breve. Echemos un vistazo a un nuevo ejemplo.

Crearemos muchos archivos en este proyecto y algunos de ellos utilizarán el mismo nombre para algunos tipos. Si recibe errores sobre "identificadores duplicados", simplemente vaya al otro archivo y comente ese código.

Cree un nuevo archivo llamado `classes.ts` e ingrese el siguiente código:

```typescript
class Person { constructor() {} msg: string = ""; speak() { console.log(this.msg); } } const tom = new Person(); tom.msg = "hello"; tom.speak();
```

Este ejemplo tiene una clase simple llamada `Person` que es muy similar a algo que vería en JavaScript. Expliquemos este código en forma de viñetas para que sea más fácil de seguir:

- **Person**: En primer lugar, tenemos un nombre para la clase para que pueda reutilizarse fácilmente.
- **constructor**: A continuación, tenemos un método llamado `constructor` que puede ayudar a construir una instancia de la clase. Los constructores se utilizan para inicializar cualquier campo que pueda tener la clase y para realizar cualquier otra configuración para la instancia de la clase, como ejecutar funciones (en este caso, no hace nada).
- **msg**: Luego, tenemos un único campo llamado `msg`, al que se llama utilizando la palabra clave `this`.
- **this**: Dentro de un método de clase, la palabra clave `this` representa la instancia en ejecución de la clase, en otras palabras, una instancia de objeto real de la clase `Person`. Esta es una característica de JavaScript e indica que el campo o método al que se hace referencia pertenece a ese objeto y solo a ese objeto. Tenga en cuenta que el valor de `this` en JavaScript depende de cómo se llama a una función, no de dónde se define, por lo que pasar un método como una función independiente puede cambiar a qué se refiere `this`; por ahora, simplemente lo usaremos dentro de métodos de clase donde se comporta como se describe.
- **speak**: A continuación, hay un método llamado `speak` que escribe el valor `msg` en la consola. Luego creamos una instancia de nuestra clase. Finalmente, establecemos el campo `msg` en un valor de `hello` y llamamos al método `speak`.

Ahora, veamos cómo difieren las clases entre TypeScript y JavaScript.

---

#### Modificadores de acceso

Declaramos anteriormente que uno de los principios principales del desarrollo orientado a objetos es la encapsulación, u ocultamiento de información. Bueno, si volvemos a mirar el código, claramente no estamos ocultando la variable `msg`, ya que está expuesta y es editable fuera de la clase. Esta es la accesibilidad predeterminada de todos los miembros de la clase en TypeScript. Si no se establece un descriptor de acceso explícito, ese miembro es accesible y modificable fuera de la clase. Si desea este comportamiento explícitamente, puede configurar el descriptor de acceso `public`, pero esto no debería ser necesario ya que, nuevamente, es el valor predeterminado.

Veamos qué nos permite hacer TypeScript con los descriptores de acceso. Actualicemos el código así:

```typescript
class Person { constructor(private msg: string) {} speak() { console.log(this.msg); } } const tom = new Person("hello"); // tom.msg = "hello"; tom.speak();
```

Como puede ver, actualizamos el constructor con un parámetro que utiliza una palabra clave llamada `private`. Esta sintaxis se denomina **propiedad de parámetro** (*parameter property*), y hace dos cosas en una línea. En primer lugar, le dice al compilador que la clase tiene un campo llamado `msg` del tipo `string` que debe ser privado. En segundo lugar, al agregar este campo al constructor, estamos diciendo que cada vez que llamamos al constructor, por ejemplo, `new Person("hello")`, queremos que el campo `msg` se establezca en lo que esté establecido el parámetro.

Ahora, ¿qué hace realmente establecer algo en privado? Al establecer el campo en privado, lo hacemos inaccesible desde fuera de la clase. El resultado de esto es que `tom.msg = "hello"` ya no funciona y provoca un error. Intente eliminar los comentarios, `//`, antes de `tom.msg = "hello"` y compilar. Debería ver este mensaje:

> **Figura 2.9** – Error de clases

Como puede ver, se queja de que un miembro privado, `msg`, no se puede acceder desde fuera de la clase. Además, tenga en cuenta que solo aplicamos nuestro modificador a un campo, pero los modificadores de acceso se pueden aplicar a cualquier campo o método miembro.

Continuemos modificando este código. Actualice el tipo `Person` con este código:

```typescript
class Person { private msg: string; constructor(msg: string) { this.msg = msg; } speak() { this.msg = "speak " + this.msg; console.log(this.msg); } } const tom = new Person("hello"); // tom.msg = "hello"; tom.speak();
```

Como puede ver, hemos modificado cómo se establece e inicializa la variable `msg`. Este código hace lo mismo que el código que acabamos de ver anteriormente. Sin embargo, es una versión más detallada.

Ahora bien, hasta ahora solo hemos estado usando el descriptor de acceso `private`. Sin embargo, tenga en cuenta que, como discutimos en el Capítulo 1, existe el símbolo alternativo `#`, que forma parte de JavaScript, para hacer que los miembros sean privados. Una diferencia importante entre los dos es que el `private` de TypeScript solo se aplica en tiempo de compilación y desaparece en el JavaScript emitido, por lo que el campo todavía es accesible en tiempo de ejecución a través de trucos como el acceso con corchetes, mientras que los campos privados `#` de JavaScript son verdaderamente privados en tiempo de ejecución. Una vez que comencemos a construir nuestra aplicación, utilizaré ese símbolo la mayor parte del tiempo a menos que haya alguna capacidad particular que solo el descriptor de estilo TypeScript pueda proporcionar:

```typescript
class Person { constructor(private readonly msg: string) {} speak () { this.msg = "speak " + this.msg; console.log(this.msg); } } const tom = new Person("hello"); // tom.msg = "hello"; tom.speak();
```

Una vez que completa esta actualización, VSCode IntelliSense se queja porque, en la función `speak`, estamos intentando cambiar el valor de `msg` a pesar de que ya se ha establecido una vez a través del constructor, lo que nuevamente no está permitido una vez que usa `readonly` en un campo.

Los modificadores de acceso `private` y `readonly` no son los únicos modificadores disponibles en TypeScript. Existen varios otros tipos de modificadores de acceso. Sin embargo, tendrán más sentido si los explicamos en el contexto de la herencia más adelante. Ahora, a medida que continuamos con este capítulo, presentaremos más funciones de versiones más nuevas de JavaScript, lo que nos obliga a modificar la configuración del compilador de TypeScript. Así que hagamos un breve desvío y analicemos la configuración de TypeScript.

---

#### Configuración de TypeScript

TypeScript se lanzó por primera vez a finales de 2012. Desde entonces, se han lanzado múltiples versiones de ECMAScript, el estándar oficial de JavaScript. Por lo tanto, para permitir a los desarrolladores apuntar a las versiones de JavaScript deseadas y también para controlar varias opciones de configuración en torno a la compilación y la configuración del proyecto, se creó `tsconfig.json`. Este archivo de configuración es bastante extenso y le permite controlar muchos aspectos de la configuración y transpilación de TypeScript, pero para nuestros propósitos, nos centraremos en algunos de los ajustes más utilizados. Tenga en cuenta que a partir de **TypeScript 6.0** (lanzado en marzo de 2026), varios de estos valores predeterminados cambiaron significativamente, por lo que las secciones a continuación reflejan los valores predeterminados modernos.

Aprendamos sobre la configuración de TypeScript agregando un archivo `tsconfig.json` a la raíz de nuestro proyecto `Chap2`:

Como recordará desde el principio de este capítulo, copiamos un archivo `tsconfig.json` existente. Las configuraciones que estamos a punto de crear serán las mismas que las de ese archivo, por lo que si lo desea, puede seguirlo sin tener que recrear ese archivo.

Primero, abra su terminal e ingrese este comando:

```bash
npx tsc --init
```

(Asegúrese de usar dos guiones antes de `init`.) Este código activa el compilador de TypeScript, `tsc`, y hace que cree un archivo llamado `tsconfig.json` en la raíz de nuestra carpeta `Chap2`. También notará que, a diferencia de nuestra instalación de TypeScript, no estamos usando `npm`. Aunque ambas herramientas de línea de comandos están relacionadas, `npm` está diseñado para instalar dependencias y `npx` para ejecutarlas. Además, `npx` permite la ejecución de algunos comandos sin tener que instalarlos primero globalmente. Continuemos.

Ahora que hemos creado nuestro archivo `tsconfig.json`, echemos un vistazo a algunas de las configuraciones. Comenzando por la parte superior, podemos ver un campo llamado `compilerOptions`, y esto es exactamente lo que parece. Esta sección tiene varios indicadores para configurar la compilación/transpilación y el IntelliSense en tiempo de desarrollo. Aquí hay una lista de algunos de los indicadores más utilizados:

- **target**: Este indicador se utiliza para controlar a qué versión de ECMAScript se transpilará nuestro código. Recuerde, TypeScript es una tecnología en tiempo de desarrollo y, por lo tanto, debemos seleccionar la versión deseada de ECMAScript que realmente se ejecutará. A partir de TypeScript 6.0, el valor predeterminado es `ES2025`; en TypeScript 5.x era `ES2016`, y en versiones anteriores era `ES3`. Tenga en cuenta que ES5 e inferiores ahora son destinos obsoletos, por lo que el destino admitido más bajo es `ES2015`. Para nuestros propósitos, queremos la versión más reciente absoluta, así que escriba `ESNext` en su archivo, de esta manera:

```json
"target": "ESNext",
```

- **lib**: Esta configuración configurará la versión de ECMAScript y las diversas API que están disponibles durante el desarrollo. En otras palabras, proporcionará IntelliSense, lo que hace que las capacidades y métodos de ECMAScript solo se encuentren en las versiones de ECMAScript y API que seleccionemos. Como puede ver, es una matriz y puede tomar múltiples valores. Para nuestro desarrollo, utilizaremos lo siguiente:

```json
"lib": [ "ESNext", "DOM", "DOM.Iterable" ]
```

Ya sabe qué es `ESNext`. `DOM` se refiere a la API que nos permite interactuar con los nodos del DOM. Otra forma de decir nodos DOM son elementos HTML. `DOM.Iterable` nos permite trabajar con colecciones de nodos DOM, como `NodeList`.

- **module**: Este indicador nos permite controlar qué tipo de formato de módulo usaremos. Un módulo es simplemente un conjunto de código encapsulado, similar a una clase, donde podemos ser selectivos sobre qué exponer al mundo exterior. Un módulo es siempre un único archivo JavaScript o TypeScript.
  
  La forma moderna de crear módulos utiliza la sintaxis de ES6, que aprenderemos pronto. Pero existe una forma más antigua, llamada **CommonJS**, que todavía se utiliza en gran medida en el ecosistema de Node.js. TypeScript 6.0 cambió el valor predeterminado para este indicador de `commonjs` a `esnext`, lo que refleja el cambio hacia ESM en todo el ecosistema. Tenga en cuenta que si apunta a Node.js, el uso de módulos `ESNext` generalmente requiere configurar `"type": "module"` en su `package.json`. Nuevamente utilizaremos el formato más reciente basado en `ESNext`. Actualice el indicador de módulo de esta manera:

```json
"module": "ESNext"
```

- **strict**: Este indicador fuerza más comprobaciones de tipo y una aplicación más estricta de las reglas de tipo. En realidad, es un indicador que representa múltiples indicadores relacionados, pero existe como un indicador de conveniencia único, ya que muchos desarrolladores desean el conjunto completo de reglas de rigurosidad. Los sub-indicadores que activa incluyen `noImplicitAny` (que mencionamos anteriormente en la sección `any`), `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict` y `useUnknownInCatchVariables`. Por ejemplo, el sub-indicador `strictNullChecks` obliga a que cualquier variable que pueda recibir un valor de `null` o `undefined` se establezca explícitamente en esos tipos en su declaración de variable. Este es un indicador bastante importante ya que evita que las variables se establezcan involuntariamente como `undefined` y puedan causar excepciones en tiempo de ejecución. Otro sub-indicador importante para propósitos de POO es `strictPropertyInitialization`. Este indicador obliga a que los campos creados dentro de las clases se inicialicen en la declaración o en el constructor. A partir de TypeScript 6.0, `strict` tiene el valor predeterminado `true`, mientras que en versiones anteriores tenía el valor predeterminado `false` y debía habilitarse manualmente. Dejaremos el indicador `strict` establecido en `true` para nuestro proyecto.

Bien, ahora tenemos la capacidad de seleccionar nuestras versiones deseadas de ECMAScript y API. Así que continuemos aprendiendo sobre las capacidades de las clases de TypeScript.

---

#### Getters y setters

Otra característica de las clases está disponible en realidad tanto en TypeScript como en JavaScript: **getters** y **setters**:

- **Getter**: Una propiedad que permite la modificación o validación de un campo relacionado antes de devolverlo.
- **Setter**: Una propiedad que permite la modificación o el cálculo de un valor antes de establecerlo en un campo relacionado.

Estos también se conocen como **descriptores de acceso a propiedades** (*property accessors*). Veamos un ejemplo. Cree otro archivo llamado `getSet.ts` y agregue el siguiente código:

```typescript
class Speaker { #message: string = ""; constructor(private name: string) {} // getter setter }
```

Nuestro código se está volviendo más complicado rápidamente. Si es completamente nuevo en JavaScript, proporciono un repaso de JavaScript en el Capítulo 3, *Construyendo mejores aplicaciones con características de ES6+*. En este capítulo, me centraré en TypeScript.

El código es corto, pero están sucediendo bastantes cosas aquí, así que repasémoslo. Primero, cerca de la parte superior, justo después de que comienza la declaración de la clase `Speaker`, puede ver que nuestro campo `message` no está establecido en el constructor, sino que está configurado como un campo privado, usando el símbolo `#`, y por lo tanto no es accesible directamente desde fuera de nuestra clase. Además, ese campo se establece inmediatamente en la declaración, porque en TypeScript, con el modo estricto activado, un campo debe tener un valor en la declaración o establecido en el constructor. El único inicializador que el constructor toma como parámetro es nuestro campo `name`.

Ahora, agreguemos nuestro getter y setter real y sobrescribamos el comentario `// getter setter` con esto:

```typescript
get Message() { if (!this.#message.includes(this.name)) { throw Error("message is missing speaker's name"); } return this.#message; } set Message(val: string) { let tmpMessage = val; if (!val.includes(this.name)) { tmpMessage = this.name + " " + val; } this.#message = tmpMessage; }
```

Puede ver que comenzamos declarando el descriptor de acceso a propiedades `get Message()`. Este es nuestro getter. En el getter, probamos si el valor de nuestro campo `message` contiene el nombre del orador mediante el uso de la función `includes` de JavaScript. Esta función es como `contains` en otros lenguajes y busca el parámetro dado como una subcadena de la cadena original. Ahora, si nuestra instrucción `if` no encuentra el nombre del orador (el símbolo `!` es un símbolo de negación), lanzamos una excepción para indicar una situación no deseada. Observe también que nuestro campo `message` se llama `this.#message`. Esto se debe a que cuando usamos el símbolo `#` al declarar un campo, siempre debemos usarlo posteriormente al llamar al campo asociado. El setter, también llamado `Message`, se indica mediante la palabra clave `set`, y esta propiedad recibe una cadena y agrega el nombre del orador si es necesario al verificar si falta en el campo `message`.

Tenga en cuenta que aunque tanto el getter como el setter parecen funciones internamente, sintácticamente se accede a ellos como campos, sin paréntesis. Cuando se usan más adelante en el código, los lee y los asigna como si fueran propiedades normales.

Ahora bien, una vez finalizada la definición de nuestra clase `Speaker`, tenemos la instanciación y el uso reales de nuestra clase, como se muestra aquí. Agregue este código debajo del setter:

```typescript
const speaker = new Speaker("john"); speaker.Message = "hello"; console.log(speaker.Message);
```

El objeto `speaker` se instancia como un nuevo orador con el nombre `john` y su propiedad `Message` se establece en `hello`. Este mecanismo nos permite establecer el campo `message` sin exponerlo realmente al mundo exterior. A partir de entonces, el mensaje se escribe en la consola.

Compilemos y ejecutemos este código:

> **Figura 2.10** – Salida de getSet

Para aclarar aún más el punto, intentemos cambiar la línea `speaker.Message = "hello"` por `speaker.message = "hello"`. Si compila, debería ver este error:

> **Figura 2.11** – Error en el campo message

Esto ocurrió porque `message` es un campo privado y no se puede acceder a él directamente desde fuera de nuestra clase.

Quizás se pregunte por qué mencioné los getters y setters aquí cuando también están disponibles en JavaScript normal. La respuesta honesta es que en este ejemplo nada es estrictamente exclusivo de TypeScript: los campos privados `#` y `get`/`set` son características estándar de JavaScript en la actualidad, pero los getters y setters son una parte tan fundamental de cómo hacemos la encapsulación en la POO basada en clases que pertenecen a cualquier discusión seria sobre clases. Si mira el ejemplo, puede ver que el campo `message` es privado y las propiedades getter y setter son públicas. Por lo tanto, para permitir una buena encapsulación, un patrón común es ocultar nuestro campo y solo exponerlo cuando sea necesario a través de un getter y/o setter o algún método que permita la modificación del campo. Además, recuerde que al decidir el nivel de acceso para sus miembros, desea comenzar primero con las capacidades más restrictivas y luego ser menos restrictivo según sea necesario.

Más concretamente, al permitir el acceso al campo a través de getters y setters, podemos ejecutar lógica de validación y transformación tanto en la entrada como en la salida, como lo hemos hecho en nuestro ejemplo donde el setter antepone el nombre del orador si falta y el getter se niega a devolver un mensaje que no lo contiene. Esto nos da un control mucho más estricto sobre lo que entra y sale de nuestra clase de lo que un simple campo público podría ofrecer jamás.

---

#### Propiedades y métodos estáticos

Finalmente, analicemos las propiedades y los métodos estáticos. Cuando marca algo como `static` dentro de una clase, está diciendo que este miembro es un miembro del tipo de clase y no de la instancia de la clase. En otras palabras, accede a él a través del nombre de la clase (por ejemplo, `ClassA.typeName`) en lugar de a través de una instancia (`a.typeName`). Tenga en cuenta que, al igual que `get`/`set` y los campos privados `#`, `static` es una característica estándar de JavaScript en lugar de algo que TypeScript añade sobre ella.

Veamos un ejemplo. Cree un nuevo archivo llamado `staticMember.ts` y agregue el siguiente código:

```typescript
class ClassA { static typeName: string; constructor(){} static getFullName() { return "ClassA " + ClassA.typeName; } } const a = new ClassA(); console.log(a.typeName);
```

Si intenta compilar este código, fallará con un mensaje similar a *"Property 'typeName' does not exist on type 'ClassA'. Did you mean to access the static member 'ClassA.typeName' instead?"*. Nuevamente, se debe acceder a los miembros estáticos usando el nombre de la clase. Aquí está la versión corregida del código:

```typescript
class ClassA { static typeName: string; constructor(){} static getFullName() { return "ClassA " + ClassA.typeName; } } const a = new ClassA(); console.log(ClassA.typeName);
```

Como puede ver, hacemos referencia a `typeName` con el nombre de la clase.

Entonces, la pregunta es: ¿por qué querría usar un miembro estático en lugar de un miembro de instancia? Hay algunas razones comunes: es posible que desee un método de utilidad o auxiliar que no necesite ningún estado de instancia (el método `getFullName` en el ejemplo anterior es un caso simple de esto), es posible que desee definir constantes que pertenezcan a la clase en sí, o es posible que desee compartir datos entre instancias de clase. Por ejemplo, es posible que desee hacer algo como esto:

```typescript
class Runner { static lastRunTypeName: string; constructor(private typeName: string) {} run() { Runner.lastRunTypeName = this.typeName; } } const a = new Runner("a"); const b = new Runner("b"); b.run(); a.run(); console.log(Runner.lastRunTypeName);
```

En el caso de este ejemplo, estoy intentando determinar la última instancia de clase que ha llamado a la función `run` en un momento dado. Si compila y ejecuta este código, verá que el valor mostrado en la terminal será `a`, porque el método `run` de `a` se ejecutó en último lugar. Tenga en cuenta que este patrón de "última instancia" está bien como ilustración, pero en el código real es un estado global mutable compartido y generalmente es mejor evitarlo.

Otro punto a tener en cuenta es que dentro de una clase, tanto los miembros estáticos como los de instancia pueden acceder a los miembros estáticos. Sin embargo, los miembros estáticos no pueden acceder a los miembros de instancia, porque cuando se ejecuta un método estático no hay ninguna instancia específica a la que `this` pueda referirse.

Una última nota: si está utilizando el modo estricto (que es el predeterminado a partir de TypeScript 6.0 en adelante), puede notar que declarar `static typeName: string;` sin un inicializador funciona aquí a pesar de que `strictPropertyInitialization` normalmente requiere que se inicialicen los campos. Esa verificación se aplica a los campos de instancia, no a los estáticos, por lo que un campo estático puede permanecer sin inicializar hasta que se le asigne por primera vez.

Ahora bien, hemos aprendido sobre las clases y sus características en esta sección. Esto nos ayudará a diseñar nuestro código para la encapsulación, lo que mejorará su calidad. A continuación, aprenderemos sobre interfaces y codificación basada en contratos.

---

#### Interfaces

En el diseño de POO, otro principio importante es la **abstracción**. El objetivo de la abstracción es reducir la complejidad y el acoplamiento estrecho del código al no exponer la implementación interna (ya cubrimos la abstracción en el Capítulo 1, *Comprensión de TypeScript*). Una forma de hacer esto es utilizar interfaces para mostrar solo la firma de un tipo, en contraposición a su funcionamiento interno. Una interfaz también se denomina a veces un **contrato**, ya que tener tipos específicos para los parámetros y los tipos de retorno impone ciertas expectativas tanto entre el usuario como entre el creador de la interfaz. Por lo tanto, otra forma de pensar en las interfaces es como reglas estrictas sobre lo que puede salir y entrar en los valores de ese tipo. Tenga en cuenta que, como insinuamos anteriormente en la sección de alias de tipo, un alias de tipo que describe la forma de un objeto puede hacer gran parte del mismo trabajo que una interfaz; las principales diferencias prácticas son que las declaraciones de interfaz con el mismo nombre se fusionan automáticamente, las interfaces se usan convencionalmente para describir la forma que debe implementar una clase y las interfaces no pueden describir uniones u otros tipos que no sean objetos, mientras que los alias de tipo sí pueden.

Ahora bien, las interfaces son solo un conjunto de reglas. Para tener código que funcione, necesitamos una implementación de esas reglas para hacer cualquier cosa. Entonces, mostremos un ejemplo de una interfaz con implementación para comenzar. Cree un nuevo archivo llamado `interfaces.ts` y agregue la siguiente definición de interfaz:

```typescript
interface Employee { name: string; id: number; isManager: boolean; getUniqueId: () => string; }
```

Esta interfaz define un tipo `Employee` que luego usaremos como la forma para objetos concretos. Como puede ver, no hay ninguna implementación de la función `getUniqueId`, solo su firma. La implementación viene más tarde cuando la definimos. Recuerde que una interfaz existe solo en tiempo de compilación; no emite ningún JavaScript, por lo que nunca hace un `new` de una interfaz de la forma en que lo hace de una clase.

Ahora, agregue la implementación al archivo `interfaces.ts`. Inserte el siguiente código, que crea dos instancias de la interfaz `Employee`:

```typescript
const linda: Employee = { name: "linda", id: 2, isManager: false, getUniqueId: (): string => { let uniqueId = linda.id + "-" + linda.name; if(!linda.isManager) { return "emp-" + uniqueId; } return uniqueId; } } console.log(linda.getUniqueId()); const pam: Employee = { name: "pam", id: 1, isManager: true, getUniqueId: (): string => { let uniqueId = pam.id + "-" + pam.name; if(pam.isManager) { return "mgr-" + uniqueId; } return uniqueId; } } console.log(pam.getUniqueId());
```

Entonces, creamos un objeto literal llamado `linda` que se ajusta a la interfaz `Employee`, estableciendo los dos nombres de campo, `name` e `id`, y luego implementando la función `getUniqueId`. Más tarde, registramos la llamada a `linda.getUniqueId` en la consola. Después de eso, creamos otro objeto, llamado `pam`, que también se ajusta a la misma interfaz. Sin embargo, no solo tiene diferentes valores de campo, sino que su implementación de `getUniqueId` también es diferente del objeto `linda`. Este es uno de los usos principales de las interfaces: permitir una estructura única en todos los objetos pero habilitar diferentes implementaciones. En la práctica, la forma más común de proporcionar esa implementación es hacer que una clase declare `implements Employee` y complete los miembros allí; la forma literal de objeto que estamos usando aquí es simplemente la forma más sencilla de demostrar la idea. De esta manera, proporcionamos reglas estrictas para la estructura de tipos, pero también permitimos cierta flexibilidad en términos de cómo las funciones realizan su trabajo. Aquí está la salida de nuestro código:

> **Figura 2.12** – Resultados de la interfaz Employee

Otro uso posible de las interfaces es cuando se utilizan API de terceros. A veces, la información de tipo no está bien documentada y todo lo que obtiene es JSON sin tipar o el tipo de objeto es extremadamente grande y tiene muchos campos que nunca usará. Es bastante tentador, bajo estas circunstancias, simplemente usar `any` como tipo y terminar con eso, pero como vimos en la sección `any`, eso desactiva efectivamente la comprobación de tipos para esos valores. Sin embargo, debe preferir proporcionar una declaración de tipo si es posible.

Lo que puede hacer en estas circunstancias es crear una interfaz que tenga solo los campos que conoce y que le interesan. Luego, puede declarar que su tipo de datos sea de este tipo. En tiempo de desarrollo, TypeScript no podrá verificar el tipo ya que para las llamadas de red de API, los datos llegarán en tiempo de ejecución. Independientemente de esto, dado que a TypeScript solo le importa la forma de cualquier tipo dado, ignorará los campos no mencionados en su declaración de tipo, y mientras los datos entren con los campos que definió en su interfaz, el tiempo de ejecución no se quejará y mantendrá la seguridad de tipos en tiempo de desarrollo. Sin embargo, asegúrese de manejar los campos `null` y `undefined` de manera adecuada, ya que pueden causar excepciones durante el tiempo de ejecución.

En esta sección, aprendimos sobre las interfaces, cómo actúan como contratos para la forma de un valor y cómo se relacionan con los alias de tipo y las clases. Podremos usar interfaces para abstraer los detalles de implementación de una clase y, por lo tanto, producir un acoplamiento débil entre nuestro código y, por ende, una mejor calidad del código. En la siguiente sección, aprenderemos sobre cómo las clases y las interfaces nos permiten realizar herencia y, por lo tanto, reutilización de código.

---

### Sección 4: Comprensión de la herencia

En esta sección, aprenderemos sobre la herencia. La herencia en POO a menudo se describe como un método para la reutilización de código, aunque su propósito más profundo es modelar relaciones "es-un" (*is-a*) y habilitar el polimorfismo. Cuando se usa bien, puede reducir el tamaño del código de nuestra aplicación; generalmente, el código más corto tiende a tener menos errores. Por lo tanto, esto puede mejorar la calidad de nuestra aplicación una vez que comencemos a construirla. Tenga en cuenta que, al igual que la mayoría de las características de clase que hemos visto hasta ahora, `class`, `extends` y `super` son todas características estándar de JavaScript; TypeScript añade principalmente los modificadores de acceso y la palabra clave `implements`.

Como se indicó, la herencia se trata principalmente de permitir la reutilización de código. La herencia también está diseñada conceptualmente para ser como la herencia de la vida real, de modo que el flujo lógico de las relaciones de herencia pueda ser intuitivo y más fácil de entender. Veamos un ejemplo de esto ahora. Cree un archivo llamado `classInheritance.ts` y agregue el siguiente código:

```typescript
class Vehicle { constructor(private wheelCount: number) {} showNumberOfWheels() { console.log(`wheels: ${this.wheelCount}`); } } class Motorcycle extends Vehicle { constructor() { super(2); } } class Automobile extends Vehicle { constructor() { super(4); } } const motorCycle = new Motorcycle(); motorCycle.showNumberOfWheels(); const autoMobile = new Automobile(); autoMobile.showNumberOfWheels();
```

Una nota rápida si nunca antes ha visto comillas invertidas, ` `` `, y `${}`: se llama **interpolación de cadenas** y es simplemente una forma rápida y fácil de insertar valores de variables dentro de cadenas.

Como puede ver, hay una clase base, también conocida como padre, llamada `Vehicle`. Esta clase actúa como el contenedor principal para el código fuente que luego se reutiliza mediante cualquier clase que herede de ella, también conocidas como hijas o subclases. Las clases secundarias heredan de `Vehicle` mediante el uso de la palabra clave `extends`. Una cosa a tener en cuenta es que en el constructor de cada clase secundaria, se ve una llamada a `super`. En el constructor de una subclase, debe llamar a `super` antes de acceder a `this`; una convención común es simplemente colocarlo en la primera línea. En este caso, `super` se refiere al constructor de la clase `Vehicle`. (Si una subclase no define su propio constructor en absoluto, JavaScript genera uno que simplemente reenvía sus argumentos a `super`).

Ahora, como puede ver, cada elemento secundario pasa un número diferente de ruedas a la variable `wheelCount` del padre a través del constructor del padre. Luego, al final del código, se crea una instancia de cada elemento secundario, `Motorcycle` y `Automobile`, y se llama al método `showNumberOfWheels`. Esa llamada al método `showNumberOfWheels` puede parecer un poco extraña ya que está definida dentro de la clase principal `Vehicle`. Sin embargo, ese es el punto de la herencia: que podemos hacer uso del código de las clases base cuando las extendemos. Si compilamos y ejecutamos este código, obtenemos lo siguiente:

> **Figura 2.13** – El resultado de classInheritance

Entonces, cada elemento secundario proporciona un número diferente de ruedas a la variable `wheelCount` principal, aunque no pueden acceder a la variable directamente porque es privada. Ahora, supongamos que hubiera una razón por la cual las clases secundarias querrían acceder directamente a la variable `wheelCount` del padre. Por ejemplo, supongamos que si ocurriera un pinchazo, sería necesario un recuento de ruedas actualizado. ¿Qué podríamos hacer? Bueno, intentemos crear una función única para cada clase secundaria que intente actualizar `wheelCount`. Veamos qué sucede. Actualice el código agregando una nueva función, `updateWheelCount`, a la clase `Motorcycle`:

```typescript
class Vehicle { constructor(private wheelCount: number) {} showNumberOfWheels() { console.log(`wheels: ${this.wheelCount}`); } } class Motorcycle extends Vehicle { constructor() { super(2); } updateWheelCount(newWheelCount: number){ this.wheelCount = newWheelCount; } } class Automobile extends Vehicle { constructor() { super(4); } } const motorCycle = new Motorcycle(); motorCycle.showNumberOfWheels(); const autoMobile = new Automobile(); autoMobile.showNumberOfWheels();
```

Como prueba, actualizamos solo la clase `Motorcycle` y le agregamos un método `updateWheelCount`, y esto nos dio un error. ¿Puede adivinar por qué? Es porque estamos intentando acceder a un miembro privado de la clase padre. Incluso cuando las clases secundarias heredan sus miembros de un padre, todavía no tienen acceso a los miembros privados de ese padre. Este es el comportamiento correcto, nuevamente, para promover la encapsulación. Entonces, ¿qué hacemos? Bueno, intentemos editar el código nuevamente para permitir esto:

```typescript
class Vehicle { constructor(protected wheelCount: number) {} showNumberOfWheels() { console.log(`wheels: ${this.wheelCount}`); } } class Motorcycle extends Vehicle { constructor() { super(2); } updateWheelCount(newWheelCount: number){ this.wheelCount = newWheelCount; } } class Automobile extends Vehicle { constructor() { super(4); } } const motorCycle = new Motorcycle(); motorCycle.showNumberOfWheels(); const autoMobile = new Automobile(); autoMobile.showNumberOfWheels();
```

¿Ve el pequeño cambio que hicimos? Cambiamos el parámetro `wheelCount` en el constructor de la clase principal `Vehicle` para que sea del tipo de descriptor de acceso `protected`. El tipo `protected` permite que la clase y cualquier clase que herede tengan acceso al miembro.

Antes de pasar al siguiente tema, mencionemos brevemente el concepto de *namespaces*. Los *namespaces* son una característica más antigua de TypeScript que actúa como contenedores que agrupan clases, funciones y variables relacionadas bajo un solo nombre, algo así como un módulo. He aquí un ejemplo sencillo. Cree un nuevo archivo llamado `namespaces.ts` y agregue el siguiente código:

```typescript
namespace A { class FirstClass {} } namespace B { class SecondClass {} const test = new FirstClass(); }
```

Como puede ver en este código, incluso antes de compilar, VSCode IntelliSense ya se queja de que no se puede encontrar `FirstClass`. Esto se debe a que está definido dentro del namespace `A` y no es visible desde el namespace `B` a menos que se acceda como `A.FirstClass`. Dicho esto, en el código moderno de TypeScript, los namespaces se consideran una característica heredada y los módulos ES (`import`/`export` entre archivos) son la forma preferida de organizar el código; mencionamos los namespaces aquí principalmente para que los reconozca si los encuentra en bases de código más antiguas.

En esta sección, aprendimos sobre la herencia de clases. La herencia de clases es una herramienta muy importante para reutilizar código. En la siguiente sección, veremos el uso de clases abstractas, que es una forma más flexible de realizar la herencia.

---

#### Clases abstractas

Como se mencionó anteriormente, las interfaces pueden ser útiles para definir contratos, pero no contienen implementación, ni estado, ni constructores. Las clases regulares tienen implementaciones funcionales, pero a veces solo se requiere una firma para algunos miembros mientras que otros aún necesitan código concreto. Para este tipo de escenarios, donde desea que un solo tipo combine reglas abstractas con una implementación real y un estado compartido, usaría una **clase abstracta** en lugar de una clase o una interfaz. Creemos un nuevo archivo llamado `abstractClass.ts` y copiemos y peguemos nuestro código de nuestro archivo `classInheritance.ts` en él. Si hace esto, es posible que reciba algunos errores, ya que ambos archivos tienen los mismos nombres de clase y variable. La solución más limpia es convertir cada archivo en un módulo (por ejemplo, agregando `export {}` en la parte superior), pero también puede simplemente comentar el código en el archivo que no esté usando cada vez que esto ocurra.

Entonces, en nuestro nuevo archivo `abstractClass.ts`, lo actualizaremos con namespaces y modificaremos la clase `Vehicle` para que sea abstracta. Agregue el namespace y actualice la clase `Vehicle` de esta manera:

```typescript
namespace AbstractNamespace { abstract class Vehicle { constructor(protected wheelCount: number) {} abstract updateWheelCount(newWheelCount: number): void; showNumberOfWheels() { console.log(`wheels: ${this.wheelCount}`); } } // the rest of our existing code }
```

Entonces, para comenzar, envolvimos todo el código dentro de un alcance llamado `namespace AbstractNamespace`. Esto es simplemente un contenedor que evita que los miembros de nuestro archivo `abstractClass.ts` se filtren en el alcance global. Como señalamos en la sección anterior, los namespaces son una característica heredada y los módulos son la forma moderna de manejar el alcance; estamos usando un namespace aquí solo para mantener corto este ejemplo autónomo, y en el código real convertiría el archivo en un módulo.

Si observa el nuevo código de `Vehicle`, tenemos una nueva palabra clave antes de la clase llamada `abstract`. Esto es lo que indica que la clase será abstracta. También puede ver que tenemos una nueva función llamada `updateWheelCount`. Esta función tiene una palabra clave `abstract` al frente, lo que indica que no tendrá implementación dentro de la clase `Vehicle` y debe ser implementada por una clase que herede.

Ahora, después de la definición de la clase abstracta `Vehicle`, queremos que nuestras clases secundarias implementen nuestra clase `Vehicle`. Por lo tanto, agregue las clases `Motorcycle` y `Automobile` debajo de la clase `Vehicle`:

```typescript
class Motorcycle extends Vehicle { constructor() { super(2); } updateWheelCount(newWheelCount: number){ this.wheelCount = newWheelCount; console.log(`Motorcycle has ${this.wheelCount}`); } } class Automobile extends Vehicle { constructor() { super(4); } updateWheelCount(newWheelCount: number){ this.wheelCount = newWheelCount; console.log(`Automobile has ${this.wheelCount}`); } showNumberOfWheels() { console.log(`wheels: ${this.wheelCount}`); } } // more code here
```

Después de agregar las clases, las instanciamos y llamamos a sus respectivos métodos `updateWheelCount`, como se muestra:

```typescript
const motorCycle = new Motorcycle(); motorCycle.updateWheelCount(1); const autoMobile = new Automobile(); autoMobile.updateWheelCount(3);
```

Como puede ver, la implementación del miembro abstracto `updateWheelCount` está en las clases secundarias. Esta es la capacidad que proporciona una clase abstracta. Una clase abstracta puede actuar tanto como una clase normal, proporcionando implementaciones de miembros, como como una interfaz, proporcionando solo las reglas que debe implementar una subclase.

Dado que una clase abstracta puede tener miembros abstractos, no se puede instanciar una clase abstracta.

Si revisa el código de la clase `Automobile`, puede ver que tiene su propia implementación de `showNumberOfWheels`, aunque esta función no es abstracta. Esto demuestra algo llamado **sobrescritura** (*overriding*), que es la capacidad de un hijo para crear una implementación única del miembro del padre y usar esa implementación en su lugar.

En esta sección, aprendimos sobre los diferentes tipos de herencia basada en clases, incluyendo cómo las clases abstractas nos permiten combinar reglas de estilo contrato con una implementación compartida en un solo lugar. En la siguiente sección, aprenderemos sobre cómo hacer herencia con interfaces y en qué se diferencia de la herencia basada en clases.

---

#### Herencia de interfaces

Como se explicó anteriormente, las interfaces son una forma de establecer reglas para un tipo. Esto también se denomina a veces un contrato. Las interfaces nos permitirán separar la implementación de la definición y, por lo tanto, proporcionar abstracción. Una cosa que vale la pena señalar de antemano es que, a diferencia de las clases, una interfaz puede extender múltiples interfaces a la vez (`interface C extends A, B {}`), y una clase puede implementar múltiples interfaces al mismo tiempo (`class X implements A, B, C {}`). Aprendamos a utilizar interfaces con herencia.

Cree un nuevo archivo llamado `interfaceInheritance.ts` y agregue el siguiente código:

```typescript
namespace InterfaceNamespace { interface Thing { name: string; getFullName: () => string; } interface Vehicle extends Thing { wheelCount: number; updateWheelCount: (newWheelCount: number) => void; showNumberOfWheels: () => void; } // more code coming here }
```

Después del namespace, puede ver que hay una interfaz llamada `Thing`, y después de eso, se define la interfaz `Vehicle`, y hereda de `Thing` usando la palabra clave `extends`. (Como en la sección anterior, el namespace aquí es solo una forma rápida de mantener el ejemplo autónomo; en el código real convertiría el archivo en un módulo). Puse esto en el ejemplo para mostrar que las interfaces también pueden heredar de otras interfaces. La interfaz `Thing` tiene dos miembros: `name` y `getFullName`, y como puede ver, aunque `Vehicle` extiende `Thing`, no se menciona a esos miembros en ninguna parte dentro de `Vehicle`. Esto se debe a que `Vehicle` es una interfaz y, por lo tanto, no puede tener ninguna implementación.

Ahora, si mira el siguiente código, verá que la clase `Motorcycle` utiliza la palabra clave `implements` para definir implementaciones de los miembros de la interfaz `Vehicle`. Reemplace el comentario del código anterior con esto:

```typescript
class Motorcycle implements Vehicle { name: string; wheelCount: number = 0; constructor(name: string) { // no super for interfaces this.name = name; } updateWheelCount(newWheelCount: number){ this.wheelCount = newWheelCount; console.log(`Motorcycle has ${this.wheelCount}`); } showNumberOfWheels() { console.log(`Motorcycle has ${this.wheelCount} wheels`); } getFullName() { return "MC-" + this.name; } } const moto = new Motorcycle("beginner-cycle"); console.log(moto.getFullName()); }
```

Es posible que haya notado el comentario `// no super for interfaces` en el constructor. A diferencia de extender una clase, no hay ninguna llamada a `super()` al implementar una interfaz, porque una interfaz es puramente en tiempo de compilación: no emite ningún JavaScript, por lo que no hay ningún constructor padre que invocar. La palabra clave `implements` en sí misma también realiza únicamente una comprobación en tiempo de compilación de que la clase tiene todos los miembros necesarios; en tiempo de ejecución, la interfaz ha desaparecido por completo y no se aplica nada.

Además, observe cómo al implementar la interfaz `Vehicle`, nuestra clase `Motorcycle` debe implementar tanto los miembros de `Vehicle` como los de `Thing`. Esto ocurre porque `Vehicle` extiende `Thing`. Entonces, si compilamos y ejecutamos este código, obtenemos lo siguiente:

> **Figura 2.14** – El resultado de interfaceInheritance

Las interfaces no proporcionan reutilización de código directamente, ya que no tienen implementación propia. Lo que sí proporcionan es un **contrato estable y de tipos seguros**: una función puede aceptar cualquier objeto que se ajuste a una interfaz sin preocuparse por la clase concreta que está detrás, que es la esencia del polimorfismo. Ocultar la implementación detrás de una interfaz también es beneficioso en términos de encapsulación y abstracción, que también son principios importantes de la POO.

En esta sección, aprendimos sobre la herencia y cómo nos ayuda a modelar relaciones entre tipos y compartir comportamientos de manera estructurada. Aprendimos cómo realizar la herencia con los tres componentes principales de la POO de TypeScript: clases, clases abstractas e interfaces. En la siguiente sección, cubriremos los genéricos.

---

### Sección 5: Comprensión del polimorfismo

El polimorfismo es un nombre un poco intimidante (proviene del griego: *poly* = muchos, *morph* = forma), pero en realidad es bastante poderoso porque nos permite escribir código que funciona con un tipo general y permite que la implementación específica varíe en tiempo de ejecución, todo mientras se mantiene la seguridad de tipos. La idea clave es que quien llama no necesita saber con qué tipo concreto está trabajando.

Veamos algo de código y veamos cómo funciona. Cree un archivo llamado `polymorphism.ts` y agregue el siguiente código. Esto va a ser bastante código, así que repasémoslo por partes:

```typescript
interface Animal { name: string; runMaxMiles(hours: number): number; }
```

Primero, hemos creado una interfaz que muestra un tipo `Animal`. Este tipo tiene un nombre y una firma de método de `runMaxMiles`. Obviamente, dado que se trata de una interfaz, nuestra intención es implementar esta interfaz con capacidades específicas, así que hagámoslo ahora:

```typescript
class Wolf implements Animal { name: string = ""; runMaxMiles(hours: number): number { return hours * 45; } } class Cheetah implements Animal { name: string = ""; runMaxMiles(hours: number): number { return hours * 75; } }
```

Aquí, hemos creado dos implementaciones distintas: `Wolf` y `Cheetah`. Cada una tiene una cierta distancia que puede cubrir dentro de un período de tiempo determinado, en otras palabras, millas por hora. Continuemos agregando la porción de nuestro código que usa nuestra interfaz `Animal` polimórficamente. La función a continuación selecciona un animal según la duración, luego llama a `runMaxMiles` a través de la interfaz `Animal` sin importarle qué clase concreta está detrás de ella:

```typescript
const hours = 0.5; function pickTheBestAnimalToRun(hours: number): number { let animal: Animal | undefined; if (hours >= 0.5) { animal = new Wolf(); animal.name = "wolfie"; } else { animal = new Cheetah(); animal.name = "cheetos"; } if (animal instanceof Wolf) { console.log("This is a wolf"); } if (animal instanceof Cheetah) { console.log("This is a cheetah"); } return animal.runMaxMiles(hours); } pickTheBestAnimalToRun(hours);
```

Entonces, ¿qué hemos hecho en nuestra función `pickTheBestAnimalToRun`? Primero, creamos una variable `animal` del tipo `Animal`. Luego, según las horas necesarias, seleccionamos un `Wolf` o un `Cheetah`. Esta parte de selección es realmente un patrón de fábrica (*factory pattern*): elegir qué clase concreta crear. El polimorfismo real ocurre en la parte inferior: `animal.runMaxMiles(hours)` funciona correctamente independientemente de si `animal` es un `Wolf` o un `Cheetah`, porque ambos se ajustan a la interfaz `Animal`. Si más tarde agregáramos una tercera clase, digamos `Horse implements Animal`, esta misma línea funcionaría sin cambios. Esa es la esencia del polimorfismo: el código existente permanece cerrado a la modificación pero abierto a la extensión.

El ejemplo también incluye comprobaciones `instanceof` que imprimen qué tipo concreto se seleccionó. Estos están aquí solo para registros de demostración; en el código real, el uso intensivo de `instanceof` para bifurcar en tipos concretos es en realidad lo opuesto al polimorfismo y generalmente significa que la interfaz debería estar haciendo el trabajo en su lugar:

> **Figura 2.15** – El resultado del polimorfismo

Como puede ver, nuestro código se ejecuta y la función `pickTheBestAnimalToRun` selecciona el lobo ya que nuestro valor de horas fue `0.5`. La conclusión importante es que la llamada a `runMaxMiles` funcionó a través de la interfaz `Animal` sin que quien llama necesite saber que era específicamente un `Wolf`.

Tenga en cuenta que el tipado estructural de TypeScript, que cubrimos anteriormente, significa que el polimorfismo aquí funciona por forma, no por nombre. Una clase con los miembros correctos `name` y `runMaxMiles` sería compatible con `Animal` incluso sin escribir `implements Animal;`. La palabra clave `implements` simplemente hace que el compilador verifique la forma por usted en el punto de declaración.

A continuación, aprendamos sobre los genéricos, que proporcionan otra forma de polimorfismo llamada **polimorfismo paramétrico**, donde un tipo mismo se convierte en un parámetro.

---

### Sección 6: Aprendizaje de genéricos

Los **genéricos** (*generics*) permiten que una definición de tipo incluya un tipo asociado que puede ser elegido por el usuario del tipo genérico, en lugar de ser dictado por el creador del tipo. Piense en ello como un parámetro, pero para tipos en lugar de valores. De esta manera, existen estructuras y reglas, pero todavía una cierta cantidad de flexibilidad. Los genéricos definitivamente entrarán en juego más adelante cuando programemos con React, así que aprendamos sobre ellos aquí.

Los genéricos se pueden utilizar para funciones, clases e interfaces. Veamos un ejemplo de genéricos con funciones. Cree un archivo llamado `functionGeneric.ts` y agregue el siguiente código:

```typescript
function getLength<T>(arg: T): number { if(arg.hasOwnProperty("length")) { return arg["length"]; } return 0; } console.log(getLength<number>(22)); console.log(getLength("Hello world."));
```

Tenga en cuenta que este código tiene errores, pero los resolveremos juntos. Si comenzamos por la parte superior, vemos una función llamada `getLength<T>`. Esta función utiliza un genérico, `<T>`, que le dice al compilador que dondequiera que vea el símbolo `T`, puede esperar algún tipo asociado. Ahora, nuestra implementación de función verifica si el parámetro `arg` tiene un campo llamado `length`, mediante el uso de la función `hasOwnProperty`. Esta función está integrada en JavaScript y, como puede ver, verifica si existe una determinada propiedad. Si no tiene un valor `length`, simplemente devuelve `0`. Finalmente, hacia la parte inferior, puede ver que la función `getLength` se llama dos veces: una vez para un número y otra vez para una cadena. Además, puede ver que para `number`, tiene explícitamente el indicador de tipo `<number>`, mientras que para `string`, no lo tiene. Estos dos ejemplos están ahí solo para mostrar que puede ser explícito sobre cuál es el tipo asociado, pero el compilador generalmente puede determinar qué tipo quiso decir según el uso.

Ahora bien, el primer problema con este código son los errores. Cuando `T` no está restringido, TypeScript lo trata de manera muy similar a `unknown`: no puede acceder a ninguna propiedad ni llamar a ningún método en él, porque el compilador no tiene ninguna garantía sobre qué es realmente `T`. Es por eso que tanto la llamada `hasOwnProperty` como la notación de corchetes `arg["length"]` producen errores. Entonces, actualicemos este código para eliminar estos errores.

Primero, comente el código que acabamos de escribir y agregue el siguiente código nuevo debajo de él:

```typescript
interface HasLength { length: number; } function getLength<T extends HasLength>(arg: T): number { return arg.length; } console.log(getLength<number>(22)); console.log(getLength("Hello world."));
```

Este código es bastante similar, excepto que usamos una interfaz `HasLength` para restringir qué tipos están permitidos. La restricción de tipos genéricos se realiza con la palabra clave `extends`. Al escribir `T extends HasLength`, le estamos diciendo al compilador que sea lo que sea `T`, debe heredar o ser del tipo `HasLength`, lo que efectivamente significa que debe tener la propiedad `length`. Por lo tanto, cuando se realizan las dos llamadas anteriores a `getLength`, falla para los tipos numéricos, ya que no tienen una propiedad `length`, pero funciona para `string`.

Bien, ahora veamos un ejemplo que utiliza interfaces y clases juntas. Creemos un archivo llamado `classGeneric.ts` y agreguemos el siguiente código:

```typescript
namespace GenericNamespace { interface Wheels { count: number; diameter: number; } interface Vehicle<T> { getName(): string; getWheelCount: () => T; } // more code coming here }
```

Entonces, podemos ver que tenemos una interfaz llamada `Wheels`, que proporciona información sobre las ruedas, como el conteo y el diámetro. También podemos ver que la interfaz `Vehicle` toma un genérico de tipo `T`. Probablemente pueda adivinar lo que vamos a hacer, pero continuemos agregando otro tipo, `Automobile`, y reemplacemos la línea de comentario con él:

```typescript
class Automobile implements Vehicle<Wheels> { constructor(private name: string, private wheels: Wheels){} getName(): string { return this.name; } getWheelCount(): Wheels { return this.wheels; } }
```

Vemos que la clase `Automobile` implementa la interfaz `Vehicle` con el genérico como el tipo `Wheels`, lo que da una implementación a los métodos `getName` y `getWheelCount`. Luego, finalmente, agreguemos otra clase en el namespace justo debajo de nuestra clase `Automobile` llamada `Chevy`:

```typescript
class Chevy extends Automobile { constructor() { super("Chevy", { count: 4, diameter: 18 }); } }
```

En el caso de la clase `Chevy`, no necesitamos implementar nada porque estamos heredando directamente de `Automobile` y, por lo tanto, recibiendo sus métodos sin tener que crearlos también dentro de `Chevy`. Después de definir todos estos tipos, agregue este código después de la clase `Chevy`:

```typescript
const chevy = new Chevy(); console.log("car name ", chevy.getName()); console.log("wheels ", chevy.getWheelCount());
```

Las últimas tres líneas crean una instancia de la clase `Chevy`, y luego se llama a sus métodos dentro de los console logs. Si compila y ejecuta, debería ver esto:

> **Figura 2.16** – El resultado de classGeneric.ts

Puede ver que nuestra jerarquía de herencia tiene varios niveles de profundidad, pero nuestro código puede devolver con éxito un resultado válido.

En esta sección, aprendimos sobre el uso de genéricos tanto en funciones como en tipos de clase. Los genéricos son una característica fundamental de TypeScript que encontrará en todas partes, desde colecciones y tipos de utilidad hasta envoltorios de API, y son especialmente comunes en el desarrollo de React, como veremos pronto.

---

### Sección 7: Tipos de utilidad

Los **tipos de utilidad** (*utility types*) son creados por el equipo de TypeScript y proporcionan soluciones prediseñadas para casos de uso comunes en TypeScript. En esta sección, aprenderemos sobre algunos de los tipos de utilidad más utilizados.

---

#### ReturnType\<Type\>

`ReturnType` es un tipo de utilidad muy útil, especialmente cuando se trabaja con funciones cuyos tipos de retorno no controla directamente. Como su nombre lo indica, `ReturnType<Type>` nos permite crear un tipo a partir del tipo que devuelve una función. Creemos un ejemplo. Cree el archivo `returnType.ts` y agregue este código:

```typescript
function getData() { return [ { name: "jon", age: 24, }, { name: "linda", age: 35, }, { name: "tom", age: 21, }, ]; }
```

Como puede ver, esta función devuelve datos de personas como una matriz. No tiene un tipo de retorno explícito, por lo que queremos tiparlo explícitamente. Agreguemos más código para crear ese tipo explícito. Agregue esto debajo de la función:

```typescript
type Result = ReturnType<typeof getData>;
```

Desglosemos este código. Primero, comenzamos con un alias de tipo llamado `Result`. Luego, hacemos nuestra llamada `ReturnType` y agregamos un tipo entre los paréntesis angulares. El código `typeof getData` le dice a TypeScript que obtenga el tipo de retorno de la función `getData` y luego lo asocie con `ReturnType`. `ReturnType` es un genérico. Tenga en cuenta que aprenderá más sobre `typeof` en el Capítulo 3, *Construyendo mejores aplicaciones con características de ES6+*. Esta línea de código hace que nuestro tipo `Result` se vea así:

```typescript
{ name: string; age: number; }[]
```

Observe que es un tipo de matriz, como lo indican los corchetes. A continuación, agreguemos el código que llamará a nuestra función `getData` y verá sus resultados:

```typescript
const result: Result = getData(); console.log(result);
```

Como puede ver, tenemos una variable, `result`, de tipo `Result` que recibe el valor de retorno de la función `getData`, y luego lo registramos en la consola. Si compila y ejecuta este código, el resultado se verá así:

> **Figura 2.17** – El resultado de returnType.ts

---

#### Pick\<Type, Keys\>

A veces, al tratar con cosas como una API, podemos encontrar que el tipo tiene más información de la que realmente necesitamos. Esto puede hacer que tratar con ese tipo sea innecesariamente complejo. Por lo tanto, este tipo de utilidad nos permite ser selectivos sobre qué propiedades nos importan y solo completar nuestro tipo con esas propiedades.

Creemos un ejemplo. Cree un nuevo archivo, `pick.ts`, y agregue este código:

```typescript
interface SuperComplexType { name: string; age: number; street: string; state: string; zip: string; employeeId: number; dateStarted: Date; favoriteFood: string; favoriteColor: string; favoriteSportsTeam: string; homeTown: string; corporateOfficeCity: string; }
```

Ahora, simulemos que la API a la que debemos llamar devuelve un objeto que tiene este tipo de información. Claramente, si no necesitáramos cada campo aquí, sería engorroso tener que lidiar con dicho tipo. Entonces, creemos nuestro propio tipo con solo los campos que necesitamos usando `Pick`. Agregue este código debajo de `SuperComplexType`:

```typescript
type SimpleType = Pick< SuperComplexType, "name" | "age" | "corporateOfficeCity" >; const adam: SimpleType = { name: "adam", age: 33, corporateOfficeCity: "New York", };
```

Ahora, comenzando en la línea `SimpleType`, puede ver que usamos el tipo de utilidad `Pick`, pasamos nuestro `SuperComplexType` original y luego seleccionamos cada campo que queremos en nuestro nuevo tipo. Si pasa el cursor sobre este nuevo `SimpleType`, verá que solo incluye los campos que seleccionamos. La variable `adam` se agregó solo para confirmarnos que este nuevo tipo funciona como se esperaba. Tenga en cuenta que `Pick` solo afecta al tipo en tiempo de compilación; no filtra los campos de los datos reales en tiempo de ejecución. Si la API envía los doce campos, seguirán estando allí en la memoria, pero TypeScript solo le permitirá acceder a los tres que seleccionó.

---

#### Omit\<Type, Keys\>

Ahora, si hay un tipo para incluir solo las propiedades que desea, pensaría que hay un tipo para eliminar las que no desea. Lo hay: `Omit<Type, Keys>`. Revisemos el ejemplo de `Pick` que acabamos de usar y revisémoslo para `Omit`. Cree un archivo llamado `omit.ts` y agregue este código:

```typescript
// copy SuperComplexType here type SimpleTypeOmit = Omit< SuperComplexType, "name" | "age" | "corporateOfficeCity" >;
```

Asegúrese de copiar la interfaz `SuperComplexType` en la parte superior de su archivo `omit.ts`. Si pasa el cursor sobre el tipo `SimpleTypeOmit`, le mostrará una lista de todas las propiedades dentro de `SuperComplexType` excepto las tres propiedades que incluyó en el tipo `Omit`.

Hay muchos tipos de utilidad que puede elegir para proporcionar asistentes para mejorar y optimizar su código. Estos tipos de utilidad son parte de la biblioteca estándar de TypeScript, están bien probados y se utilizan ampliamente. Por lo tanto, antes de crear su propio asistente, debe consultar la documentación y ver si ya existe un tipo adecuado y utilizarlo.

---

### Sección: Resumen

En este capítulo, aprendimos sobre el lenguaje TypeScript. Aprendimos sobre los muchos tipos diferentes que existen en el lenguaje y también sobre cómo crear nuestros propios tipos. También aprendimos a usar TypeScript para crear código orientado a objetos. Fue un capítulo grande y complejo, pero será un conocimiento útil para cuando comencemos a construir nuestra aplicación.

En el siguiente capítulo, repasaremos algunas de las características más importantes de JavaScript. También aprenderemos sobre algunas de las características más nuevas en las versiones posteriores del lenguaje. Dado que TypeScript es un verdadero superconjunto de JavaScript, es importante tener una comprensión actualizada de JavaScript para aprovechar al máximo TypeScript.
