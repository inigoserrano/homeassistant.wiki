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

