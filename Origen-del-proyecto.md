
El origen de este proyecto es la experiencia adquirida intentando automatizar las luces de mi propia casa. 

## Control por voz

La primera opción fue el control mediante órdenes de voz a un asistente como Siri o Alexa.
Es algo muy tecnológico, que sirve para presumir delante de las visitas, pero la experiencia de uso me resultó muy poco satisfactoria. 

Los asistentes virtuales requieren recordar los comandos y saber los nombres de cada luz o habitación. Algo que no es nada intuitivo sobre todo para las visitas.

Además los asistentes virtuales no siempre entienden los comandos bien y sobre todo hay un retardo entre que le hablas y el asistente lo procesa y lanza la acción.

La experiencia de uso no me pareció aceptable.

## Usar un sólo sensor

La siguiente opción que probé es el usar un sensor de movimiento en la habitación para sincronizarlo con las luces de tal forma que al detectar movimiento se encienda y se apague al dejar de detectarlo.

Tenemos que tener en cuenta que los sensores de movimiento tienen algunas peculiaridades que nos complican la experiencia de uso.

## Retardo en activar la luz

Hasta que no se entra en la habitación el sensor de movimiento no va a detectar y consiguientemente no va a encender la luz, con lo que no se podría ofrecer la misma experiencia que en una habitación no automatizada en la que antes de entrar en la misma se enciende la luz.

Si el sensor se orienta para que se enfoque a la puerta y que cubra así esa zona se corre el riesgo de que cuando la puerta se quede abierta y alguien pase por delante se encienda la luz aunque no se quiera entrar, haciendo un uso ineficiente de la energía.

## Zonas oscuras

Un solo sensor es difícil que pueda abarcar todas las zonas de una habitación. Por ejemplo en un baño probablemente tenga dificultades para detectar el movimiento de una persona bañándose detrás de una mampara o cortina. Con lo que procederá a apagar la luz.

## Movimientos leves

Los sensores de movimiento solo lo detectan cuando el mismo es evidente, no cuando es leve, como por ejemplo cuando en un baño se está limpiando los dientes o similares, con lo que procederá a apagar la luz.

## TimeOut

Se puede jugar con el tiempo en el que un sensor de movimiento tiene que estar no detectando movimiento para que proceda a apagar la luz, pero normalmente no es óptimo un valor fijo.

Si ponemos un periodo corto como 15 segundos apagaremos la luz muy rápidamente, lo cual está bien, pero es probable que haya alguien dentro de la habitación y no se haya detectado, por los motivos que hemos mencionado anteriormente, con lo que se procederá a apagar la luz y generamos una experiencia de uso muy mala.

Si ponemos un periodo largo como 2 minutos podremos reducir las situaciones en las que apagamos la luz con alguien dentro, pero a costa de que cuando la persona se marche de la habitación se mantenga la luz encendida durante esos 2 minutos, lo que no es aceptable con el requisito de usar eficientemente la energía.

## Conclusión

Un solo sensor no aporta la suficiente fiabilidad en una habitación con las características que queremos abordar. Necesitamos usar varios sensores.
