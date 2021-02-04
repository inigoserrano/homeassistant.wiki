
El planteamiento del que surgió este proyecto es uno muy simple. Si en el baño he entrado, he cerrado la puerta y el sensor de movimiento ha detectado movimiento mientras la puerta no se vuelva a abrir da igual lo que diga el sensor de movimiento, hay una persona dentro.

Complementando el sensor de movimiento con el sensor de puerta podemos tener más precisión. Pero surgen otros retos.
## Eventos actuales y pasados
Normalmente las automatizaciones simples se basan en el estado actual de los sensores no en la interrelación entre eventos de diferentes sensores en diferentes momentos. En nuestro caso si por ejemplo el sensor de movimiento no detecta movimiento la acción a realizar dependerá de si la puerta se ha abierto o no desde la última detección de movimiento.

Es decir, necesitamos saber en qué estado está la habitación cuando se ha producido un evento. Esta situación supone un reto.
## Máquina de estados finitos
Para poder llevar un control del estado de la habitacion independiente del estado puntual de uno o varios sensores y también para facilitar el desarrollo de la automatización lo más cómodo es utilizar una máquina de estados finitos.

## Mantenimiento del estado
El mantenimiento del estado de cada habitación se realiza mediante el uso de un ayudante de Home Assistant de tipo “input_select”. Este ayudante se deberá crear de forma manual al no haber ninguna forma de crearlo automáticamente.

Esta forma de mantener el estado permite cambiarlo fácilmente de forma manual si en algún momento se ha desincronizado del estado real de la habitación, así como crear automatizaciones independientes de las creadas dentro de este proyecto.

## Blueprints complementarios

A la hora de detectar la presencia de una persona en una habitación podemos complementar la información que nos proporciona un sensor de puerta y un sensor de movimiento con otros sensores, como por ejemplo un pulsador. Si una persona pulsa algún botón de un interruptor para por ejemplo cambiar el nivel de brillo o la temperatura de color y sabemos que ese interruptor está en el baño, esa acción nos sirve de indicativo de que hay alguien en ese baño, de tal manera que podemos complementar la información que nos proporciona el sensor de movimiento.

# Estructura de los blueprints de máquina de estados
El desarrollo de un blueprint empleando una máquina de estados finita nos proporciona una forma fácil de modificar el funcionamiento ya que es muy metódico tanto la definición como la implementación.

Los blueprint que implementan una máquina de estados se estructuran de la siguiente manera.
## Transiciones entre estados
En la primera parte de la automatización se definen las transiciones entre estados. Es decir si estoy en un estado como puede ser ‘Not occupied and closed’ y se produce un evento de apertura de la puerta se tiene que pasar al estado ‘Checking entry’.

Se implementa de la siguiente forma:

```yaml
      - conditions:
          - "{{ door_open }}"
          - "{{ is_state(area_input_select, 'Not occupied and closed') }}"
        sequence:
          - service: input_select.select_option
            data:
              entity_id: !input "area_state"
              option: Checking entry
```


## Acciones a realizar en cada estado
Una vez definidas todas las transiciones entre estados se tienen que definir qué es lo que se realiza en cada estado. Normalmente lo que se realiza es el lanzamientos de las comprobaciones de ocupación con un timeout. En el caso del estado ‘Checking entry’ lo que se realiza es la comprobación de que el sensor de movimiento detecta el movimiento durante el tiempo máximo de espera estipulado. Si durante ese tiempo no ha detectado movimiento se considera que no ha entrado nadie.

```yaml
      - conditions:
          - condition: state
            entity_id: !input "area_state"
            state: Checking entry
        sequence:
          - wait_template: "{{ is_state(occupancy_sensor_id, 'on') }}"
            timeout: !input "checking_occupancy_timeout"
          - choose:
              - conditions:
                  - condition: template
                    value_template: "{{ not wait.completed }}"
                sequence:
                  - event: less_push_buttons
                    event_data:
                      occupied: false
                      target_entity_id: !input "area_state"
                      origin_entity_id: !input "area_state"
                      origin_state: Checking entry
            default:
              - event: less_push_buttons
                event_data:
                  occupied: true
                  target_entity_id: !input "area_state"
                  origin_entity_id: !input "area_state"
                  origin_state: Checking entry
```

# Comunicación entre blueprints
Como se ha especificado uno de los requisitos es que los diferentes blueprints puedan complementarse unos con otros para mejorar su precisión. También hemos fijado como requisito que los diferentes blueprints estén desacoplados de tal forma que el añadido de una nueva funcionalidad no implique la modificación del resto de blueprints.

Para conseguir cumplir estos requisitos nos basamos en el empleo de eventos.

La estructura es la siguiente:

```yaml
       - event: less_push_buttons
         event_data:
           occupied: false
           target_entity_id: !input "area_state"
           origin_entity_id: !input "area_state"
           origin_state: Checking entry
```
## Evento Less_push_buttons
Como se ha comentado la máquina de estados finitos funciona por estados y eventos que ocurren y que ocasionan el avance a otro estado. En este caso que acabamos de ver lo que necesitamos es generar el evento de detección de ocupación o no. Ese es uno de los motivos por los que generamos nuestro propio evento.

```yaml
           occupied: false
```

También hay que tener en cuenta que en una solución controlada por eventos no tenemos ningún control sobre cuándo se va a generar un evento de tal forma que tenemos que controlar el evento desde que estado se produce. Si no lo hiciésemos podría suceder que desde el estado A esperaremos el timeout del sensor de movimiento y se produjese algún evento por ejemplo en la puerta que hiciese que la máquina de estados avanzase a otro estado B y en ese momento el timeout del estado A se lanzase afectando al estado B. Es por ello que se controla que los eventos se traten solo si el origen es el mismo estado en el que está en ese momento la máquina de estados.
 
```yaml
             origin_state: Checking entry
```

Para evitar que un evento de timeout pueda afectar a varias máquinas de estado se indica cual es la entidad origen y la entidad destino.

```yaml
           target_entity_id: !input "area_state"
           origin_entity_id: !input "area_state"
``` 

De tal forma que se pueda filtrar y en los triggers solo escuchar los eventos que tienen como destino nuestra instancia concreta.

```yaml
         trigger:
         ...
           - platform: event
             event_type: less_push_buttons
             event_data:
               target_entity_id: !input "area_state"
          ...
```