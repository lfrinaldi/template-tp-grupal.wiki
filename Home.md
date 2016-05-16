# Grupo 4 - Wiki

## Análisis y Diseño

En la primera versión se crearon clases para cada elemento y tipo de accion

Version1 [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zQlV3TW9EMW5kNjA)

Version2 [Diagrama](https://drive.google.com/file/d/0B2Nalyjx0ecTQVdfWDdKLTRUd1U)

Version3 [Diagrama](https://drive.google.com/file/d/0B6TXb5L0Sl_zN2RyM3RobkNmenc)

Se generalizan los objetos y las acciones.
El juego tiene un escenario, que es un grafo (formado por el composite de GameObject)
El juego tiene una lista de ComplexActions (formadas por implementaciones de SimpleActions)

Version4 [Diagrama](https://drive.google.com/file/d/0B9dG5K3pduqrT2Z2bW5sMDhzS0k)

## Crear un juego nuevo

Para la implementación de un nuevo juego ver el [Analisis del Temple Quest](https://github.com/lfrinaldi/template-tp-grupal/wiki/Analisis-del-Temple-Quest)

## Utilización del servidor y cliente

### Start Server

Ejecutar el archivo Server.java
=> Welcome MainServer
=> Please enter command (type exit to finish server):

Ingresar el comando "load game fetch quest"
=> fetch quest loaded and listening on port 8001

### Start Client

Ejecutar el archivo Main.java con argumentos "127.0.0.1 8000"

Ingresar el comando "connect 127.0.0.1:8001"
=> Welcome to fetch quest