# Grupo 4 - Wiki

## Análisis y Diseño

En la primera versión se crearon clases para cada elemento y tipo de acción. El diseño carecía de generalidad por lo que era complicado de extender a nuevos juegos:

* Versión 1: [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zQlV3TW9EMW5kNjA)

* Versión 2: [Diagrama](https://drive.google.com/file/d/0B2Nalyjx0ecTQVdfWDdKLTRUd1U)

* Versión 3: [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zN2RyM3RobkNmenc)

Luego el diseño evolucionó al estado actual. Se generalizaron los [objetos](https://github.com/lfrinaldi/template-tp-grupal/wiki/GameObject) y las [acciones](https://github.com/lfrinaldi/template-tp-grupal/wiki/Action), de modo que al momento de la construcción del [juego](https://github.com/lfrinaldi/template-tp-grupal/wiki/Game) se moldeen según las necesidades particulares del mismo. Para realizar el set up, cada juego tiene su propio [GameBuilder](https://github.com/lfrinaldi/template-tp-grupal/wiki/GameBuilder).

* Versión 4: [Diagrama](https://drive.google.com/file/d/0B9dG5K3pduqrT2Z2bW5sMDhzS0k)

## Patrones de diseño utilizados

Esta es una lista de los patrones de diseño utilizados para la implementación de la aplicación:

* **[Composite Pattern](https://en.wikipedia.org/wiki/Composite_pattern)**: Usado en GameObject para modelar las habitaciones, cajas, etc. que poseen una colección de otros GameObject. Usado en Action para modelar la relación ComplexAction - SimpleAction, de modo que una acción específica del juego se ejecute en pasos más simples y abstractos.

* **[Specification Pattern](https://en.wikipedia.org/wiki/Specification_pattern)**: Usado en las [Conditions](https://github.com/lfrinaldi/template-tp-grupal/wiki/Condition) para modelar las operaciones lógicas necesarias para encadenarlas y así crear de condiciones atómicas y simples condiciones más complejas.

* **[Command Pattern](https://en.wikipedia.org/wiki/Command_pattern)**: Usado en Action para modelar el comportamiento de ejecución.

* **[Factory Pattern](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming))**: Para modelar la construcción de cada juego, teniendo una clase especializada en ese proceso complejo.

* **[Strategy Pattern](https://en.wikipedia.org/wiki/Strategy_pattern)**: Usado en las SimpleActions, donde cada una representa una estrategia de resolución distinta.

## Inicio de la aplicación

Para iniciar la aplicación es necesario primero levantar el servidor y luego cada usuario podrá conectarse al mismo. En esta [página](https://github.com/lfrinaldi/template-tp-grupal/wiki/Utilizaci%C3%B3n-cliente-servidor) hay un instructivo detallado de cómo realizar el proceso.

## Crear un juego nuevo

Para la implementación de un nuevo juego ver el [Análisis del Temple Quest](https://github.com/lfrinaldi/template-tp-grupal/wiki/Analisis-del-Temple-Quest)

## Extensibilidad de la aplicación

Ver [Impacto de implementación del Paso del Tiempo](https://github.com/lfrinaldi/template-tp-grupal/wiki/Impacto-de-implementaci%C3%B3n-del-Paso-del-Tiempo).