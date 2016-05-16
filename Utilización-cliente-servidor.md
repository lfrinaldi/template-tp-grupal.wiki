## Utilización del servidor y el cliente

### Start Server

Antes de que un usuario pueda iniciar un juego se debe levantar el servidor:

* Ejecutar el archivo _Server.java_. Se obtiene el siguiente mensaje:

```sh
Welcome MainServer

Please enter command (type exit to finish server):
```

* Ingresar el comando:

```sh
load game <_Nombre del juego_>
```

Se obtiene el mensaje:

```sh
<_Nombre del juego_> loaded and listening on port <_Puerto del juego_>
```

### Start Client

Una vez el servidor está en ejecución, se pueden levantar cada uno de los clientes:

* Ejecutar el archivo _Main.java_ con argumentos <_Dirección IP_> <_Puerto_>

   Por ejemplo: "127.0.0.1 8000"

* Ingresar el comando:

```sh
connect <_Dirección IP_>:<_Puerto del juego_>
```

   Por ejemplo:

```sh
connect 127.0.0.1:8001
```

Se obtiene el mensaje:

```sh
Welcome to <_Nombre del juego_>
```

A partir de este punto el servidor queda a la espera de los mensajes del juego que utiliza el usuario con el objetivo de conseguir la victoria.