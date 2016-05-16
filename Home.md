# Grupo 4 - Wiki

## Análisis y Diseño

En la primera versión se crearon clases para cada elemento y tipo de acción. El diseño carecía de generalidad por lo que era complicado de extender a nuevos juegos:

* Versión 1: [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zQlV3TW9EMW5kNjA)

* Versión 2: [Diagrama](https://drive.google.com/file/d/0B2Nalyjx0ecTQVdfWDdKLTRUd1U)

* Versión 3: [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zN2RyM3RobkNmenc)

Luego el diseño evolucionó al estado actual. Se generalizaron los [objetos](https://github.com/lfrinaldi/template-tp-grupal/wiki/GameObject) y las [acciones](https://github.com/lfrinaldi/template-tp-grupal/wiki/Action), de modo que al momento de la construcción del [juego](https://github.com/lfrinaldi/template-tp-grupal/wiki/Game) se moldeen según las necesidades particulares del mismo. Para realizar el set up, cada juego tiene su propio [GameBuilder](https://github.com/lfrinaldi/template-tp-grupal/wiki/GameBuilder).

* Versión 4: [Diagrama](https://drive.google.com/file/d/0B9dG5K3pduqrT2Z2bW5sMDhzS0k)

## Inicio de la aplicación

Para iniciar la aplicación es necesario primero levantar el servidor y luego cada usuario podrá conectarse al mismo. En esta [página](https://github.com/lfrinaldi/template-tp-grupal/wiki/https://github.com/lfrinaldi/template-tp-grupal/wiki/Utilizaci%C3%B3n-cliente-servidor) hay un instructivo detallado de cómo realizar el proceso.
## Crear un juego nuevo

Para la implementación de un nuevo juego ver el [Análisis del Temple Quest](https://github.com/lfrinaldi/template-tp-grupal/wiki/Analisis-del-Temple-Quest)