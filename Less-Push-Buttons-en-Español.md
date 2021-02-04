Less Push Buttons nace como iniciativa para ayudar a aumentar el nivel de inteligencia de una casa gestionada con Home Assistant mediante automatizaciones que combinen la información de varios sensores y un marco de comunicación entre automatizaciones que permita crear un ecosistema que facilite la cooperación entre las diferentes automatizaciones.

# Niveles de inteligencia

El concepto de casa inteligente normalmente abarca muchos niveles de inteligencia de una casa. Los podemos agrupar en tres niveles en base a la participación del habitante de la casa:

1. El habitante lanza explícitamente una acción.
2. El habitante lanza implícitamente una acción.
3. La casa lanza una acción. 

## El habitante lanza explícitamente una acción

Este nivel es el de menos inteligencia, de hecho es más una casa automatizada que inteligente, ya que el habitante de la casa debe realizar explícitamente una acción como por ejemplo dar a un botón en un pulsador o lanzar una petición a un asistente virtual estilo Alexa, Siri o Google para que se lance la acción asociada.

En nuestro caso podríamos poner como ejemplo el pulsar un interruptor para que se encienda una luz de una habitación. Independientemente de que exista una automatización que encienda la luz con un determinado nivel de intensidad o temperatura de color dependiendo de si es de noche o de día el desencadenante es una acción explícita del habitante de la casa.

## El habitante lanza implícitamente una acción

A diferencia del nivel anterior en este el habitante no tiene que realizar nada explícitamente, simplemente la casa reacciona al uso que hace de ella. Por consiguiente hay un cierto nivel de inteligencia, digamos un nivel intermedio.

En nuestro caso el habitante entra a una habitación y solo con ese hecho la casa enciende las luces de la habitación y cuando sale las apaga.

## La casa lanza una acción

En este nivel la casa es capaz de tomar la iniciativa y lanzar acciones sin ninguna intervención del habitante.

Un ejemplo de este nivel puede ser la ventilación de una casa. Si la casa tiene sensores que le indican el nivel de Co2, si la casa está ocupada o no, cual es la temperatura interna, la externa y la previsión de clima en las próximas horas, etc, podría en base a los patrones de uso indicarnos cuándo es el mejor momento para ventilar la casa con la mínima pérdida energética.

# Requisitos

Para construir este proyecto se parte de una serie de requisitos, tanto funcionales como no funcionales.

## Requisitos funcionales

Los requisitos funcionales son los siguientes:

* **Mínimamente intrusivo en la privacidad de los habitantes**. Se debe evitar el uso de herramientas intrusivas en la privacidad de los habitantes de la casa, como puede ser el seguimiento mediante el bluetooth o similares, optando por alternativas menos intrusivas.
* **Uso intuitivo**. La experiencia de uso de la casa tiene que ser como mínimo igual de fácil y de buena que con un uso tradicional. 
* **Energéticamente eficiente**. La solución debe favorecer el uso eficiente de la energía ayudando a que por ejemplo las luces se apaguen en cuanto alguien no esté en una habitación.
* **Plan de contingencia**. La casa debe poder funcionar si el sistema está caído, aunque lógicamente sin las automatizaciones.

## Requisitos no funcionales

Los requisitos no funcionales son los siguientes:

* **Responsabilidad única**. Una automatización debe realizar una única tarea. Si es el control de la presencia realizará solo esa tarea y no por ejemplo la gestión de las luces. De esta forma evitamos tener las infinitas combinaciones de dispositivos, criterios de gestión de luces, criterios de determinación de ocupación de habitación, etc.
* **Extensible**. Siguiendo el principio abierto/cerrado la solución deberá posibilitar añadir nuevas automatizaciones que complementen las existentes sin necesidad de modificar estas.
* **Encapsulado**. Las automatizaciones tienen que depender del mínimo posible de elementos externos.

# Origen del proyecto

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

