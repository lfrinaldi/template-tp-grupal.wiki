#Temple Quest

Se desea implementar el juego: [TempleQuest](https://drive.google.com/file/d/0B6TXb5L0Sl_zSDRacll5Nk91LTg)

Con el modelo actual, se fabrica un builder que haga lo siguiente:

Se instancia la clase Game, a la cual se le asociará un GameObject que representa el escenario, y una lista de Actions posibles dentro del juego.

### Escenario
Se construye un GameObject llamado scene que contiene todos los elementos del juego, esta composicion de GameObjects permite formar un grafo de relaciones entre los elementos, para saber en que habitacion se encuentra, o en cual caja/torre, o en el inventario del player.

Si el juego incluye un player, este tambien es una instancia de GameObject dentro del grafo.

### Acciones
Se construyen las acciones posibles haciendo uso de ComplexActions y toda la variedad de SimpleActions.

Cada ComplexAction incluye un set de SimpleActions que se ejecutan en cascada.

Las SimpleAction tienen Parameters, que pueden ser Implicitos si se sabe al momento de armar el juego, o Explicitos si forman parte del comando ingresado por el jugador.

Cada SimpleAction contiene una Condition, que se evalúa en tiempo de ejecución para determinar si esa SimpleAction debe ser ejecutada.

Asi mismo las Conditions se arman haciendo uso de toda la variedad de Conditions existentes, ya que aplica el patron Specificacion lo cual permite armar ComplexConditions que forman reglas de negocio, con conectores logicos AND, OR, NOT.