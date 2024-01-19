***
 **Programación Reactiva**

***

*  **Manifiesto Reactivo**

El Manifiesto Reactivo es un conjunto de principios de diseño arquitectónico para construir sistemas reactivos. La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, es decir, que las operaciones se realizan en segundo plano sin bloquear el hilo principal de ejecución. Los sistemas reactivos son responsivos, resilientes, elásticos y orientados a mensajes. La responsividad es la piedra angular de la usabilidad y la utilidad, la resiliencia permite que el sistema permanezca responsivo incluso en situaciones de fallo, la elasticidad permite que el sistema se mantenga responsivo bajo variaciones en la carga de trabajo y la orientación a mensajes asegura bajo acoplamiento, aislamiento y transparencia de ubicación. El Manifiesto de Sistemas Reactivos fue publicado en 2014 y establece los principios fundamentales de los sistemas reactivos.

***

*  **Patrón observer**

El patrón Observer es un patrón de diseño de software que se utiliza en programación reactiva para notificar a los objetos interesados sobre los cambios en el estado de un objeto observable. El patrón Observer se compone de dos tipos de objetos: el sujeto observable y los observadores. El sujeto observable es el objeto que notifica a los observadores sobre los cambios en su estado, mientras que los observadores son los objetos que reciben las notificaciones y realizan alguna acción en respuesta a ellas. En Scala, el patrón Observer se puede implementar utilizando la clase Observable y la clase Observer del paquete scala.swing.Reactor. La clase Observable representa el objeto observable, mientras que la clase Observer representa los observadores. Cuando se produce un cambio en el estado del objeto observable, se notifica a los observadores mediante el método reacciones.

***

*  **Ventajas**

* Mejora la capacidad de respuesta: La programación reactiva permite a las aplicaciones reaccionar inmediatamente a los cambios en el sistema, lo que facilita el desarrollo de aplicaciones en tiempo real.


* Escalabilidad: La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar una mayor cantidad de solicitudes.


* Alta disponibilidad: La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de las aplicaciones, lo que permite que las aplicaciones estén disponibles durante los picos de tráfico.


* Mejora la eficiencia: La programación reactiva se diseña de tal manera que no se desperdicien recursos, lo que mejora la eficiencia y reduce los costos de computación.


* Simplifica la programación de aplicaciones concurrentes: La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores manejar múltiples solicitudes simultáneamentel.

***

*  **Desventajas**

* Mayor complejidad: La programación reactiva puede ser más complicada que otras formas de programación, lo que significa que los desarrolladores deben tener una comprensión más profunda de la programación asincrónica y dominar herramientas y librerías específicas.

* Mayor curva de aprendizaje: Debido a la mayor complejidad de la programación reactiva, los desarrolladores deben familiarizarse con nuevos conceptos y dominar herramientas y librerías específicas, lo que puede requerir un proceso de aprendizaje más prolongado y complejo.


* Requiere librerías: La programación reactiva puede requerir la utilización de librerías específicas, lo que puede ser un desafío en algunos casos.


* No recomendable en programas sencillos: La programación reactiva puede ser un enfoque innecesario para aplicaciones sencillas, ya que puede introducir complejidad innecesaria en el código.

***

*  **Frameworks reactivos**

Primeramente debemos conocer significado, un Framework en Scala es una colección de herramientas y bibliotecas que facilitan el desarrollo de aplicaciones en este lenguaje de programación. Algunos de los Frameworks más populares en Scala son:

* Akka: Es un Framework de escalabilidad y concurrencia que permite la creación de aplicaciones distribuidas y escalables. Ofrece soporte para la programación reativa y la creación de aplicaciones en tiempo real.

* Play Framework: Es un Framework web de Scala que permite la creación de aplicaciones web de alta escalabilidad y rendimiento. Ofrece una arquitectura basada en servicios y una API RESTful.

* Lift: Es un Framework web de Scala que permite la creación de aplicaciones web dinámicas y escalables. Ofrece soporte para la programación reativa y la creación de aplicaciones en tiempo real.

* Scala Slick: Es un Framework de acceso a datos en Scala que permite la creación de aplicaciones de base de datos.

* Monix: Es un Framework de programación reativa en Scala que permite la creación de aplicaciones en tiempo real.

***

*  **Desventajas**

Los operadores reactivos en Scala son herramientas que permiten la programación reativa, es decir, la creación de aplicaciones que responden a eventos y cambios en tiempo real. Algunos operadores reactivos en Scala incluyen:

* map: Transforma cada elemento de una colección en otro elemento.

flatMap: Aplica una función a cada elemento de una colección y devuelve una nueva colección con los resultados.

filter: Selecciona los elementos de una colección que cumplen una condición
[3](https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala)
.
reduce: Aplica una función a cada par de elementos de una colección y devuelve un valor final
[3](https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala)
.
foreach: Ejecuta una acción sobre cada elemento de una colección
[3](https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala)
.
fold: Aplica una función a cada elemento de una colección y devuelve un valor final
[3](https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala)
.
scan: Aplica una función a cada elemento de una colección y devuelve una nueva colección con los resultados
[3](https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala)
.
groupBy: Agrupa los elementos de una colección según una función de agrupación





