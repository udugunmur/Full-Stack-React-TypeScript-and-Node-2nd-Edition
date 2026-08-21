# Parte 1: Fundamentos de TypeScript

## Capítulo 3: Construyendo mejores aplicaciones con características de ES6+

### Sección: Introducción

Este libro utiliza TypeScript en su totalidad. Sin embargo, esto no significa que se ignore JavaScript. La forma más fácil de entender TypeScript es pensar en él como **JavaScript++**. En otras palabras, TypeScript no reemplaza a JavaScript. Lo aumenta y mejora, agregando características como el tipado estático y las interfaces que ayudan a detectar errores antes en el desarrollo. Por lo tanto, haremos una revisión de algunas de las características más importantes del lenguaje JavaScript. Revisaremos el alcance de las variables y las palabras clave `const` y `let`. Además, entenderemos la palabra clave `this`. Analizaremos la igualdad en JavaScript, un tema complejo. Y también aprenderemos sobre las funciones de `Array` y `async`/`await`. Este conocimiento nos dará una base sólida sobre la cual podremos programar en TypeScript.

Si es completamente nuevo en JavaScript, le sugiero encarecidamente que lea este capítulo varias veces y revise cada uno de los ejemplos, para asegurarse de comprender cada concepto a fondo.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Aprendizaje de los tipos de variables de ES6 y el alcance en JavaScript
- Aprendizaje de las funciones flecha (*Arrow functions*)
- Comprensión de la igualdad en JavaScript
- Aprendizaje de las funciones de Array
- Aprendizaje de async/await
- Aprendizaje de módulos ES6

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code**.

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap3`.

Antes de continuar, configuraremos nuestro proyecto base de manera similar a lo que hicimos en el Capítulo 2, *Explorando TypeScript*:

1. Vaya a su carpeta `FullStackTypeScript` y cree una nueva carpeta llamada `Chap3`.
2. Abra VSCode y vaya a **File | Open**, y luego abra la carpeta `Chap3` que acaba de crear. Luego, seleccione **View | Terminal** y habilite la ventana de terminal dentro de su ventana de VSCode.
3. Escriba el comando `npm init` para inicializar el proyecto para npm y acepte todos los valores predeterminados.

> [!NOTE]
> Tenga en cuenta que este capítulo no utiliza TypeScript ya que es un capítulo centrado en JavaScript.

Ahora estamos listos para comenzar.

---

### Sección 1: Aprendizaje sobre la declaración de variables en ES6 y el alcance en JavaScript

En ES6, JavaScript añadió una nueva sintaxis de declaración de variables. Eliminó algunas de las características confusas de cómo funcionaban anteriormente las declaraciones de variables. En esta sección, compararemos la sintaxis de declaración de variables original con la sintaxis más nueva y comprenderemos cómo la sintaxis más nueva puede ser más clara y segura de usar.

En la mayoría de los demás lenguajes, el alcance de las variables ocurre dentro de cualquier conjunto arbitrario de llaves o declaraciones de alcance *begin/end*. Sin embargo, el alcance de las variables en JavaScript originalmente se manejaba exclusivamente mediante el cuerpo de una función o método. Esto significa que cuando se declara una variable dentro del cuerpo de una función usando la palabra clave `var`, esa variable solo es accesible dentro de ese cuerpo de función.

El texto anterior se refiere a declaraciones de variables, que son diferentes de las declaraciones de propiedades que no utilizan la palabra clave `var`. Por ejemplo:

```javascript
let obj = {
name: "jon",
age: 25
}
```

Estas propiedades obviamente también tienen como alcance el objeto, aunque no utilizan la palabra clave `var`.

Veamos un ejemplo de la forma más antigua de alcance de variables. Cree un nuevo archivo llamado `functionBody.js` y agréguele el siguiente código:

```javascript
if (true) { var val1 = 1; } function go() { var val2 = 2; } console.log(val1); console.log(val2);
```

Si ejecuta este archivo, debería ver un error: `val2` no está definido en la llamada a `console.log(val2)`, mientras que la llamada a `console.log(val1)` funciona bien. Esto parece extraño, y podría haber pensado que como `val1` se declara dentro de las llaves de la instrucción `if`, no sería accesible más adelante, pero claramente lo es. Sin embargo, por otro lado, `val2` con alcance de la función `go` no es accesible fuera de la función. Esto muestra que, en lo que respecta a la declaración de variables con `var`, son las funciones las que actúan como contenedores de alcance. Además, las declaraciones `var` se elevan (*hoisting*): el motor mueve la declaración a la parte superior de la función contenedora, razón por la cual `val1` es accesible incluso antes del bloque `if` en términos de alcance. Las palabras clave más nuevas `let` y `const` no se elevan de la misma manera; acceder a ellas antes de su declaración produce un error (un comportamiento conocido como la **zona muerta temporal** o *temporal dead zone*).

Desafortunadamente, esta característica es fuente de mucha confusión. Por ello, en ES6 se ha creado un nuevo conjunto de prefijos de declaración de variables: `const` y `let`. Revisémoslos aquí.

Las variables `const` admiten lo que se denomina **alcance a nivel de bloque** (*block-level scoping*).

El alcance a nivel de bloque es el alcance entre cualquier par de llaves. Por ejemplo, en nuestro ejemplo anterior, esa sería la instrucción `if`. Además, `const` evita que la vinculación (el nombre de la variable) sea reasignada; sin embargo, si el valor es un objeto o una matriz, su contenido aún se puede modificar.

Lo que esto significa podría ser diferente de lo que cabría esperar, así que veamos un ejemplo. Cree un nuevo archivo llamado `const.js` y agregue el siguiente código:

```javascript
const val1 = 1; val1 = 2; const val2 = []; val2.push('hello');
```

Si ejecuta este código, obtendrá un error en la línea `val1 = 2`. Sin embargo, la línea `val2.push('hello')` tendrá éxito. La razón de esto es que en el caso de `val1`, la variable en realidad se está restableciendo a un valor completamente nuevo, lo cual no está permitido al usar `const`. Sin embargo, para `val2`, la variable todavía apunta al mismo objeto matriz en la memoria; estamos modificando su contenido, no reemplazando a lo que apunta la variable.

Técnicamente, cuando hace un `push` a una matriz, el motor de JavaScript puede necesitar asignar un bloque de memoria más grande detrás de escena si se excede la capacidad interna, y copiar los datos existentes en él. Sin embargo, la referencia del objeto matriz sigue siendo la misma; `const` protege esa referencia, no la disposición de memoria subyacente. Por lo tanto, el entorno de ejecución permite `push` porque la vinculación no ha cambiado. Sin embargo, si intentáramos restablecer la variable `val2` a otra matriz o valor, fallaría.

Ahora, veamos la palabra clave `let`. Al igual que `const`, `let` también tiene alcance de bloque. Sin embargo, las variables `let` se pueden reasignar a voluntad.

Mostremos un ejemplo de `let`. Cree un archivo llamado `let.js` y agregue el siguiente código:

```javascript
let val1 = 1; val1 = 2; if(true) { let val2 = 3; val2 = 4; } console.log(val1); console.log(val2);
```

Entonces, aquí tenemos dos conjuntos de variables `let`. `val1` no tiene alcance de bloque, pero `val2` tiene alcance dentro de un bloque `if`. Tanto `val1` como `val2` se pueden restablecer después de configurarse, pero solo la llamada a `console.log(val2)` falla. Esto se debe a que `let` tiene alcance de bloque y, por lo tanto, solo es accesible desde dentro del bloque `if`.

Entonces, ¿qué método de declaración de variables utiliza? Prefiera usar `const`, ya que indica claramente que la vinculación no cambiará, lo que hace que su código sea más fácil de leer y razonar. Este tipo de inmutabilidad, incluso si es solo a nivel de vinculación, reduce los errores al evitar la reasignación accidental, que es una de las fuentes más comunes de errores sutiles en bases de código grandes. Sin embargo, si sabe que necesita poder restablecer la variable más tarde, use `let` en su lugar. Finalmente, evite usar `var`.

Hemos aprendido sobre el alcance y los tipos de variables `const` y `let`. Comprender el alcance y saber cuándo usar `const` frente a `let` es una habilidad importante para realizar desarrollo moderno en JavaScript. En el código JavaScript más nuevo, verá estas palabras clave a menudo. A continuación, revisaremos el contexto `this` y las funciones flecha.

---

### Sección 2: Aprendizaje de las funciones flecha

Las funciones flecha (*Arrow functions*) fueron una nueva incorporación a ES6. Proporcionan lo siguiente:

- Acortan la sintaxis para escribir funciones.
- Heredan el objeto `this` del padre inmediato en el momento de la declaración (es decir, alcance léxico).
- A diferencia de las funciones normales, no tienen un objeto `arguments`. El objeto `arguments` es un objeto similar a una matriz que proporciona acceso a todos los parámetros de una función.

Antes de comenzar a aprender sobre las funciones flecha, debemos hacer un desvío y comprender la palabra clave `this`.

---

#### Comprensión de la palabra clave this

En JavaScript, una función es un tipo de objeto. Es por eso que puede asignar funciones a variables y pasar funciones como parámetros a otras funciones. Entonces, hasta cierto punto, los objetos y las funciones actúan de manera similar. Además, cuando se ejecuta una función en JavaScript, tendrá lo que se denomina un **contexto de objeto** (*object context*). Este contexto de objeto es el propietario, en tiempo de ejecución, de los miembros de la función o del objeto. Al trabajar con un contexto de objeto en el código, se hace referencia a él utilizando la palabra clave `this`.

Desafortunadamente, a qué objeto se refiere el contexto del objeto a veces puede resultar confuso debido a la flexibilidad de la sintaxis de JavaScript. Por lo tanto, veamos algunos ejemplos del uso de la palabra clave `this` para ayudar a aclarar el significado de `this`.

En este primer ejemplo, creemos una función que actuará como constructor de un nuevo objeto. Cree un nuevo archivo llamado `functionAsConstructor.js` y agréguele este código:

```javascript
function MyFunction(name, age) { this.name = name; this.age = age; this.speak = function () { console.log(`My name is ${this.name}`); }; }
```

Como puede ver, creamos una función llamada `MyFunction`, y dentro de la implementación de esta función, declaramos los miembros `name`, `age` y `speak`. Pero lo hacemos anteponiéndoles la palabra clave `this`. La palabra clave `this` hace referencia al contexto del objeto, el propietario de la función, que también es el propietario de los miembros de la función.

Después de la declaración de la función, agregue el siguiente código:

```javascript
const person = new MyFunction("jon", 25); person.speak(); console.log(`My age is ${person.age}`);
```

Podemos ver que la función se utiliza como constructor en la línea `const person = new MyFunction("jon", 25)`. Al utilizar la palabra clave `new` como prefijo para nuestra función `MyFunction`, hemos creado la variable `person`, y esta variable es a lo que se refiere la palabra clave `this` dentro de la función. Si ejecuta este código, verá la siguiente salida:

> **Figura 3.1** – functionAsConstructor.js

Entonces, en JavaScript, podemos usar una función de manera similar al constructor de una clase, y cuando hacemos esto, la palabra clave `this` hace referencia a la instancia del objeto creado. Bien, pero ¿qué pasa si no queremos crear un objeto a partir de nuestra función? ¿Qué pasa cuando simplemente llamamos a las funciones directamente? ¿Qué sería `this` en ese caso?

Esa pregunta nos lleva a otro detalle de los contextos de objetos: el **contexto global**.

El contexto global se puede considerar como un `this` de nivel superior y se puede usar implícitamente, sin escribir directamente `this`. En los navegadores, el contexto global es el objeto `window`, y en Node se llama `global`. Sin embargo, en el código moderno, a menudo verá una referencia a `globalThis`, que es un intento de consolidar los diferentes nombres en un solo nombre, independientemente del entorno de ejecución utilizado.

Bien, veamos un ejemplo del uso del contexto global. Sin embargo, esta vez ejecutemos este ejemplo en el navegador. Cree un archivo `index.html` en su carpeta `Chap3` y agregue lo siguiente:

```html
<!DOCTYPE html> <html lang="en"> <head> <title>Hello</title> <script src="./parentFunction.js"></script> </head> <body> <h1>Hello, World!</h1> </body> </html>
```

Este es un archivo HTML básico, pero lo principal en lo que queremos centrarnos es en la etiqueta `script`. Puede ver que se refiere a un archivo de script llamado `parentFunction.js`, así que creemos ese archivo a continuación. Cree un nuevo archivo llamado `parentFunction.js` y agregue este código:

```javascript
function parentFunction() { console.log("This function belongs to the root level context"); this.childFunction = function () { console.log("This function is owned by", this); }; this.childFunction(); } parentFunction();
```

En este archivo, creamos una nueva función llamada `parentFunction`. Esta función comienza registrando en consola el mensaje `"This function belongs to the root level context"`. Veremos en un momento cuál es ese contexto. Pero después de ese registro, vemos que se define otra función llamada `childFunction`, y esta función se establece como un miembro de la palabra clave `this`. Y nuestra función `childFunction` también genera un registro de consola, pero notará que estamos registrando el valor de `this`. Una vez que definimos `childFunction`, usamos la palabra clave `this` para llamarla en la siguiente línea: `this.childFunction()`.

Ahora, en su explorador de archivos de VSCode, busque el archivo `parentFunction.js`, haga clic derecho sobre él y seleccione el elemento de menú "Copy Path". Luego abra su navegador y pegue la ruta copiada en la barra de direcciones URL. Si abre el depurador de su navegador, debería ver algo como esto:

> **Figura 3.2** – parentFunction.js en el navegador

Si observa la consola del depurador, debería ver los dos mensajes de registro de consola de nuestras funciones, `parentFunction` y `childFunction`. Pero también debería ver el objeto `window` mostrado. Nuevamente, en el navegador, el objeto `window` es el contexto global. Además, observe que `childFunction` es un miembro del objeto `window`, y si se desplaza hacia abajo, eventualmente verá que `parentFunction` también es un miembro del objeto `window`, ya que creamos nuestra `parentFunction` en la raíz de nuestro archivo JavaScript.

Ahora hemos visto dos métodos diferentes de usar la palabra clave `this`. El primero fue utilizando una función como constructor. Y en ese caso, vimos que la palabra clave `this` hacía referencia al objeto que fue creado por el constructor de la función `MyFunction`. El siguiente ejemplo que vimos fue ejecutar un script en el navegador que llama a una función declarada en la raíz del archivo. En este caso, `this` hacía referencia al contexto global, el objeto `window`.

Ahora, para nuestro ejemplo final, veamos cómo cambia el comportamiento cuando declaramos una función en la raíz de un archivo de módulo. Modifique el archivo `parentFunction.js` cambiando la llamada a la función `parentFunction` para que sea así: `globalThis.parentFunction()`. (Ya debería haber una línea comentada en el archivo de código fuente. Use esa línea en lugar de la original). Guarde el archivo y ejecútelo en la terminal esta vez usando Node. Debería ver esto:

> **Figura 3.3** – parentFunction.js en Node

Entonces, ¿qué pasó? En Node.js, los archivos se ejecutan como módulos CommonJS de forma predeterminada (o como módulos ES si su `package.json` tiene `"type": "module"` o el archivo usa la extensión `.mjs`). En cualquier caso, las declaraciones de funciones raíz no se aplican automáticamente al contexto global de la forma en que lo hacen en un script de navegador sin formato. Todavía podemos aplicarlas manualmente, pero el comportamiento automático de los archivos JavaScript normales del navegador no ocurre. Esta es la razón por la cual `parentFunction` no existe en `globalThis`, y por lo tanto, obtenemos un error al intentar llamarla. Si llama a `parentFunction` directamente sin anteponer `globalThis`, funcionará. Cubriremos los módulos ES6 en una sección posterior de este capítulo.

Existe un modo llamado `"use strict"` en JavaScript. En los primeros días del lenguaje rara vez se usaba, pero hoy en día es efectivamente el valor predeterminado: los módulos ES son estrictos de forma predeterminada, y a partir de TypeScript 6.0, el modo estricto también está habilitado de forma predeterminada. Cuando el modo estricto está activo y se llama a una función como una llamada independiente (no como un método, no como un constructor), `this` será `undefined` en lugar de recurrir al objeto global. Esto no afecta a las llamadas a métodos o constructores, donde `this` todavía funciona como se describió anteriormente.

---

#### Sintaxis de funciones flecha y estilos de cuerpo

Ahora que tenemos eso resuelto, veamos cómo se ve una función flecha.

Cree el archivo `arrowFunction.js` y agregue el siguiente código:

```javascript
const myFunc = (message) => { console.log(message); }; myFunc('hello');
```

Si ejecuta este código, verá que se imprime `hello`.

La sintaxis en nuestro ejemplo es algo similar a un tipo de función. Sin embargo, las funciones flecha en realidad tienen varios estilos de cuerpo. Aquí hay ejemplos de los tres estilos:

```javascript
const func = () => console.log('func'); const func1 = () => ({ name: 'dave' }); const func2 = () => { const val = 20; return val; } console.log(func()); console.log(func1()); console.log(func2());
```

Veamos cada uno de los tres estilos:

1. La primera función, `func`, muestra el caso donde solo se usa una sola línea de código en el cuerpo de la función. Sin llaves, el valor de la expresión se devuelve implícitamente (en este caso, `console.log` devuelve `undefined`, por lo que eso es lo que se obtiene de vuelta).
2. La segunda función, `func1`, muestra cuando solo hay una sola línea que devuelve un objeto literal. Los paréntesis son obligatorios aquí porque sin ellos `{` y `}` se interpretarían como un cuerpo de bloque en lugar de un objeto literal.
3. El caso final es `func2`. En este caso, se necesitan llaves porque es una declaración de varias líneas (independientemente de si retorna o no).

Las funciones flecha se utilizan ampliamente en el código moderno de JavaScript y TypeScript, por lo que es importante conocer esta característica.

---

### Sección 3: Comprensión de la igualdad en JavaScript

Los métodos de verificación de igualdad en JavaScript pueden ser un poco inesperados. En la mayoría de los lenguajes, tiene un solo operador de igualdad que generalmente se parece a este `==`, pero JavaScript tiene un operador adicional `===`.

Además de eso, JavaScript tiene un concepto conocido como "veracidad" (*truthiness*). En esta sección, entenderemos cómo funciona la igualdad en JavaScript y veremos cómo es bastante poderosa.

Antes de que podamos aprender sobre la igualdad en JavaScript, debemos entender los tipos base de JavaScript. En el JavaScript moderno, estos son los **tipos primitivos**:

- `number`
- `string`
- `boolean`
- `undefined`
- `null`
- `symbol`
- `bigint`

Estos son los **tipos complejos** (todos ellos son técnicamente objetos bajo el capó; `typeof` devuelve `"object"` para la mayoría de ellos):

- `object`
- `array`
- `function`
- `date`

Como desarrollador en activo, debería poder reconocer el significado de la mayoría de estos tipos. Tenga en cuenta que un `symbol` se utiliza generalmente como identificador o clave única. No se utiliza comúnmente y no se utilizará en este libro. Estos son los tipos fundamentales en JavaScript.

Si le confunde que JavaScript tenga tipos fundamentales, recuerde que JavaScript tiene tipado dinámico. Esto no significa que no tenga tipos; significa que los tipos se determinan en tiempo de ejecución.

En JavaScript, a diferencia de TypeScript, no hay anotaciones de tipo. Sin embargo, a veces todavía necesitamos saber qué tipo de cosa es. Podemos usar el operador `typeof` para obtener el tipo real. Por ejemplo, hacer esto:

```javascript
if (typeof thing === "string") { console.log("thing is a string"); }
```

Imprimiría `"thing is a string"` porque llamar a `typeof` devuelve el nombre del tipo. Tenga en cuenta que explicaré los operadores de igualdad de JavaScript más adelante en esta sección.

> [!WARNING]
> Llamar a `typeof` en una variable `null` devuelve `"object"`. Esto no es correcto y es un error histórico en JavaScript que no se puede solucionar por razones de compatibilidad hacia atrás. Tendrá que ser consciente de esto y evitarlo.

Bien, pero ¿qué pasa si creo mi propio tipo personalizado? ¿Cómo sabría si un objeto es de ese tipo? Todavía es posible saber si algo es de un tipo personalizado específico. Podemos hacer esto usando la palabra clave `instanceof`. Este operador realiza una comprobación booleana para verificar si una variable es una instancia de algún tipo específico. Por ejemplo:

```javascript
class MyClass {} let thing = new MyClass(); console.log(thing instanceof MyClass);
```

Este código mostrará `true` en la consola ya que `thing` es una instancia de `MyClass`.

Bien, ahora que sabemos que JavaScript tiene tipos de referencia tanto primitivos como complejos, volvamos a aprender sobre la igualdad en JavaScript. Comencemos creando un nuevo archivo `javascriptEquality.js` y agregando este código:

```javascript
function areEqual(left, right) { if (left == right) return true; return false; } const usera = { name: "jon", age: 25, }; const userb = { name: "jon", age: 25, }; console.log(`result: ${areEqual(usera, userb)}`);
```

Si comenzamos en la parte superior del código, podemos ver una definición de función llamada `areEqual`. Esta función toma dos parámetros y los compara usando el operador `==`. Si los dos parámetros se consideran iguales, devuelve `true`; de lo contrario, `false`. Bastante fácil de entender. Ahora, después de esa definición de función, vemos que se crean dos objetos utilizando lo que se llama sintaxis literal de objeto. Esto simplemente significa que sin usar una clase o función, estamos creando directamente un nuevo objeto con campos específicos en línea. Y así, creamos dos objetos: `usera` y `userb`. Y luego finalmente registramos en la consola la salida de nuestra función `areEqual` cuando se pasan los dos parámetros. Si ejecuta este código, verá `"result: false"`.

Expliquemos por qué la comparación es falsa. Si observa los valores de campo de `name` y `age` para ambos objetos, puede ver que son idénticos. Sin embargo, en JavaScript, a diferencia de otros lenguajes, no existe ningún mecanismo para definir una definición de igualdad personalizada. Por lo tanto, para los objetos de referencia, una comparación de igualdad es una comparación de memoria, es decir: "¿Los dos comparadores se refieren a la misma ubicación en la memoria?". Obviamente, en este caso, son dos ubicaciones distintas en la memoria y por lo tanto la comparación falla.

Bien, entonces, ¿qué pasaría si los dos parámetros fueran cadenas en su lugar? Actualice el código así:

```javascript
function areEqual(left, right) { if (left == right) return true; return false; } const usera = "jon"; const userb = "jon"; console.log(`result: ${areEqual(usera, userb)}`);
```

Si ejecuta este código, verá que el valor del resultado es `true`. Esto se debe a que en JavaScript, a diferencia de otros lenguajes, una cadena es un tipo primitivo. Entonces efectivamente la verificación que acabamos de hacer fue una verificación de valor.

Bien, hasta ahora nada parece demasiado extraño, pero veamos un ejemplo más. Actualice nuestro archivo `javascriptEquality.js` y cambie los valores de nuestras dos variables de esta manera:

```javascript
function areEqual(left, right) { if (left == right) return true; return false; } const usera = "25"; const userb = 25; console.log(`result: ${areEqual(usera, userb)}`);
```

Como puede ver, hemos actualizado las variables `usera` y `userb` con nuevos valores primitivos `"25"` y `25` respectivamente y ejecutamos nuestra función `areEqual` con esas variables. Pero notará algo extraño si ejecuta este archivo actualizado: el resultado es `true`. ¿Qué está pasando?

Cuando usamos el operador `==` para comparaciones, JavaScript considera que algunas variables son equivalentes, aunque los valores pueden no ser del mismo tipo. Esto se llama **igualdad débil** (*loose equality*). Detrás de escena, JavaScript realiza una **coerción de tipos**, convirtiendo los tipos para que sean iguales, con el fin de compararlos. Esta coerción de tipos implícita es lo que estamos viendo en este ejemplo: al usar el operador `==`, una cadena de `"25"` se considera equivalente al número entero `25`.

¿Pero qué pasa si quiero desactivar este comportamiento? Si desea evitar este comportamiento, utilizaría el operador `===`, el **operador de igualdad estricta**. Haga una pequeña modificación en el código de ejemplo. Cambie el operador `==` para usar `===` e intente ejecutar el archivo nuevamente. Como puede ver, el resultado ahora es `false`. El operador `===` no realiza coerción de tipos y, obviamente, una cadena no es equivalente a un número. En la práctica, siempre debe preferir `===` a menos que tenga una razón específica para permitir la coerción de tipos con `==`.

Hay más aún en la igualdad de JavaScript, y es posible que haya oído hablar de ello: *falsy* y *truthy*. En un contexto booleano, JavaScript convierte ciertos valores a `false` y otros a `true`.

Aquí hay una lista de los valores **falsy**:

- `0`
- `0n` – Cero BigInt
- `""` – Una cadena vacía
- `null`
- `undefined`
- `NaN` – No es un número válido (nota: `typeof NaN` sigue siendo `"number"`)

Aquí hay una lista de los valores **truthy**:

- `"false"` – Observe que esto es una cadena
- `"true"`
- `"0"` – Observe que esto es una cadena
- Cualquier número que no sea cero (incluidos los números negativos)
- Cualquier BigInt que no sea cero
- Cadenas no vacías
- Objetos, incluidas las matrices (*Arrays*)
- Símbolos (*Symbols*)

En la práctica, a menudo verá este tipo de variables comprobadas de esta manera:

```javascript
let val = "true"; if (val) { // do something }
```

Como puede ver, no se utiliza ningún operador de comparación porque la comprobación `if` solo se preocupa por la naturaleza veraz (*truthy*) del resultado y, por lo tanto, una comparación explícita no es necesaria.

---

### Sección 4: Características de JavaScript para escribir código más limpio

En ES6+, existen nuevos métodos para gestionar la copia de objetos, la visualización de variables y los parámetros. Estas capacidades contribuyen en gran medida a hacer que el código JavaScript sea más corto y más fácil de leer. Estas características se han convertido en una práctica estándar en el JavaScript moderno, por lo que es importante que las conozcamos y las usemos adecuadamente.

---

#### Spread, Object.assign y Array.concat

Las características de JavaScript *spread*, `Object.assign` y `Array.concat` son bastante similares. Básicamente, se trata de agregar varios objetos o matrices en un solo objeto o matriz. Sin embargo, estrictamente hablando, existen algunas diferencias.

En el caso de los objetos, existen dos formas de fusionar o concatenar objetos:

1. **Spread** – por ejemplo, `{ ...obja, ...objb }`. Al utilizar el operador de propagación (*spread*), se crea un objeto completamente nuevo con las propiedades de ambos objetos. Los originales no se modifican. Tenga en cuenta que esta es una copia superficial (*shallow copy*): si algún valor de propiedad es en sí mismo un objeto, el nuevo objeto compartirá esa misma referencia, no un clon profundo de ella. Spread también puede manejar más de dos objetos.
2. **Object.assign** – Esta función toma un objeto de destino y uno o más objetos de origen. Agrega las propiedades de los orígenes al destino y devuelve el destino. Por lo tanto, el destino se modifica:

```javascript
class A { aname = 'A'; } class B { bname = 'B'; } const a = new A(); const b = new B();
```

Entonces lo primero que hacemos es definir dos nuevas clases, `A` y `B`. Luego instanciamos instancias de cada una como variables `a` y `b`. Ahora, debajo de la variable `b`, agregue este código:

```javascript
const c = { ...a, ...b } const d = Object.assign(a, b); console.log(c); console.log(d); a.aname = 'a1'; console.log(c); console.log(d);
```

Primero, creamos un nuevo objeto, `c`, que se establece mediante el operador de propagación y fusiona los campos de los objetos `a` y `b`. Después de eso, creamos `d` a partir de la llamada a `Object.assign`. Intentemos ejecutar este código. Verá lo siguiente:

> **Figura 3.4** – spreadObj

Como puede ver, `c` tiene las propiedades `aname` y `bname`, pero es un objeto único en sí mismo. Sin embargo, `d` es en realidad el objeto `a` con las propiedades del objeto `b`, lo que se demuestra en la última impresión del objeto `d` donde vemos que la variable `aname` es igual a `a1`, ya que `a.aname` se estableció en `'a1'`.

Ahora, para fusionar o concatenar matrices, también tiene dos métodos:

- **Spread**: Al igual que el spread para objetos, fusiona las matrices y devuelve una única matriz nueva. Las matrices originales no se modifican. A diferencia de `concat`, spread funciona con cualquier iterable (como Sets o Maps), no solo con matrices.
- **Array.concat**: Crea una nueva matriz fusionando las dos matrices de origen en una sola matriz. Las matrices originales no se modifican.

Veamos un ejemplo utilizando ambos métodos. Cree un archivo llamado `spreadArray.js` y agregue el siguiente código:

```javascript
const a = [1,2,3]; const b = [4,5,6];
```

Primero, creamos dos matrices `a` y `b`.

```javascript
const c = [...a, ...b]; const d = a.concat(b);
```

A continuación, creamos dos nuevas matrices `c` y `d` que son cada una una fusión de las matrices originales `a` y `b`.

```javascript
console.log('c before', c); console.log('d before', d);
```

Ahora hemos registrado en la consola las matrices `c` y `d` para confirmar que efectivamente contienen los elementos relevantes de las matrices a partir de las cuales se crearon. Entonces, en este caso, ambas matrices deberían tener los elementos `1, 2, 3, 4, 5` y `6`.

```javascript
a.push(10); console.log('a', a); console.log('c after', c); console.log('d after', d);
```

Ahora, en este conjunto final de código, insertamos un valor adicional en la matriz `a` para ver si las matrices `c` y `d` se verán afectadas, ya que esas dos matrices se derivaron en parte de la matriz `a`. Compilemos y ejecutemos este código como lo hicimos antes y veamos qué obtenemos:

> **Figura 3.5** – spreadArray

Verá que `a.push(10)` no tiene ningún efecto en los registros de consola de `'c after'` y `'d after'`, aunque las matrices `c` y `d` se crearon a partir de la matriz `a`. Esto muestra que tanto el spread como el concat para matrices crean nuevas matrices.

---

#### Desestructuración

La **desestructuración** (*destructuring*) es la capacidad de seleccionar arbitrariamente propiedades miembro de un objeto. Tenga en cuenta que esta es una característica de uso muy frecuente en el desarrollo moderno de JavaScript.

Veamos un ejemplo de desestructuración de objetos. Cree un nuevo archivo llamado `destructuring.js` y agréguele el siguiente código:

```javascript
function getEmployee(id) { return { name: 'John', age: 35, address: '123 St', country: 'United States' } } const { name: fullName, age } = getEmployee(22); console.log('employee', fullName, age);
```

Imaginemos por un momento que la función `getEmployee` va a un servidor y recupera la información de un empleado por `id`. Ahora, como puede ver, el objeto empleado tiene muchos campos, y quizás no todos los que llamen a la función necesitarán todos los campos. Entonces, usamos la desestructuración de objetos para seleccionar solo los campos que nos importan. En este caso, `name` y `age`. Tenga en cuenta que, además, también le damos al nombre del campo un alias de `fullName` usando los dos puntos.

La desestructuración también es posible para matrices. Agreguemos el siguiente código a este archivo:

```javascript
function getEmployeeWorkInfo(id) { return [ id, 'White St', 'France' ] } const [id, officeAddress] = getEmployeeWorkInfo(33); console.log('employee', id, officeAddress);
```

En el caso de este fragmento de código, la función `getEmployeeWorkInfo` devuelve una matriz de datos sobre la ubicación de trabajo del empleado, pero la devuelve como una matriz. Por lo tanto, también podemos desestructurar una matriz, pero tenga en cuenta que el orden de los elementos sí importa en el momento de la desestructuración. Veamos los resultados de ambas funciones. Ejecute el archivo de script. Verá los siguientes resultados para ambas funciones:

> **Figura 3.6** – Desestructuración

Como puede ver, ambas funciones han devuelto los datos relevantes correctos y solo esos datos.

---

#### Parámetros Rest

**Rest** es una característica que le permite hacer referencia a un conjunto indefinido de parámetros con una palabra clave, la sintaxis `...` (tres puntos). Todos los parámetros rest son matrices y, por lo tanto, tienen acceso a todas las funciones de matriz. La palabra clave rest se refiere a "el resto de los elementos" y no a "pausa" o "detener". Esta sintaxis permite una mayor flexibilidad al crear la firma de su función, ya que le permite a quien la llama determinar cuántos parámetros desea pasar. Tenga en cuenta que solo el último parámetro puede ser un parámetro rest. He aquí un ejemplo del uso de rest. Cree un archivo llamado `rest.js` y agregue el siguiente código:

```javascript
function doSomething(a, ...others) { console.log(a, others, others[others.length - 1]); } doSomething(1,2,3,4,5,6,7);
```

La función `doSomething` recibe dos parámetros: la variable `a` y el parámetro rest llamado `others`. Luego escribe una entrada de registro donde se imprimen el parámetro `a`, el parámetro rest (que nuevamente es una matriz de parámetros) y el último elemento del parámetro rest. Si ejecuta este código, obtendrá lo siguiente:

> **Figura 3.7** – Rest

---

#### Encadenamiento opcional

Veamos el **encadenamiento opcional** (*optional chaining*). Esta característica nos permitirá escribir código más simple, pero también evitará una pequeña clase de errores relacionados con objetos `null`/`undefined` inesperados. Creemos un archivo llamado `optionalChaining.js` y agreguemos el siguiente código:

```javascript
class Wheels { count; constructor(count) { this.count = count; } wheelsCount = function () { return this.count; }; }
```

Hemos creado una nueva clase `Wheels` y la hemos configurado con una propiedad `count`, que indica el número de ruedas, y una función llamada `wheelsCount`, que devuelve el valor de `count`. A continuación, agregamos una nueva clase llamada `Vehicle` de esta manera:

```javascript
class Vehicle { wheels; constructor(count) { if (count > 0) { this.wheels = new Wheels(count); } } }
```

La clase `Vehicle` contiene una propiedad llamada `wheels`. Tenga en cuenta que se supone que esta propiedad es del tipo `Wheels`, pero, por supuesto, como esto es JavaScript, no podemos establecer explícitamente el tipo. Pero el fragmento de código más importante es el constructor. Observe que si el parámetro del constructor `count` no es mayor que 0, nunca establecemos el valor de `wheels`, lo que significaría que en este escenario `wheels` sería `undefined`. Tenga esto en cuenta a medida que continuamos revisando este ejemplo. Ahora agreguemos una clase final:

```javascript
class Automobile extends Vehicle { constructor(count) { super(count); } }
```

Hemos creado una nueva clase llamada `Automobile`, que extiende el tipo `Vehicle`, heredando así sus miembros. Tenga en cuenta que el constructor de `Automobile` también pasa el conteo de ruedas al tipo base usando `super`. Ahora intentemos ejecutar algo que podría ser `undefined`. Escriba estas dos líneas:

```javascript
let car = undefined; console.log("wheels ", car.wheels);
```

Ahora, observe que nuestra variable `car` está configurada en `undefined`, pero en la siguiente línea, intentamos acceder a ella para llegar a su objeto `wheels`. Si ejecuta este código ahora, fallará con un error: `"TypeError: Cannot read properties of undefined (reading 'wheels')"`. Bien, entonces, ¿qué podemos hacer? En realidad es bastante fácil, simplemente agregue el signo `?` inmediatamente después de la variable `car` antes del punto de esta manera: `car?.wheels`. Debería ver `wheels undefined` como resultado. Bien, intentemos un ejemplo más para ver el encadenamiento opcional de varios niveles. Agregue este código:

```javascript
car = new Automobile(undefined); console.log("wheel count ", car.wheels?.wheelsCount());
```

Si miramos este código, podemos ver que ahora establecemos nuestra variable `car` en un valor real. Sin embargo, debido a que pasamos `undefined` a nuestra clase (nuevamente JavaScript no tiene anotaciones de tipo, por lo que no hay nada que nos impida hacer esto), sabemos, según nuestro código original, que la propiedad `wheels` se dejará como `undefined`. Ahora, intente ejecutar el código nuevamente y debería ver este error: `"TypeError: Cannot read properties of undefined (reading 'wheelsCount')"`.

Nuevamente, debido a que nuestra propiedad `wheels` nunca se estableció en una instancia de `Wheels`, actualmente es `undefined`. Esto provoca un error al llamar al método `wheelsCount` ya que `wheels` no tiene un valor. Si agrega un `?` inmediatamente después de `wheels` y antes del punto, ahora debería ver esto:

> **Figura 3.8** – optionalChaining.js

Intente agregar un valor real al constructor de `Automobile`, como `4`, para ver algunos resultados normales.

---

#### Fusión nula y OR lógico

La **fusión nula** (*Nullish Coalescing*) es una forma de manejar valores `null` o `undefined` de manera sucinta. Básicamente es una versión más corta del operador ternario, pero específica para valores potenciales `null` o `undefined`. Es bastante sencillo de usar y se ve así:

```javascript
const val1 = undefined; const val2 = 10; const result = val1 ?? val2; console.log(result);
```

Los signos de interrogación dobles funcionan de izquierda a derecha. La declaración significa: si `val1` no es `null` o `undefined` y tiene un valor real, entonces devuelve ese valor. Sin embargo, si `val1` no tiene un valor, devuelve `val2`. Entonces, en este caso, compilar y ejecutar daría como resultado que se escriba `10` en la consola.

Quizás se pregunte si esto es lo mismo que el operador `||` (**OR Lógico**). Es algo similar, pero el operador OR Lógico está menos restringido. El operador `||` está comprobando comparaciones de falsedad (*falsy*). Por lo tanto, incluso si el valor del lado izquierdo no es `null` o `undefined`, pero sigue siendo *falsy* (como `0` o `""`), se devolverá el valor del lado derecho.

---

### Sección 5: Aprendizaje de las funciones de Array

En esta sección, revisaremos los muchos métodos disponibles para manipular matrices en ES6. Es una sección muy importante ya que tendrá que lidiar con matrices con frecuencia en la programación de JavaScript, y el uso de estos métodos optimizados para el rendimiento es preferible a crear los suyos propios. El uso de estos métodos estándar también hace que el código sea más consistente y legible para otros desarrolladores de su equipo. Aprovecharemos estos métodos ampliamente tanto en nuestro desarrollo de React como de Node. Empecemos.

---

#### Función find

`find` le permite obtener la primera instancia de un elemento de una matriz que coincida con sus criterios de búsqueda. Veamos un ejemplo sencillo. Cree `find.js` y agregue el siguiente código:

```javascript
const items = [ { name: 'jon', age: 20 }, { name: 'linda', age: 22 }, { name: 'jon', age: 40} ] const jon = items.find((item) => { return item.name === 'jon' }); console.log(jon);
```

Entonces, tenemos una matriz de objetos llamada `items`, y como esto es una matriz, podemos llamar al método `find` sobre ella. Si mira el código de `find`, puede ver que toma una función flecha como parámetro, y la función busca un elemento con el nombre de `jon`. Los criterios de filtro los decide usted. Por lo tanto, cualquiera que sea el método que decida para encontrar un elemento, si la verificación de veracidad del elemento es verdadera, `find` devolverá ese elemento. Observe también que en la matriz `items`, hay dos elementos llamados `jon`. Ejecutemos este código y veamos cuál regresa. Después de ejecutar el script, debería ver el siguiente resultado:

> **Figura 3.9** – Find

Puede ver en la salida que se devuelve el primer elemento `jon` encontrado. Así es como funciona `find`; siempre devuelve solo un elemento: el primero que se encuentra en la matriz. Y en caso de que no se encuentre nada, `find` devolverá `undefined`.

---

#### Función filter

`filter` es similar a `find`, excepto que devuelve todos los elementos que coinciden con un criterio de búsqueda. Creemos un nuevo archivo llamado `filter.js` y agreguemos el siguiente código:

```javascript
const filterItems = [ { name: 'jon', age: 20 }, { name: 'linda', age: 22 }, { name: 'jon', age: 40} ] const results = filterItems.filter((item, index) => { return item.name === 'jon' }); console.log(results);
```

En el caso de este ejemplo, tenemos otra matriz de objetos llamada `filterItems`. Y nuevamente, como es una matriz, podemos llamar al método `filter` directamente sobre ella. La función `filter` toma una función como parámetro, pero esta función también puede tomar un segundo parámetro opcional que representa el número de índice del elemento en la matriz. Ahora bien, la función que le pasamos a la función `filter` se parece casi idéntica a `find`. Sin embargo, para `filter`, se devuelven todas las coincidencias, como se muestra aquí:

> **Figura 3.10** – Filter

La salida confirma que se devuelven ambos elementos `jon` ya que ambos coinciden con los criterios de filtro. Tenga en cuenta que `filter` itera a través de cada elemento de la matriz (índices 0, 1, 2 en este caso), a diferencia de `find`, que se detiene en la primera coincidencia. Si no se encuentran coincidencias, `filter` devuelve una matriz vacía (`[]`), no `undefined`, lo cual es una diferencia importante con respecto a `find`.

---

#### Función map

La función `map` es una de las funciones de matriz más importantes que debe conocer. Aparece con frecuencia en la creación de componentes de React, donde se utiliza para crear una colección de elementos de componentes a partir de una matriz de datos. Cree un nuevo archivo llamado `map.js` y agregue el siguiente código:

```javascript
const employees = [ { name: 'tim', id: 1 }, { name: 'cindy', id: 2 }, { name: 'rob', id: 3 }, ] const elements = employees.map((item, index) => { return `<div>${item.id} - ${item.name}</div>`; }); console.log(elements);
```

Como puede ver, la función `map` tiene un único parámetro de función, y esa función tiene una firma de dos parámetros, `item` e `index` (puede llamarlos como desee, pero el orden importa), y asigna valores de retorno personalizados a cada elemento de la matriz. Para ser claros, `return` significa empujar cada elemento a una nueva matriz. No significa retornar y dejar de ejecutar la iteración. Si ejecutamos el código, da como resultado la siguiente cadena DOM:

> **Figura 3.11** – Map

Como puede ver, devuelve una matriz de cadenas, donde cada cadena representa una conversión de los elementos originales de la matriz `employees`. Esta función puede ser de hecho la función de matriz de ES6 más utilizada, por lo que es muy importante que comprenda cómo funciona. Intente modificar el código y practique su uso con diferentes tipos de elementos de matriz.

---

#### Función reduce

La función `reduce` es un agregador que toma cada elemento de una matriz y, según una lógica personalizada, crea un único valor final. Veamos un ejemplo. Cree un archivo `reduce.js` y agregue el siguiente código:

```javascript
const allTrucks = [ 2,5,7,10 ] const initialCapacity = 0; const allTonnage = allTrucks.reduce((totalCapacity, currentCapacity) => { totalCapacity = totalCapacity + currentCapacity; return totalCapacity; }, initialCapacity); console.log(allTonnage);
```

En este ejemplo, imaginemos que necesitamos calcular la capacidad total de tonelaje que una empresa de transporte puede transportar con todos sus camiones. Entonces, `allTrucks` enumera el tonelaje de cada uno de sus camiones. Luego, usamos `allTrucks.reduce` para obtener la capacidad total de todos los camiones. La variable `initialCapacity` se utiliza como el valor inicial del acumulador, que actualmente está establecido en 0. Si omite este segundo argumento, `reduce` utiliza el primer elemento de la matriz como valor inicial y comienza a iterar desde el segundo, lo que arrojará un error en una matriz vacía, por lo que es una buena práctica proporcionarlo siempre. Luego, cuando registramos el valor final, vemos lo siguiente:

> **Figura 3.12** – Reduce

La capacidad total de todos los camiones es `24`, ya que la suma de la capacidad de cada camión es 24. Observe que la lógica del reductor puede ser cualquier cosa; no tiene que ser una suma. Podría ser una resta o cualquier otra lógica que pueda necesitar. El punto central es que al final tendrá un solo valor o resultado de objeto. Por eso se llama `reduce`.

---

#### Funciones some y every

Estas funciones están diseñadas para probar ciertos criterios. Por lo tanto, solo devuelven `true` o `false`. `some` comprueba si algún elemento de una matriz cumple ciertos criterios, y `every` comprueba si todos los elementos cumplen un determinado criterio. Echemos un vistazo a ambas. Cree un archivo llamado `someEvery.js` y agregue el siguiente código:

```javascript
const widgets = [ { id: 1, color: 'blue' }, { id: 2, color: 'yellow' }, { id: 3, color: 'orange' }, { id: 4, color: 'blue' }, ] console.log('some are blue', widgets.some(item => { return item.color === 'blue'; })); console.log('every one is blue', widgets.every(item => { return item.color === 'blue'; }));
```

El código es bastante sencillo; podemos ver que solo algunos de los objetos en la matriz `widgets` son azules. Si ejecuta este código, verá el siguiente resultado:

> **Figura 3.13** – someEvery

Como puede ver, los resultados son válidos para cada prueba.

En esta sección, aprendimos sobre varias funciones clave de matriz en JavaScript. Definitivamente utilizaremos muchas de estas funciones en nuestro propio código más adelante cuando construyamos nuestra aplicación.

En la siguiente sección, discutiremos `async`/`await`. Esta característica ha experimentado una adopción muy rápida por parte de la comunidad de desarrolladores de JavaScript.

---

### Sección 6: Aprendizaje sobre async/await

Antes de explicar `async` y `await`, expliquemos qué es el código asíncrono.

En la mayoría de los lenguajes, el código suele ser **síncrono**, lo que significa que las instrucciones se ejecutan una tras otra. Si tiene las instrucciones A, B y C, la instrucción B no se puede ejecutar hasta que se complete la instrucción A, y la instrucción C no se puede ejecutar hasta que se complete la instrucción B. Sin embargo, en la programación **asíncrona**, si la instrucción A es asíncrona, comenzará, pero inmediatamente después de eso, comenzará la instrucción B. Entonces, la instrucción B nunca espera a que A se complete antes de ejecutarse. Esto es excelente para el rendimiento, pero hace que el código sea más difícil de leer y depurar. `async`/`await` en JavaScript intenta abordar algunas de estas dificultades.

Por lo tanto, la programación asíncrona proporciona un rendimiento más rápido porque las instrucciones se pueden ejecutar sin tener que esperarse unas a otras. Sin embargo, para comprender la programación asíncrona, primero debemos comprender los *callbacks*.

Los *callbacks* son una característica central de la programación en Node desde sus inicios. Veamos un ejemplo de *callbacks*. Cree un nuevo archivo llamado `callback.js` e ingrese el siguiente código:

```javascript
function letMeKnowWhenComplete(size, callback) { var reducer = 0; for (var i = 1; i < size; i++) { reducer = Math.sin(reducer * i); } callback(); } letMeKnowWhenComplete(100000000, function() { console.log('Great it completed.'); });
```

Si miramos este código, podemos ver que la función `letMeKnowWhenComplete` tiene dos parámetros. El primero indica el número de iteraciones que se deben realizar para un cálculo matemático y el segundo es el *callback* real. Como puede ver en el código, `callback` es una función que se ejecuta una vez que se completa el trabajo matemático, de ahí el nombre. Para ser precisos, un *callback* en sí mismo no es asíncrono; la asincronía proviene de cualquier mecanismo que lo invoque (un temporizador, una llamada de red, una lectura de archivo, etc.). Sin embargo, las devoluciones de llamada proporcionan una forma de ejecutar trabajo secundario una vez que se completa el trabajo principal, que es el patrón sobre el que se basan las características asíncronas posteriores.

Antes de que `async`/`await` llegara a JavaScript, en realidad ya existía una forma de hacer asincronía. La primera capacidad que recibió JavaScript para realizar ejecución asíncrona fue con las funciones `setTimeout` y `setInterval`. Estas funciones son simples; toman un *callback* que se ejecuta solo después de un cierto tiempo especificado. En el caso de `setInterval`, la única diferencia es que se repite. La razón por la que estas funciones son verdaderamente asíncronas es que cuando se ejecuta un temporizador, se ejecuta fuera de la pila de llamadas (*callstack*) actual. Una pila de llamadas es la secuencia de código y datos que se ejecutan para el hilo actual. En el caso de JavaScript, tiene un solo hilo, por lo que los temporizadores generalmente los ejecuta el motor del navegador en nombre de JavaScript, y luego el resultado regresa al hilo principal de JavaScript, nuevamente, la pila de llamadas. Veamos un ejemplo sencillo. Cree un nuevo archivo llamado `setTimer.js` e ingrese el siguiente código:

```javascript
// 1 console.log('Let\'s begin.'); // 2 setTimeout(() => { console.log('I waited and am done now.'); }, 3000); // 3 console.log('Did I finish yet?');
```

Repasemos este código. He añadido comentarios para separar las secciones principales. Primero, bajo el comentario 1, tenemos un mensaje de registro que indica que este código está comenzando. Luego, bajo el comentario 2, tenemos `setTimeout`, que ejecutará nuestro callback de función flecha después de esperar 3 segundos. El callback registra que finalizó. Después de `setTimeout`, vemos otro mensaje de registro, bajo el comentario 3, preguntando si el temporizador ya ha terminado. Ahora, cuando ejecute este código, sucederá algo inesperado, como se muestra en la siguiente figura:

> **Figura 3.14** – setTimer

El último mensaje de registro que pregunta `Did I finish yet?` se ejecutará primero, y luego se completará el registro de `I waited and am done now.'`. ¿Por qué es eso?

`setTimeout` es una función asíncrona, por lo que cuando se ejecuta, permite que cualquier código escrito después de ella se ejecute de inmediato (aunque `setTimeout` aún no haya terminado). Eso significa que en este caso, el registro en el comentario 3 en realidad se ejecuta antes del callback en el comentario 2. Entonces, si imaginamos que el comentario 3 tenía algún código importante que debía ejecutarse de inmediato, sin esperar al comentario 2, podemos ver cómo el uso de una llamada asíncrona sería útil para el rendimiento. Ahora, combinemos nuestra comprensión de los callbacks y las llamadas asíncronas y echemos un vistazo a las **Promesas** (*Promises*).

Antes de `async`/`await`, el código asíncrono se lograba mediante Promesas. De hecho, `async`/`await` es simplemente azúcar sintáctico sobre las Promesas de JavaScript. Una Promesa es un objeto que puede notificar la finalización del trabajo en un momento futuro indeterminado. Un ejemplo de código con Promesas sería algo como este ejemplo.

Cree un archivo llamado `promise.js` y agregue el siguiente código:

```javascript
const myPromise = new Promise((resolve, reject) => { setTimeout(() => { //resolve('I completed successfully'); reject('I failed'); }, 500); }); myPromise .then(done => { console.log(done); }) .catch(err => { console.log(err); });
```

Al escribir JavaScript, es posible que algún trabajo tarde mucho tiempo en completarse o que no se sepa cuándo se completará. Una Promesa permite realizar este tipo de trabajo y el código que espera los resultados puede ser notificado automáticamente más tarde. Veamos cómo funciona este ejemplo de Promesa.

En este código, primero creamos un objeto `Promise` e internamente usamos un temporizador asíncrono para ejecutar una instrucción después de 500 milisegundos. En el primer intento, fallamos deliberadamente el temporizador llamando a `reject`, y esto hace que el código debajo de la definición de la Promesa vaya al controlador `catch`, ya que se trata de una condición de error. Ahora, si comentamos `reject` y luego descomentamos `resolve`, el código inferior irá al controlador `then`. Claramente, este código funciona, pero si imagina una Promesa mucho más compleja, con muchas declaraciones `then`, o incluso muchas Promesas, las cosas se vuelven cada vez más complejas de leer y entender.

Aquí es donde `async`/`await` puede ayudar. Hace dos cosas principales: limpia el código y lo hace más simple y pequeño, y también hace que el código sea más fácil de seguir ya que parece código síncrono. Veamos un ejemplo. Cree un nuevo archivo llamado `async.mjs` (observe que la extensión del archivo es `mjs`) y agregue el siguiente código:

```javascript
async function delayedResult() { return new Promise((resolve, reject) => { setTimeout(() => { resolve('I completed successfully'); }, 500); }); } const result = await delayedResult(); console.log(result);
```

No ejecute este script todavía. Repasémoslo primero. Este código tiene una función llamada `delayedResult`, que, como puede ver, tiene el prefijo `async` delante. Anteponer `async` a una función le dice al entorno de ejecución que esta función devolverá una Promesa y, por lo tanto, debe manejarse de forma asíncrona.

Para poder ejecutar este script tal como está, debe configurar el archivo como un módulo ES6 dándole una extensión `.mjs` o agregando `"type": "module"` a su `package.json`. Esto se debe a que el código realiza una llamada a `await`, al llamar a `delayedResult`, en la raíz del archivo. Además, algunas versiones anteriores de JavaScript no admiten `await` a nivel de raíz y requieren un contenedor de función invocado inmediatamente, que se ve así:

```javascript
(async function execAsyncFunc() { const result = await delayedResult(); console.log(result); })();
```

La función llamada `execAsyncFunc` se declara y ejecuta simultáneamente. Este tipo de función contenedora se llama **Expresión de Función Invocada Inmediatamente** (*Immediately Invoked Function Expression* o IIFE).

Ahora, continuando, la llamada a la función `await delayedResult()` le dice al entorno de ejecución que estamos ejecutando una función asíncrona, por lo que el entorno de ejecución debe esperar en nuestro nombre y luego, una vez que se complete la llamada, continuar y darnos el valor de retorno real. Si ejecutamos este código ejecutando `node async.mjs` (asegúrese de incluir la extensión), vemos lo siguiente:

> **Figura 3.15** – Async

Como puede ver, la variable `result` contiene la cadena `I completed successfully` en lugar de la Promesa que normalmente devuelve `delayedResult`. Esta sintaxis es claramente mucho más corta y más fácil de leer que tener muchas declaraciones `then` y `catch` de Promesas anidadas.

Debido a que `async`/`await` es tan importante, veamos un ejemplo más. Hagamos una llamada a un recurso de red para obtener algunos datos. Usaremos la **API Fetch**. La API Fetch es el cliente nativo para realizar llamadas HTTP en JavaScript. Cree un nuevo archivo, `fetch.mjs`, e ingrese este código:

```javascript
const url = 'https://pokeapi.co/api/v2/pokemon/ditto/'; const response = await fetch(url); if(response.ok) { const result = await response.json(); console.log(result); } else { console.log('Failed to get anything'); }
```

Observe, en este ejemplo, el flujo de código natural y fácil de leer. Como puede ver, estamos utilizando la API Fetch, que nos permite realizar llamadas de red asíncronas. Si se pregunta qué son estos datos, la URL apunta a una API pública para personajes de Pokémon que no requiere autenticación. La primera llamada a `await` es para la llamada de red real en sí. Una vez completada esa llamada, se realiza una verificación de éxito utilizando `response.ok`. Si tiene éxito, se realiza otra llamada a `await` para convertir los datos al formato JSON. Cada llamada a `await` bloquea el código en ese punto hasta que la función se completa y regresa, pero no bloquea el hilo principal.

Si ejecuta este código nuevamente con la extensión `mjs`, verá datos como este:

> **Figura 3.16** – fetch

Cuando se ejecutó este código, probablemente notó un pequeño retraso antes de que se completara el código. Esto muestra que el código necesitaba esperar hasta que la llamada de red regresara con los datos reales.

En esta sección, aprendimos qué es la programación asíncrona en JavaScript. También analizamos las Promesas, la base de la programación asíncrona en JavaScript, y `async`/`await`, que nos proporciona un medio para optimizar nuestro código asíncrono. Verá que `async`/`await` se usa intensamente tanto en el desarrollo de React como de Node.

---

### Sección 7: Aprendizaje sobre módulos ES6

Los **módulos ES6** son la forma moderna de crear piezas de código compartibles en JavaScript. En esta sección, revisaremos cómo usar módulos para separar el código de nuestra aplicación y hacerlo más encapsulado y compartible.

Existe un estilo más antiguo de creación de módulos llamado **CommonJS**. Este método de declaración de módulo utiliza la palabra clave `require` para importar miembros de otros módulos y la sintaxis `module.exports` se utiliza para exportar los miembros de un módulo. Poco a poco está siendo reemplazado por los módulos ES6, pero aún verá que se utiliza, por lo que debe tenerlo en cuenta.

Un módulo ES6 es un archivo que puede exponer sus miembros, permitiendo que otros archivos utilicen sus datos y funcionalidad. Veamos un ejemplo sencillo de módulo. Cree un archivo llamado `module.mjs` (observe la extensión `mjs`) e ingrese este código:

```javascript
export let currentUser = { name: "jon", age: 20, }; export default function hello() { console.log("hello world"); }
```

En este ejemplo, mostramos dos métodos para exponer los miembros de nuestro módulo. El primer método utiliza la palabra clave `export` para exponer nuestra variable `currentUser` de modo que sea legible y modificable fuera de este módulo. La segunda llamada a `export` se conoce como una **exportación predeterminada** (*default export*) y representa la exportación principal de este módulo, que en este caso es una función llamada `hello`.

Ahora creemos otro archivo llamado `importer.mjs` para intentar usar estas exportaciones. Cree ese archivo e ingrese este código:

```javascript
import Greeting from "./module.mjs"; Greeting();
```

Para explicar cómo funcionan los módulos, quería comenzar en el orden inverso de nuestro código. Como puede ver, tenemos nuestra exportación predeterminada, a la que he llamado `Greeting`. Hice esto para mostrar que la exportación predeterminada se puede importar con el nombre que queramos. Si ejecuta el archivo `importer.mjs`, debería ver `"hello world"` impreso en la consola. Ahora importemos nuestro `currentUser`. Edite la línea de importación así:

```javascript
import Greeting, { currentUser } from "./module.mjs";
```

Como puede ver, he añadido una sección después de la importación predeterminada `Greeting` para obtener nuestra variable `currentUser`. Así es como deben importarse todas las exportaciones no predeterminadas, entre llaves. Continuemos actualizando el archivo `importer.mjs` de esta manera:

```javascript
import Greeting, { currentUser } from "./module.mjs"; Greeting(); export function print1() { currentUser.age = 21; console.log("currentUser age", currentUser.age); }
```

Entonces, hemos añadido una nueva función `print1`, debajo de la llamada a `Greeting()` y estamos cambiando el campo `age` de `currentUser` a 21. Ahora creemos otro archivo llamado `importer2.mjs` e ingresemos este código:

```javascript
import { currentUser } from "./module.mjs"; export function print2() { console.log("currentUser age", currentUser.age); }
```

Como puede ver, también importamos la variable `currentUser` y creamos una función llamada `print2`, esta vez. Bien, casi listo, creemos solo un archivo más llamado `importer3.mjs` así:

```javascript
import { print1 } from "./importer.mjs"; import { print2 } from "./importer2.mjs"; print1(); print2();
```

Así que este módulo ahora está tomando nuestras dos funciones `print1` y `print2` para demostrar otra característica de las exportaciones de módulos. Cuando exportamos un objeto desde nuestro módulo, ese módulo solo es evaluado una vez por el entorno de ejecución, por lo que el objeto exportado existe como la misma instancia compartida en toda la aplicación, independientemente de cuántos módulos diferentes lo importen. Entonces, si ejecuta el módulo `importer3.mjs`, debería ver esto:

> **Figura 3.17** – importer3.mjs

Como puede ver después de `"hello world"`, se ejecuta nuestra primera función `print1`, que cambia el valor del campo `age` de `currentUser` y muestra ese valor. A continuación, se ejecuta nuestra función `print2`, que simplemente muestra ese valor de `age`, y dado que el módulo solo se evaluó una vez, ambos archivos comparten la misma instancia de `currentUser`, por lo que imprime 21 nuevamente.

Un par de cosas adicionales a tener en cuenta al trabajar con módulos: las funciones y variables a nivel de raíz tienen como alcance el módulo y no el alcance global (es decir, `globalThis`). Por lo tanto, si busca su función de nivel raíz en el objeto `globalThis`, no estará allí. Esto tiene sentido ya que un módulo está destinado a encapsular sus miembros y no necesariamente a hacerlos disponibles globalmente.

---

### Sección: Resumen

En este capítulo, analizamos algunas de las características más utilizadas en el desarrollo de JavaScript. Es muy importante comprender estas características, ya que se utilizan ampliamente en el desarrollo moderno de JavaScript, React y Node.

En el próximo capítulo, comenzaremos a profundizar en el desarrollo de aplicaciones de una sola página (*Single Page Applications*) con React. Comenzaremos a utilizar muchas de las características que aprendimos en este capítulo.
