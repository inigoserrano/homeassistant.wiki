# Objetivo Less Push Buttons

Gestionar el encendido y apagado de las luces de una habitación de forma automática sin necesidad de utilizar pulsadores.

## Situación de partida

En la búsqueda de la máxima automatización posible vamos a abordar cómo automatizar la gestión de luces en una habitación, como puede ser un baño, en la que la puerta es habitual que esté cerrada. 

La casuística que vamos a abordar es diferente de por ejemplo zonas de paso en la que la puerta o no existe o está normalmente abierta. En el caso de una habitación con una puerta que suele estar cerrada esta condición nos puede ayudar a determinar más fielmente la ocupación de la habitación.

Se pretende hacer un uso eficiente de la energía de tal forma que la luz esté encendida solo mientras se está usando la habitación.

La experiencia de uso tiene que ser como mínimo igual de satisfactoria que en una habitación sin automatizar.

La solución tiene que ser ampliable con más sensores que ayuden a determinar la ocupación de la habitación.

### Usar un sólo sensor

Quizá la primera opción que podemos valorar es el usar un sensor de movimiento en la habitación para sincronizarlo con las luces de tal forma que al detectar movimiento se encienda y se apague al dejar de detectarlo.

Tenemos que tener en cuenta que los sensores de movimiento tienen algunas peculiaridades.

### Retardo en activar la luz
Hasta que no se entra en la habitación el sensor de movimiento no va a detectar y consiguientemente no va a encender la luz, con lo que no se podría ofrecer la misma experiencia que en una habitación no automatizada en la que antes de entrar en la misma se enciende la luz.

Si el sensor se orienta para que se enfoque a la puerta y que cubra así esa zona se corre el riesgo de que cuando la puerta se quede abierta en cuanto alguien pase por delante se encienda la luz aunque no se quiera entrar, haciendo un uso ineficiente de la misma.

### Zonas oscuras
Un solo sensor es difícil que pueda abarcar todas las zonas de una habitación. Por ejemplo en un baño probablemente tenga dificultades para detectar el movimiento de una persona bañándose detrás de una mampara o cortina. Con lo que procederá a apagar la luz.

### Movimientos leves
Los sensores de movimiento solo lo detectan cuando el mismo es evidente no cuando es leve, como por ejemplo cuando se está limpiando los dientes o en el retrete, con lo que procederá a apagar la luz.

### TimeOut
Se puede jugar con el tiempo en el que un sensor de movimiento tiene que estar no detectando movimiento para que procedamos a apagar la luz, pero normalmente no es óptimo un valor fijo.

Si ponemos un timeout corto como 15 segundos apagaremos la luz muy rápidamente, lo cual está bien, pero es probable que haya alguien dentro de la habitación y no se haya detectado, por los motivos que hemos mencionado anteriormente, con lo que se procederia a apagar la luz y generamos una experiencia de uso muy mala.

Si ponemos un timeout largo como 2 minutos podremos reducir las situaciones en las que apagamos la luz con alguien dentro, pero a costa de que cuando la persona se marche se mantenga la luz encendida durante esos 2 minutos, lo que no es válido con el requisito de usar eficientemente la energía.

### Conclusión
Un solo sensor no aporta la suficiente fiabilidad en una habitación con las características que queremos abordar. 

## Enfoque de la solución

Para solventar las carencias de gestionar la luz con un solo sensor podemos complementarlo con un sensor de puerta.

Si una persona entra a la habitación y cierra la puerta, si después se detecta movimiento es evidente que desde ese momento mientras no se abra la puerta hay alguien dentro de la habitación, independientemente de lo que diga el sensor de movimiento.

Complementando el sensor de movimiento con el sensor de puerta podemos tener más precisión.

### Eventos actuales y pasados
Normalmente las automatizaciones simples se basan en el estado actual no en la interrelación entre eventos de diferentes sensores en diferentes momentos. Si por ejemplo el sensor de movimiento no detecta movimiento la acción a realizar dependerá de si la puerta no se ha abierto desde la última detección de movimiento.

Es decir, necesitamos saber en qué estado está la habitación cuando se ha producido un evento. Esta situación supone un reto.

### Máquina de estados finitos
Para poder llevar un control del estado de la habitación y también para facilitar el desarrollo de la automatización lo más cómodo es utilizar una máquina de estados finitos.

En una máquina de estados finitos se definen estados y las transiciones entre ellos.

Los posibles estados principales surgen de la combinación del estado de la puerta y de la ocupación de la habitación y son los siguientes:
* Puerta abierta y habitación vacía
* Puerta cerrada y habitación vacía
* Puerta abierta y habitación ocupada
* Puerta cerrada y habitación ocupada

Existen también tres estados de validación:
* Posible entrada
* Posible salida 1
* Posible salida 2

Los eventos que hacen que se pueda pasar de un estado a otro son los siguientes:
* Se abre la puerta
* Se cierra la puerta
* Se detecta movimiento
* No se detecta movimiento
