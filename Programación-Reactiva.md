***
 **Programación Reactiva**

La programación reactiva es un paradigma de programación centrado alrededor de flujos de datos y la propagación de cambios. Algunas características clave:

* Orientado a eventos y flujos de datos: Los sistemas reactivos responden a flujos de datos de manera asíncrona y no bloqueante, como por ejemplo eventos del usuario, lecturas de bases de datos, solicitudes HTTP, etc.


* Escalabilidad y alta disponibilidad: Al ser no bloqueante, los sistemas reactivos pueden manejar cargas de trabajo intensivas y grandes volúmenes de datos/tráfico de manera eficiente y confiable.


* Propagación de cambios: Cuando los datos cambian (por ejemplo, una actualización de base de datos), los cambios se propagan a través del sistema de manera eficiente, actualizando todas las vistas/componentes impactados.


* Programación declarativa: Se enfoca más en definir la lógica de intercambio de datos entre componentes, que en la manipulación imperativa de estados. Se basa mucho en programación funcional.

Algunas tecnologías/librerías reactivas populares incluyen React, RxJS, Angular, Vue y Java Reactive Streams. Los lenguajes funcionales también son muy adecuados para la programación reactiva. 

***
Si queremos hablar de este paradigma en Scala, podemos mencionar lo siguiente:

En Scala, se puede aproximar la programación reactiva utilizando la biblioteca Scala.Rx (Reactive Extensions for Scala).

* Scala.Rx es una implementación de Reactive Extensions (Rx) para Scala, lo que permite a los desarrolladores utilizar constructos de programación funcional para manejar flujos de datos en tiempo real.

Algunos conceptos clave de la programación reactiva en Scala incluyen:

* Manejo de flujos de datos: Scala.Rx permite a los desarrolladores manejar flujos de datos de manera eficiente y concisa, utilizando operadores de consulta y transformación.


* Mensajería basada en eventos: La programación reactiva se basa en la comunicación entre sistemas a través de mensajes. En Scala, los eventos pueden ser representados por objetos que implementan una interfaz Observable o Observer.

* Programación con concurrencia: La programación reactiva a menudo implica la procesamiento de datos en tiempo real, lo que requiere la capacidad de ejecutar múltiples tareas simultáneamente. Scala proporciona herramientas para manejar la concurrencia de manera eficiente, como Future, Promise y Async.


* Interoperabilidad con otros lenguajes: Scala.Rx es compatible con otros lenguajes de programación, lo que permite a los desarrolladores integrar componentes de programación reactiva en aplicaciones que utilizan diferentes lenguajes.


* La programación reactiva en Scala puede ser útil en diversos ámbitos, como el procesamiento de datos en tiempo real, la arquitectura de software distribuida y la creación de interfaces de usuario interactivas.

* Al combinar la potencia de la programación funcional en Scala con la capacidad de manejar flujos de datos en tiempo real, los desarrolladores pueden crear aplicaciones más eficientes y escalables.

**Bibliografía:**
* https://ferestrepoca.github.io/paradigmas-de-programacion/reactive/reactive_teoria/index.html
* https://www.elladodelmal.com/2022/08/programacion-reactiva-frontend.html?m=1
* https://decidesoluciones.es/programacion-reactivo-funcional-con-akka-y-scala-y-su-aplicacion-a-la-optimizacion-combinatoria/
* https://www.manning.com/books/functional-programming-in-scala