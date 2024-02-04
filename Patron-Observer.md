
<H3>Introduccion</h3>
El patrón de observador tiene dos componentes principales: sujeto y observador. Todos los observadores se suscriben al tema y, en caso de cualquier tipo de cambio, el tema es responsable de propagar esa información a todos los observadores. Como habrás adivinado, suena como una dependencia de uno a muchos entre objetos. Echemos un vistazo al diagrama UML para comprenderlo mejor. 

Observer
También llamado: Observador, Publicación-Suscripción, Modelo-patrón, Event-Subscriber, Listener
Propósito

![observer](https://github.com/ErickGaona/Consulta2B/assets/68031169/8dc58eb6-6d16-4b13-bf2c-79dcf8fb8202)




Observer es un patrón de diseño de comportamiento que te permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.
Patrón de diseño Observer
Problema

Imagina que tienes dos tipos de objetos: un objeto Cliente y un objeto Tienda. El cliente está muy interesado en una marca particular de producto (digamos, un nuevo modelo de iPhone) que estará disponible en la tienda muy pronto.

El cliente puede visitar la tienda cada día para comprobar la disponibilidad del producto. Pero, mientras el producto está en camino, la mayoría de estos viajes serán en vano.

![observer-comic-1-es](https://github.com/ErickGaona/Consulta2B/assets/68031169/d5dbfc9b-0d05-4ea4-8b25-a7a177d71c2c)





Por otro lado, la tienda podría enviar cientos de correos (lo cual se podría considerar spam) a todos los clientes cada vez que hay un nuevo producto disponible. Esto ahorraría a los clientes los interminables viajes a la tienda, pero, al mismo tiempo, molestaría a otros clientes que no están interesados en los nuevos productos.

Parece que nos encontramos ante un conflicto. O el cliente pierde tiempo comprobando la disponibilidad del producto, o bien la tienda desperdicia recursos notificando a los clientes equivocados.

Solución

![solution1-es](https://github.com/ErickGaona/Consulta2B/assets/68031169/93bb34c7-14c1-41b1-bd75-72c8a31f8e50)



El objeto que tiene un estado interesante suele denominarse sujeto, pero, como también va a notificar a otros objetos los cambios en su estado, le llamaremos notificador (en ocasiones también llamado publicador). El resto de los objetos que quieren conocer los cambios en el estado del notificador, se denominan suscriptores.

El patrón Observer sugiere que añadas un mecanismo de suscripción a la clase notificadora para que los objetos individuales puedan suscribirse o cancelar su suscripción a un flujo de eventos que proviene de esa notificadora. ¡No temas! No es tan complicado como parece. En realidad, este mecanismo consiste en: 1) un campo matriz para almacenar una lista de referencias a objetos suscriptores y 2) varios métodos públicos que permiten añadir suscriptores y eliminarlos de esa lista.
Mecanismo de suscripción

Un mecanismo de suscripción permite a los objetos individuales suscribirse a notificaciones de eventos.

Ahora, cuando le sucede un evento importante al notificador, recorre sus suscriptores y llama al método de notificación específico de sus objetos.