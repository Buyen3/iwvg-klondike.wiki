### klondike

* Programación orientada a la interfaz：Proporciona una interfaz a la clase padre abstracta en cada capa para facilitar la definición de diferentes clases de implementación.

* Se crean nuevos paquetes basados en funciones similares, relaciones de herencia y clases de implementación de interfaz.

* Los tipos de enumeración se colocan en un solo paquete para facilitar la lectura y el mantenimiento.

* Algunos de los paquetes "utils" no son clases de herramientas. He hecho otro paquete.

* Creé la clase SuitUtils, que está encapsulada por la clase "suit" original y la clase "suitReader" original. Lo saqué y lo puse en otras clases o utils.

* Dentro de los modelos intenta seguir la especificación javabean.

* Models dentro de la clase, intenta no escribir el método "estático"

* <font size=3>El código fuente tiene dos clases de comando, escribo la clase principal como BaseCommand，Command es una subclase de BaseCommand, pero también una clase abstracta

* <font size=3>El método principal de BaseCommand es "excute", dejando a Command reescrito, responsable de manejar algunos de los textos relacionados con errores, para hacer algunas sugerencias de texto de operación incorrecta.
