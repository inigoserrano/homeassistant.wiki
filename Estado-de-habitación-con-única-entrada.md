El objetivo de este blueprint es controlar el estado de ocupación de una habitación en la que solo existe una puerta de acceso controlada por un sensor de puerta y se dispone de un sensor de ocupación dentro de la habitación.

Esta automatización funciona mejor con sensores de ocupación / movimiento que tenga un periodo de “sleep” corto como puede ser el de philips. Con sensores con un periodo más largo como el de Aqara que es de unos 2 minutos la automatización no funciona del todo bien ya que en 2 minutos se ha podido entrar y salir varias veces de la habitación ocasionando que el estado no se mantenga bien.

Los posibles estados principales surgen de la combinación del estado de la puerta y de la ocupación de la habitación y son los siguientes:
* Not occupied and closed
* Not occupied and open
* Occupied and closed
* Occupied and open

Existen también tres estados de validación:
* Checking entry
* Checking occupancy by closure
* Checking occupancy by opening

Los eventos que hacen que se pueda pasar de un estado a otro son los siguientes:
* Se abre la puerta
* Se cierra la puerta
* Se detecta movimiento
* No se detecta movimiento

# Estados

Se describen a continuación los estados y las transiciones entre ellos.

Hay que tener en cuenta que la comprobación de ocupación se realiza comprobando el estado contrario al que está la habitación. Es decir si la habitación está ocupada y se ha abierto la puerta se comprobará que el sensor de ocupación pase a no ocupado y a la inversa, ya que si no se hiciese así se podría dar el caso de que la comprobación sea instantánea porque ya está en el estado antes de producirse la apertura de la puerta.

## Estado Not occupied and closed

Es el estado inicial de la máquina de estados finitos y como su nombre indica refleja que la habitación está vacía y con la puerta cerrada.

### Eventos y transiciones
Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se abre la puerta y se pasa al estado "Checking entry".
* Evento se detecta ocupación (es redundante se pone por robustecer el funcionamiento) y se pasa al estado "Occupied and closed"

### Acciones
Se debe esperar indefinidamente a que se produzca el evento de detección de ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. 

Esta acción es como medida de precaución en el improbable caso de que el automatismo no mantenga bien el estado y nos encontremos que hay alguien dentro de la habitación con por ejemplo la luz apagada. 

## Estado Not occupied and open

Este estado como su nombre indica refleja que la habitación está vacía y con la puerta abierta.

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se cierra la puerta y se pasa al estado "Not occupied and closed".
* Evento se detecta ocupación y se pasa al estado “Occupied and open”

### Acciones

Se debe esperar indefinidamente a que se produzca el evento de detección de ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. Ya que al estar la puerta abierta no existe posibilidad de controlar mediante el sensor de puerta si alguien ha vuelto a entrar a la habitación.

## Estado Occupied and closed

Este estado como su nombre indica refleja que la habitación está ocupada y con la puerta cerrada.

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se abre la puerta y se pasa al estado “Checking occupancy by opening”.

### Acciones

Este estado no tiene acciones ya que da exactamente igual lo que diga el sensor de ocupación / movimiento mientras la puerta esté cerrada hay alguien dentro de la habitación.

## Estado Occupied and open

Este estado como su nombre indica refleja que la habitación está ocupada y con la puerta abierta.

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se cierra la puerta y se pasa al estado “Checking occupancy by closure”.
* Evento se detecta ocupación y se pasa al estado “Occupied and open” (Este creo que sobra)
* Evento no se detecta ocupación y se pasa al estado “Not occupied and open”

### Acciones

Se debe esperar durante el tiempo de timeout a que se produzca el evento de detección de NO ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. Ya que al estar la puerta abierta no existe posibilidad de controlar mediante el sensor de puerta si alguien ha vuelto a entrar a la habitación.

## Estado Checking entry

Este estado representa una posible entrada desde el estado de puerta cerrada y habitación vacía debido a la apertura de la puerta. Este estado sirve para verificar la entrada con el sensor de movimiento, ya que pudiera ser que solo se haya abierto la puerta sin llegar a entrar con lo que se debería de apagar la luz.

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se cierra la puerta y se pasa al estado “Not occupied and closed”.
* Evento se detecta ocupación y se pasa al estado “Occupied and open”
* Evento no se detecta ocupación y se pasa al estado “Not occupied and open”

### Acciones

Se debe esperar durante el tiempo de timeout a que se produzca el evento de detección de  ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. 

Si no se produce la detección de ocupación se debe lanzar el evento less_push_buttons.

Este estado es de comprobación así que si pasado el timeout prefijado se debe lanzar el evento para que se pueda actualizar el estado de la habitación.

## Estado Checking occupancy by closure

Todo cambio de estado del sensor de la puerta origina que se deba comprobar si sigue habiendo ocupación en la habitación. Este estado representa una posible salida desde el estado de puerta abierta y habitación ocupada debido al cierre de la puerta. 

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se detecta ocupación y se pasa al estado “Occupied and closed”
* Evento no se detecta ocupación y se pasa al estado “Not occupied and closed”

### Acciones

Se debe esperar durante el tiempo de timeout a que se produzca el evento de detección de  NO ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. 

Si se produce la detección de ocupación se debe lanzar el evento less_push_buttons.

Este estado es de comprobación así que si pasado el timeout prefijado se debe lanzar el evento para que se pueda actualizar el estado de la habitación.

## Estado Checking occupancy by opening

Todo cambio de estado del sensor de la puerta origina que se deba comprobar si sigue habiendo ocupación en la habitación. Este estado representa una posible salida desde el estado de puerta cerrada y habitación ocupada debido a la apertura de la puerta. 

### Eventos y transiciones

Los eventos que pueden ocurrir en este estado y el estado destino son los siguientes:

* Evento se cierra la puerta y se pasa al estado “Not occupied and closed”.
* Evento se detecta ocupación y se pasa al estado “Occupied and open”
* Evento no se detecta ocupación y se pasa al estado “Not occupied and open”

### Acciones

Se debe esperar durante el tiempo de timeout a que se produzca el evento de detección de  ocupación y una vez se produzca emitir el evento less_push_buttons correspondiente. 

Si no se produce la detección de ocupación se debe lanzar el evento less_push_buttons.

Este estado es de comprobación así que si pasado el timeout prefijado se debe lanzar el evento para que se pueda actualizar el estado de la habitación.
