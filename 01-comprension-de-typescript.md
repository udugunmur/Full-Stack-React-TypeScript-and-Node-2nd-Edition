# Parte 1: Fundamentos de TypeScript

## Capítulo 1: Comprensión de TypeScript

### Sección: Introducción

**JavaScript** es uno de los lenguajes más utilizados y potentes. Según el informe **Octoverse 2025** de GitHub, JavaScript sigue siendo uno de los seis lenguajes principales utilizados por casi el 80% de los nuevos repositorios en GitHub. Sin embargo, se ha producido un cambio importante: en agosto de 2025, **TypeScript** superó tanto a Python como a JavaScript para convertirse en el lenguaje más utilizado en GitHub por número de colaboradores, creciendo en más de 1 millón de colaboradores año tras año con una tasa de crecimiento del 66.63%. GitHub calificó esto como el cambio de lenguaje más significativo en más de una década.

En este capítulo, aprenderemos sobre el lenguaje TypeScript, por qué fue creado y qué valor aporta a los desarrolladores de JavaScript. Conoceremos la filosofía de diseño que utilizó Microsoft al crear TypeScript y cómo estas decisiones de diseño agregaron características importantes para el desarrollo de grandes aplicaciones.

También veremos cómo TypeScript mejora y potencia JavaScript. Compararemos la forma de escribir código en JavaScript con la forma en que se escribe código en TypeScript.

TypeScript cuenta con una gran cantidad de características importantes que benefician a los desarrolladores. Entre las principales se encuentran el **tipado estático** y las capacidades de **Programación Orientada a Objetos (POO)**. Estas características pueden ayudar a crear código de mayor calidad y más fácil de mantener.

Al final de este capítulo, comprenderá cómo TypeScript proporciona características adicionales sobre JavaScript y hace que escribir aplicaciones grandes y complejas sea más fácil y menos propenso a errores.

En este capítulo, vamos a cubrir los siguientes temas principales:

- ¿Qué es TypeScript?
- ¿Por qué es necesario TypeScript?
- Programación orientada a objetos

---

> [!NOTE]
> **Su compra incluye una copia gratuita en PDF + extras exclusivos**
> 
> Su compra incluye una copia en PDF sin DRM de este libro, una prueba de 7 días de la biblioteca Packt+ (no se requiere tarjeta de crédito) y extras exclusivos adicionales. Consulte la sección de beneficios gratuitos con su libro en el Prefacio para desbloquearlos al instante y maximizar su aprendizaje.

---

### Sección: Requisitos técnicos

Para aprovechar al máximo este capítulo, debe ser un desarrollador intermedio con experiencia en programación con otro lenguaje y plataforma de tipos seguros. También necesitará instalar **Node** y un editor de código JavaScript, como **Visual Studio Code** (revisaremos juntos la configuración de nuestro entorno de desarrollo).

Puede encontrar el repositorio de GitHub para este capítulo en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition). Utilice el código en la carpeta `Chap1`.

---

### Sección 1: ¿Qué es TypeScript?

TypeScript son en realidad dos tecnologías distintas pero relacionadas: un **lenguaje** y un **compilador**:

- **El lenguaje** es un lenguaje de programación con tipado estático y rico en características que añade verdaderas capacidades orientadas a objetos a JavaScript.
- **El compilador** convierte el código TypeScript en JavaScript nativo, pero también proporciona orientación al programador en forma de errores durante el desarrollo.

TypeScript permite al desarrollador diseñar software de mayor calidad. Al usar TypeScript, un desarrollador puede escribir código que es más fácil de entender y refactorizar, y que contiene menos errores. Además, añade disciplina al flujo de trabajo de desarrollo al obligar a corregir los errores mientras aún se está en fase de desarrollo. Le mostraré ejemplos de estas importantes capacidades de TypeScript a medida que avancemos en el capítulo.

TypeScript es una tecnología en tiempo de desarrollo. No hay ningún componente en tiempo de ejecución (runtime), y ningún código TypeScript se ejecuta jamás en ninguna máquina. En su lugar, el compilador de TypeScript convierte TypeScript en JavaScript, y ese código es el que luego se despliega y ejecuta en navegadores o servidores.

Este proceso de conversión se conoce como **transpilación**. A diferencia de la compilación estándar, donde el código se convierte en una representación binaria destinada a ejecutarse en la máquina de destino, la transpilación convierte código de un lenguaje a otro. Por lo tanto, en lugar de producir un archivo binario, el compilador de TypeScript produce JavaScript, y es este JavaScript el que finalmente se ejecuta.

En la siguiente sección, aprenderemos por qué estas características son necesarias para construir aplicaciones grandes y complejas.

---

### Sección 2: ¿Por qué es necesario TypeScript?

El lenguaje de programación JavaScript fue creado por Brendan Eich e incorporado al navegador Netscape en 1995. Desde entonces, JavaScript ha gozado de un enorme éxito y ahora también se utiliza para construir servidores y aplicaciones de escritorio. Sin embargo, esta popularidad y ubicuidad han resultado ser tanto un problema como un beneficio. Como el lenguaje fue diseñado originalmente para casos de uso más simples, las aplicaciones a gran escala comenzaron a exigir capacidades más allá de su alcance original, lo que empujó a los desarrolladores a buscar herramientas adicionales.

El desarrollo de aplicaciones a gran escala requiere características de lenguaje más sofisticadas que el desarrollo para navegadores para el que se creó inicialmente JavaScript. En general, casi todos los lenguajes de desarrollo de grandes aplicaciones, como Java, C++, C#, etc., proporcionan tipado estático y capacidades de POO. A lo largo de los años, surgieron varios enfoques para llevar estas capacidades a JavaScript, pero TypeScript ha demostrado ser la solución más ampliamente adoptada y duradera.

En esta sección, repasaremos las ventajas del tipado estático sobre el tipado dinámico de JavaScript. También aprenderemos sobre POO y por qué el método que tiene JavaScript para implementar POO es demasiado limitado para usarse en aplicaciones grandes. Pero primero, necesitaremos instalar algunas dependencias y programas para permitir que nuestros ejemplos se ejecuten. Para hacer esto, siga estas instrucciones:

1. **Instalemos Node primero**: Node es un entorno de ejecución de JavaScript. Nos permite ejecutar código JavaScript fuera de un navegador. Pero Node también nos proporciona **npm** (*Node Package Manager*), que es un gestor de dependencias de JavaScript que nos permitirá instalar TypeScript así como otras dependencias. Si está familiarizado con Maven o NuGet, es efectivamente lo mismo. Profundizaremos en Node en el Capítulo 8. Puede descargar Node desde aquí: [https://nodejs.org/](https://nodejs.org/). Por favor, instale la versión 24 o superior.
2. **Instale VSCode**: Es un editor de código gratuito, y su alta calidad y ricas características lo han convertido rápidamente en la aplicación de desarrollo estándar para escribir código JavaScript en cualquier plataforma. Puede usar cualquier editor de código que desee, pero utilizaré VSCode ampliamente en este libro.
3. **Cree una carpeta** en su directorio personal llamada `FullStackTypeScript`. Guardaremos todo el código de nuestro proyecto en esta carpeta.
4. **Dentro de `FullStackTypeScript`**, cree otra carpeta llamada `Chap1`.
5. **Abra VSCode** y vaya a **File | Open**, y luego abra la carpeta `Chap1` que acaba de crear. Luego, seleccione **View | Terminal** y habilite la ventana de terminal dentro de su ventana de VSCode.
6. Escriba el siguiente comando en la terminal. Este comando inicializará su proyecto creando un archivo llamado `package.json`, para que pueda aceptar dependencias de paquetes npm. Necesitará esto ya que TypeScript se descarga como un paquete npm:

```bash
npm init
```

`npm` es el comando principal y lo que viene después se puede considerar como parámetros. Debería ver una pantalla como esta:

> **Figura 1.1** – Pantalla de npm init

Acepte los valores predeterminados para todas las preguntas, ya que por ahora solo instalaremos TypeScript. Si ahora abre `package.json`, verá algo como esto:

```json
{ "name": "chap1", "version": "1.0.0", "main": "index.js", "scripts": { "test": "echo \"Error: no test specified\" && exit 1" }, "author": "", "license": "ISC", "description": "", "dependencies": { } }
```

La mayoría de los campos se explican por sí mismos, pero observe que tenemos una sección llamada `scripts`. Aquí es donde crearíamos scripts que usamos para compilar, probar y ejecutar nuestro proyecto. Para este ejemplo simple, no utilizaremos esta sección, pero la utilizaremos ampliamente en capítulos posteriores. Además, más abajo puede ver la sección `dependencies`, que hace referencia a los paquetes de dependencias que necesita nuestro proyecto.

Ahora, normalmente en un proyecto real, instalaría TypeScript con el siguiente comando:

```bash
npm install typescript
```

`npm install` es el comando que instala paquetes localmente en el proyecto. Sin embargo, en este caso, instalaremos TypeScript globalmente para hacer las cosas un poco más fáciles de usar para estos ejemplos simples. Así que escriba este comando y ejecútelo:

```bash
npm install -g typescript
```

Como puede ver, hemos añadido el parámetro `-g` que hará que TypeScript se instale globalmente en la máquina y esté disponible en cualquier lugar desde la línea de comandos. Tenga en cuenta que si está ejecutando una Mac probablemente necesitará ingresar `sudo` para instalar TypeScript globalmente.

Si ya está familiarizado con npm y ha instalado previamente TypeScript globalmente, debe actualizar su versión a la **5.5 o posterior**.

Después de que se hayan instalado todos los elementos, la pantalla de su VSCode debería verse así:

> **Figura 1.2** – VSCode después de completar la configuración

Hemos terminado de instalar y configurar nuestro entorno. Ahora, podemos echar un vistazo a algunos ejemplos que nos ayudarán a comprender mejor los beneficios de TypeScript.

---

#### Tipado dinámico frente a tipado estático

Cada lenguaje de programación tiene y hace uso de tipos. Un tipo es simplemente un conjunto de reglas reutilizables que describen un objeto o variable. JavaScript es un lenguaje de **tipado dinámico**. En JavaScript, las nuevas variables no necesitan declarar su tipo e incluso después de haber sido establecidas, se pueden restablecer a un tipo diferente. Esta característica añade una flexibilidad increíble al lenguaje, pero también es la fuente de muchos errores.

TypeScript toma la ruta alternativa y utiliza **tipado estático**. El tipado estático obliga al desarrollador a indicar el tipo de variable por adelantado, cuando la crea. Esto elimina la ambigüedad y elimina muchos errores de conversión entre tipos. En los siguientes ejemplos, echaremos un vistazo a algunas de las trampas del tipado dinámico y cómo el tipado estático de TypeScript puede eliminarlas:

> [!IMPORTANT]
> **NOTA IMPORTANTE**
> 
> Es muy importante que escriba el código desde cero y trate de no depender únicamente de los archivos existentes del proyecto. Escribir el código usted mismo e intentar ejecutarlo será la mejor manera de aprender.

En la raíz de la carpeta `Chap1`, creemos un archivo llamado `string-vs-number.ts`. La extensión de archivo `.ts` es específica de TypeScript y permite que el compilador de TypeScript reconozca el archivo y lo transpile a JavaScript.

A continuación, introduzca el siguiente código en el archivo y guárdelo:

```typescript
let a = 5; let b = '6'; console.log(a + b);
```

El código es muy simple. Declaramos dos variables `a` y `b` y les dimos valores. Luego imprimimos la suma de esos valores usando `console.log`, que es la función que permite imprimir en la terminal o consola del navegador.

Transpilemos ahora el código a JavaScript. En la terminal, escriba lo siguiente:

```bash
tsc string-vs-number.ts
```

`tsc` es el comando para ejecutar el compilador de TypeScript, y el nombre del archivo le indica al compilador que verifique y transpile el archivo a JavaScript.

Una vez que ejecute el comando `tsc`, debería ver un nuevo archivo, `string-vs-number.js`, en la misma carpeta. Este es el archivo JavaScript transpilado. Ejecutemos este archivo con el siguiente comando:

```bash
node string-vs-number.js
```

El comando `node` actúa como un entorno de ejecución para el archivo JavaScript. En otras palabras, interpreta el JavaScript dentro del archivo `.js` y lo ejecuta. Aprenderemos mucho más sobre Node en el Capítulo 8, *Aprendiendo desarrollo del lado del servidor con Node.js y Express*.

Obviamente, si sumamos dos números normalmente, queremos que ocurra una suma, no una concatenación de cadenas. Sin embargo, dado que la variable `a` es una cadena, las reglas de coerción de tipos de JavaScript hacen que el operador `+` trate esto como una concatenación de cadenas, convirtiendo el número de la variable `b` en una cadena y anexándolo a `a`.

Introduzcamos el tipado estático de TypeScript en este código y veamos qué sucede. Eche un vistazo al código actualizado:

```typescript
let a: number = 5; let b: number = '6'; console.log(a + b);
```

Como puede ver, hemos añadido `: number` después de cada variable. Esta sintaxis se llama **Anotación de Tipo** (*Type Annotation*), y la estamos usando explícitamente para indicarle a TypeScript qué tipo deberían tener estas variables.

Si ejecuta el compilador `tsc` en este código, obtendrá el error `Type 'string' is not assignable to type 'number'`. Esto es exactamente lo que queremos. El compilador nos dice que hay un error en nuestro código e impide que la compilación se complete con éxito. Como indicamos que se supone que ambas variables son números, el compilador verifica eso y se queja cuando descubre que no es cierto. Entonces, si corregimos este código y establecemos que `b` sea un número, veamos qué sucede:

```typescript
let a: number = 5; let b: number = 6; console.log(a + b);
```

Ahora, si ejecuta el compilador, se completará con éxito, y la ejecución del JavaScript dará como resultado el valor `11` como se muestra aquí:

> **Figura 1.3** – Suma válida de números

Genial, ahora sabemos que cuando cometemos este tipo de errores de tipado, TypeScript detectará nuestro error y evitará que se utilice en tiempo de ejecución.

Veamos otro ejemplo más complejo:

Cree un nuevo archivo `.ts` llamado `test-age.ts` y añádale el siguiente código:

```typescript
function canDrive(usr) { console.log("user is", usr.name); if (usr.age >= 16) { console.log("allow to drive"); } else { console.log("do not allow to drive"); } } const tom = { name: "tom" } canDrive (tom);
```

Como puede ver, el código tiene una función que verifica la edad de un usuario y determina, en función de esa edad, si se le permite conducir. Sin embargo, después de esta definición de función, vemos que se crea un usuario pero sin la propiedad `age`. Esto se convertiría en un problema al ejecutar la función `canDrive`, ya que la propiedad `age` de tom sería `undefined`. Una declaración condicional `usr.age` indefinida se evaluaría como falsa. Este comportamiento se conoce como ser *falsy* en JavaScript. Tenga en cuenta que aprenderemos sobre la característica *falsy* de JavaScript, así como muchas otras capacidades importantes de JavaScript en el Capítulo 3. En el caso de este ejemplo, si resultara que el usuario tom fuera mayor de 16 años, nuestra función `canDrive` ejecutaría la instrucción incorrecta y causaría un error.

Hay formas en JavaScript de lidiar con este problema, al menos parcialmente. Podríamos usar un bucle `for` para iterar a través de todos los nombres clave de propiedad del objeto de usuario y verificar si existe un nombre `age`. Luego, podríamos lanzar una excepción o tener algún otro controlador de errores para solucionar este problema. Sin embargo, si tuviéramos que hacer esto en cada función, se volvería ineficiente y muy pesado rápidamente. Además, estaríamos haciendo estas comprobaciones mientras el código se está ejecutando. Obviamente, para estos errores, preferiríamos detectarlos antes de que lleguen a los usuarios. TypeScript proporciona una solución simple a este problema y detecta el error antes de que el código llegue a producción. Además, a partir de TypeScript 6.0, la opción `strict` en `tsconfig.json` está habilitada de forma predeterminada, lo que significa que los nuevos proyectos obtienen las comprobaciones de tipo más estrictas desde el principio, evitando que problemas como estos pasen desapercibidos silenciosamente. Eche un vistazo al siguiente código actualizado:

```typescript
interface User { name: string; age: number; } function canDrive(usr: User) { console.log("user is", usr.name); if(usr.age >= 16) { console.log("allow to drive"); } else { console.log("do not allow to drive"); } } const tom = { name: "tom" } canDrive (tom);
```

Repasemos este código actualizado. En la parte superior, vemos algo llamado `interface` y se le da el nombre de `User`. Detallaré las interfaces y otros tipos en capítulos posteriores, pero por ahora, podemos decir que una interfaz es un tipo sin implementación, también conocido como un **contrato**.

La interfaz `User` tiene los dos campos que necesitamos: `name` y `age`. En otras palabras, cualquier objeto que sea de tipo `User` debe tener esos dos campos.

Ahora, debajo de eso, vemos que el parámetro `usr` de nuestra función `canDrive` tiene un tipo de `User`. Y esto, por supuesto, le dice al compilador que solo permita que se pasen parámetros del tipo `User` a `canDrive`. Por lo tanto, cuando intento compilar este código, el compilador se queja de que cuando se llama a `canDrive`, falta `age` en el parámetro pasado `tom`, porque no tiene ese campo:

> **Figura 1.4** – Error en canDrive

Una vez más, el compilador ha detectado nuestro error. Intentemos solucionar este problema dándole a `tom` un tipo, sin agregar la propiedad `age`:

```typescript
const tom: User = { name: "tom" }
```

Si le damos a `tom` un tipo de `User`, pero no agregamos la propiedad requerida `age`, obtenemos el mismo error:

```text
Property 'age' is missing in type '{ name: string; }' but required in type 'User'.ts(2741)
```

Claramente, todavía tenemos el mismo problema. Entonces, agreguemos la propiedad `age` que falta y ahora deberíamos ver que el error desaparece y nuestra función `canDrive` funciona como debería. Aquí está el código de trabajo final:

```typescript
interface User { name: string; age: number; } function canDrive(usr: User) { console.log("user is", usr.name); if(usr.age >= 16) { console.log("allow to drive"); } else { console.log("do not allow to drive"); } } const tom: User = { name: "tom", age: 25 } canDrive (tom);
```

Este código proporciona la propiedad `age` requerida en la variable `tom` de modo que cuando se ejecuta `canDrive`, la verificación de `usr.age` se realiza correctamente y se ejecuta el código apropiado.

Aquí hay una captura de pantalla del resultado una vez que se realiza esta corrección y el código se ejecuta nuevamente:

> **Figura 1.5** – Resultado exitoso de canDrive

En esta sección, aprendimos sobre algunos de los peligros del tipado dinámico y cómo el tipado estático de TypeScript puede ayudar a proteger contra esos problemas. El tipado estático elimina la ambigüedad del código, tanto para el compilador como para otros desarrolladores. Esta claridad puede reducir los errores y generar un código de mayor calidad.

En la siguiente sección, presentaremos la **Programación Orientada a Objetos**. Esta es una metodología de programación comúnmente utilizada que ayuda a mejorar la calidad del código.

---

### Sección 3: Programación orientada a objetos

JavaScript se conoce como un lenguaje de Programación Orientada a Objetos. Sin embargo, la implementación de JavaScript es limitada en comparación con TypeScript. En esta sección, echaremos un vistazo a cómo JavaScript maneja la POO y cómo TypeScript mejora las capacidades de JavaScript.

Primero, enumeremos los **cuatro pilares de la Programación Orientada a Objetos**. Aunque a lo largo de los años se han propuesto varias combinaciones de tres o cuatro principios, incluyendo la Modularidad y la Jerarquía, la lista moderna ampliamente aceptada es:

1. **Encapsulación**
2. **Abstracción**
3. **Herencia**
4. **Polimorfismo**

Revisemos cada uno.

---

#### Encapsulación

Una frase más fácil para entender la encapsulación podría ser **ocultamiento de información**. En cada programa tendrá datos y métodos que le permitirán hacer algo con esos datos. Cuando usamos la encapsulación, estamos tomando esos datos y poniéndolos en una especie de contenedor. Este contenedor se conoce como **clase** en la mayoría de los lenguajes de programación y, básicamente, protege esos datos para que nada fuera del contenedor pueda modificarlos o verlos directamente.

Para acceder a los datos, utiliza los métodos que proporciona la clase. Este estilo de trabajo con datos de objetos permite un control estricto de lo que sucede con esos datos desde un único lugar en el código, en lugar de estar disperso a través de muchas ubicaciones en una aplicación.

La sintaxis para controlar el acceso a la información, por supuesto, varía según el lenguaje, pero en TypeScript esta sintaxis se llama **modificadores de acceso**. Por ejemplo, el modificador de acceso `private` solo permite que los miembros sean accedidos por código dentro de la clase y el modificador de acceso `public` permite que cualquier código fuera o dentro de la clase modifique el miembro afectado. Hasta hace poco, no había una forma directa de crear descriptores de acceso en JavaScript. Si un desarrollador necesitaba indicar la accesibilidad, tenía que usar la sintaxis de TypeScript para hacerlo, o escribir estructuras de código JavaScript más complejas. Sin embargo, ahora es posible ocultar miembros usando JavaScript puro mediante el símbolo `#`, y preferiremos esta sintaxis de JavaScript en el libro.

TypeScript intenta estar lo más cerca posible del estándar global actual para JavaScript, conocido como **ECMAScript**. Dicho esto, a veces la sintaxis de TypeScript será temporalmente diferente de la de JavaScript hasta que JavaScript "se ponga al día". Siempre que un cambio en el lenguaje JavaScript se superponga con las características de TypeScript, en este libro, preferiremos la sintaxis estándar de JavaScript.

Tenga en cuenta que en las próximas secciones proporcionaremos algunos ejemplos sencillos de POO en TypeScript. Sin embargo, en el Capítulo 2, veremos ejemplos más robustos de las capacidades de TypeScript, incluidas las características de POO. Por ahora, mantengamos las cosas simples para que podamos centrarnos en los conceptos básicos de la POO.

Ahora veamos un ejemplo del uso de los descriptores de acceso de TypeScript para habilitar la encapsulación.

Cree un nuevo archivo ts llamado `encapsulation.ts` y añádale el siguiente código:

```typescript
class Encapsulator { private name: string; get getName(): string { return this.name; } set setName(name: string) { this.name = name; } constructor(name: string) { this.name = name; } } const encapsulator = new Encapsulator("John"); console.log(encapsulator.name);
```

Ahora bien, es un poco pronto para empezar a profundizar demasiado en este código. Sin embargo, intentemos comprender qué está sucediendo aquí, al menos a un nivel básico.

Primero, al crear cualquier tipo de sistema para ocultar información, necesitaríamos algún tipo de contenedor. Y en este caso, eso es lo que nos da nuestro tipo de clase `Encapsulator`.

A continuación, podemos ver que tenemos un único campo llamado `name`.

Ahora bien, una clase nos da un contenedor, pero si no indicamos expresamente ningún tipo de descriptor de acceso en nuestros campos, terminamos con campos públicos de forma predeterminada. Por lo tanto, usamos la palabra clave `private` para hacer que nuestro campo `name` esté oculto del mundo exterior (usaremos el descriptor `#` en código posterior, pero al usar la palabra `private` estoy enfatizando su naturaleza oculta).

A continuación, hemos decidido usar *getters* y *setters*, `getName` y `setName`, para exponer el acceso a nuestro campo `name` fuera de la clase, pero solo indirectamente. Esto significa que controlamos de qué manera se accede y actualiza nuestro campo `name`, o incluso si se permitirá su actualización.

Ahora, para crear una instancia única de nuestra clase, usamos la palabra clave `new` con el nombre de la clase de esta manera: `new Encapsulator()`. Si compila y ejecuta este archivo, debería ver algo como esto:

> **Figura 1.6** – Ejemplo de encapsulación

Dado que nuestro campo `name` es privado, no es accesible directamente desde fuera de nuestra instancia de clase. Hagamos una pequeña actualización para solucionar esto y ver el nombre de nuestra instancia de `Encapsulator`. Al final de nuestro código, reemplace `encapsulator.name` por `encapsulator.getName`. Observe que `getName` no tiene `()` añadido. Ahora, si compilamos y ejecutamos nuestro código, deberíamos ver `John`, ya que eso es lo que le pasamos al constructor de la clase. Ahora hemos utilizado una característica simple de TypeScript para realizar la encapsulación y ocultar la información de los miembros internos. No se preocupe si no todo está completamente claro en este momento. Como se indicó anteriormente, profundizaremos en TypeScript en el Capítulo 2. Continuemos con el siguiente pilar de la POO, la **Abstracción**.

---

#### Abstracción

La abstracción está relacionada con la encapsulación. Al usar la abstracción, oculta la implementación interna de cómo se gestionan los datos y proporciona una interfaz simplificada al código externo. Principalmente, esto se hace para crear un **acoplamiento débil** (*loose coupling*) del código. El acoplamiento débil significa que el código responsable de un conjunto de datos es independiente y está separado de otro código. De esta manera, es posible cambiar el código en una parte de la aplicación sin afectar negativamente el código en otra parte.

La abstracción para la mayoría de los lenguajes de POO requiere el uso de un mecanismo para proporcionar acceso a un objeto, sin revelar el funcionamiento interno de ese objeto. Para la mayoría de los lenguajes, esto se llama una **interfaz** (*interface*) o **clase abstracta** (*abstract class*). Las interfaces son como clases cuyos miembros no tienen código de trabajo real. Una clase abstracta es más flexible: puede tener miembros con y sin implementación. Puede considerarlas como un cascarón que solo revela los nombres y tipos de los miembros del objeto, pero no implementa cómo funcionan. Esta capacidad es sumamente importante para producir el acoplamiento débil mencionado anteriormente y permitir que el código se modifique y mantenga más fácilmente. JavaScript no admite interfaces ni clases abstractas (aunque se pueden lograr patrones similares mediante convenciones y tipado de pato /*duck typing*/). TypeScript, sin embargo, admite ambos.

Veamos un ejemplo simple para entender mejor la Abstracción.

Cree un nuevo archivo llamado `abstraction.ts` y agregue este código en él:

```typescript
interface User { name: string; age: number; canDrive(); } class Person implements User { name: string; age: number; constructor(name: string, age: number) { this.name = name; this.age = age; } canDrive() { console.log("user is", this.name); if (this.age >= 16) { console.log("allow to drive"); } else { console.log("do not allow to drive"); } } } const john: User = new Person("john", 15); john.canDrive();
```

Ahora bien, en nuestra sección anterior ya introdujimos el concepto de interfaz con el ejemplo de `canDrive`. Entonces, en este código estamos extendiendo ese ejemplo desarrollándolo un poco más.

Primero, tenemos nuestra interfaz `User`; sin embargo, puede ver que hemos agregado una función vacía llamada `canDrive`. Esta función tiene la misma firma que nuestra función `canDrive` original, pero es parte del tipo `User`. Observe que no toma parámetros y no devuelve nada.

A continuación, tenemos nuestra clase `Person`. Y puede ver que cuando se declara nuestra clase `Person`, indica una palabra clave adicional: `implements`. La palabra clave `implements` le dice a TypeScript que nuestra clase `Person` tiene la intención de definir la implementación, el código en ejecución, de los miembros de `User`. Entonces, nuestra clase `Person` cerca de la parte inferior declara `canDrive` y le da una implementación. Para ser claros, podríamos haberle dado a `canDrive` cualquier implementación que quisiéramos, pero en este caso hemos decidido darle la misma implementación que en nuestro último ejemplo.

Y finalmente creamos una instancia de `Person` y llamamos a la función `canDrive`.

Ahora, si compila y ejecuta este código, verá esto:

> **Figura 1.7** – Ejemplo de abstracción

La salida es básicamente la misma que nuestro ejemplo anterior de `canDrive`. Pero al usar interfaces, ahora hemos desacoplado la implementación de nuestro código de su firma.

Esta es una capacidad poderosa, porque ya no necesitamos escribir nuestro código para una implementación específica. En su lugar, ahora podemos escribir código para un simple cascarón y podemos tener cualquier implementación que queramos según la situación.

---

#### Herencia

La herencia tiene que ver con la **reutilización de código**. Por ejemplo, si necesitara crear objetos para varios tipos de vehículos (automóvil, camión y motocicleta), sería ineficiente escribir código distinto para cada tipo de vehículo. Sería mejor crear un tipo base que tenga los atributos principales de todos los vehículos y luego reutilizar ese código en cada tipo específico de vehículo. De esta manera, escribimos parte del código necesario solo una vez y lo compartimos en cada tipo de vehículo. La característica principal utilizada para crear estructuras de herencia tanto en JavaScript como en TypeScript son las **clases**.

Definamos una clase, ya que nos hemos estado refiriendo a clases pero aún no las hemos definido. Una clase es un tipo que almacena un conjunto relacionado de campos (datos) y también puede tener funciones llamadas **métodos** que pueden actuar sobre esos campos.

JavaScript admite la herencia mediante un sistema denominado **Herencia Prototípica** (*Prototypal Inheritance*). Básicamente, lo que esto significa es que en JavaScript, cada instancia de objeto de un tipo específico comparte la misma instancia de un único objeto central. Este objeto central es el prototipo, y cualquier campo o método que se cree en el prototipo es accesible a través de las diversas instancias de objetos. Esta es una buena manera de ahorrar recursos, como la memoria, pero no tiene el nivel de flexibilidad o sofisticación del modelo de herencia en TypeScript.

En TypeScript, las clases pueden heredar de otras clases, pero también pueden heredar de interfaces y clases abstractas. En realidad, ya hemos visto la forma de herencia de interfaces en el ejemplo de Abstracción. Profundizaremos en estas características en el Capítulo 2, pero el punto es que TypeScript tiene un modelo de herencia más capaz que JavaScript. Permite más tipos de herencia y, por lo tanto, más formas de reutilizar el código. Veamos un solo ejemplo ahora.

Creemos un nuevo archivo ts llamado `inheritance.ts` de esta manera:

```typescript
class Item { id: string; description: string; price: number; getId(): string { return this.id; } } class Bicycle extends Item { wheelCount: number; getWheelCount(): number { return this.wheelCount; } } const bicycle = new Bicycle(); bicycle.id = "123"; bicycle.description = "Mountain Bike"; bicycle.price = 299.99; bicycle.wheelCount = 2; console.log("id", bicycle.getId()); console.log("wheel count", bicycle.getWheelCount());
```

En este ejemplo, estamos creando tipos para una empresa que vende muchos tipos diferentes de productos.

Tenemos una clase base llamada `Item` que representa la información más rudimentaria para todos los productos que vende nuestra tienda. En otras palabras, todos los artículos vendidos por nuestra tienda siempre tendrán esta información: `id`, `description`, `price` y `getId`. Dado que esto es cierto, no necesitamos recrear estos campos y métodos para cada nuevo tipo de artículo. Simplemente podemos reutilizarlos.

La definición del tipo `Bicycle` nos muestra cómo reutilizar el código en el tipo `Item`, mediante el uso de la palabra clave `extends`. Al usar esta palabra clave, nuestro tipo `Bicycle` no necesita definir esos miembros nuevamente y simplemente los hereda. Sin embargo, dado que es un artículo específico, tiene sus propios miembros, `wheelCount` y `getWheelCount`, que también hemos definido.

Después de la definición de nuestros dos tipos, podemos ver que creamos una instancia de `Bicycle` y establecemos todos sus campos, incluidos los definidos en el tipo `Item`. Y terminamos registrando los valores de `id` y `wheelCount`.

Si ejecutamos este código, verá la siguiente salida:

> **Figura 1.8** – Ejemplo de herencia

Como puede ver, se muestran nuestros valores de `id` y `wheelCount`.

---

#### Polimorfismo

El polimorfismo está relacionado con la herencia. En el polimorfismo, es posible escribir código que funcione con un tipo general y luego permitir que la implementación específica varíe en tiempo de ejecución, dependiendo de qué tipo concreto hereda de ese tipo base. Esta técnica es útil para escenarios en los que la persona que llama no necesita saber, o no debería importarle, con qué tipo específico está trabajando.

JavaScript ya admite el polimorfismo de forma natural a través de su tipado dinámico, la cadena de prototipos y la herencia de clases. Lo que le falta es la **aplicación en tiempo de compilación**: nada le impide pasar un objeto al que le falta un método requerido, y no se enterará hasta el tiempo de ejecución. TypeScript añade esa seguridad en tiempo de compilación, lo que le permite definir interfaces y restricciones de tipos para que las discrepancias se detecten antes de que el código se ejecute. Este tema es un poco complejo y todavía no sabemos lo suficiente sobre TypeScript como para explorar este concepto a fondo. Aprenderemos más sobre TypeScript en el Capítulo 2, y luego proporcionaré ejemplos para este tema allí.

---

### Sección: Resumen

En este capítulo, presentamos TypeScript y aprendimos por qué fue creado. Aprendimos por qué la seguridad de tipos y las capacidades de POO son tan importantes para crear aplicaciones grandes. Luego, vimos algunos ejemplos comparando el tipado dinámico y el tipado estático y vimos por qué el tipado estático es una mejor manera de escribir código complejo. Finalmente, comparamos los estilos de POO entre los dos lenguajes y aprendimos por qué TypeScript tiene el sistema mejor y más capaz. La información de este capítulo nos ha brindado una comprensión conceptual de alto nivel de los beneficios de TypeScript.

En el siguiente capítulo, profundizaremos en el lenguaje TypeScript. Aprenderemos más sobre los tipos e investigaremos algunas de las características más importantes de TypeScript, como clases, interfaces y genéricos.
