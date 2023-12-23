***
 **Programación Reactiva**

***

*  **Manifiesto Reactivo**

El Manifiesto Reactivo es un conjunto de principios de diseño arquitectónico para construir sistemas reactivos. La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, es decir, que las operaciones se realizan en segundo plano sin bloquear el hilo principal de ejecución. Los sistemas reactivos son responsivos, resilientes, elásticos y orientados a mensajes. La responsividad es la piedra angular de la usabilidad y la utilidad, la resiliencia permite que el sistema permanezca responsivo incluso en situaciones de fallo, la elasticidad permite que el sistema se mantenga responsivo bajo variaciones en la carga de trabajo y la orientación a mensajes asegura bajo acoplamiento, aislamiento y transparencia de ubicación. El Manifiesto de Sistemas Reactivos fue publicado en 2014 y establece los principios fundamentales de los sistemas reactivos.

***

*  **Manifiesto Reactivo**

El patrón Observer es un patrón de diseño de software que se utiliza en programación reactiva para notificar a los objetos interesados sobre los cambios en el estado de un objeto observable. El patrón Observer se compone de dos tipos de objetos: el sujeto observable y los observadores. El sujeto observable es el objeto que notifica a los observadores sobre los cambios en su estado, mientras que los observadores son los objetos que reciben las notificaciones y realizan alguna acción en respuesta a ellas. En Scala, el patrón Observer se puede implementar utilizando la clase Observable y la clase Observer del paquete scala.swing.Reactor. La clase Observable representa el objeto observable, mientras que la clase Observer representa los observadores. Cuando se produce un cambio en el estado del objeto observable, se notifica a los observadores mediante el método reacciones.