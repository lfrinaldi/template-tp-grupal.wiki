## Utilización del servidor y el cliente

### Start Server

Antes de que un usuario pueda iniciar un juego se debe levantar el servidor:

* Ejecutar el archivo Server.java

   => Welcome MainServer

   => Please enter command (type exit to finish server):

* Ingresar el comando "load game <_Nombre del juego_>"

   => <_Nombre del juego_> loaded and listening on port <_Número de puerto_>

### Start Client

Una vez el servidor está en ejecución, se pueden levantar cada uno de los clientes:

* Ejecutar el archivo Main.java con argumentos <_Dirección IP_> <_Puerto_>

   Por ejemplo: "127.0.0.1 8000"

* Ingresar el comando:
   $ connect <_Dirección IP_>:<_Puerto del Juego_>

    Por ejemplo: "connect 127.0.0.1:8001"

   => Welcome to <_Nombre del juego_>

A partir de este punto el servidor queda a la espera de los mensajes del juego que utiliza el usuario con el objetivo de conseguir la victoria.