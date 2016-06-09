La clase TimeTask permite modelar acciones que se ejecutan en una frecuencia de tiempo determinada. Cada TimeTask se crea con un periodo de tiempo y una [Action](https://github.com/lfrinaldi/template-tp-grupal/wiki/Action) asociada que será ejecutada en cada intervalo.

El [Game](https://github.com/lfrinaldi/template-tp-grupal/wiki/Game) puede alojar varias TimeTask y éstas comienzan a ejecutarse cuando empieza el juego.

Cada vez que se ejecuta la Action asociada a la TimeTask se genera una respuesta que, en el caso de que el juego sea [Multiplayer](https://github.com/lfrinaldi/template-tp-grupal/wiki/Multiplayer), se muestra a todos los jugadores notificando qué ocurrió.