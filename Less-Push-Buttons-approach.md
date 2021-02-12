The approach from which this project emerged is a very simple one. If I have entered the bathroom, I have closed the door and the motion sensor has detected movement as long as the door is not reopened, no matter what the motion sensor says, there is a person inside.

By complementing the motion sensor with the door sensor we can have more precision. But other challenges arise.
## Current and past events
Simple automations are usually based on the current state of the sensors, not on the interrelation between events from different sensors at different times. In our case, if for example the motion sensor does not detect movement, the action to be taken will depend on whether or not the door has been opened since the last motion detection.

That is, we need to know what state the room is in when an event has occurred. This situation is challenging.
## Finite state machine
To be able to keep track of the state of the room independent of the specific state of one or more sensors and also to facilitate the development of automation, the most comfortable thing is to use a finite state machine.

## State maintenance
The maintenance of the state of each room is carried out through the use of a Home Assistant of type "input_select". This helper must be created manually as there is no way to create it automatically.

This way of maintaining the state allows you to easily change it manually if at any time it has become out of sync from the real state of the room, as well as to create automations independent of those created within this project.

## Complementary Blueprints

When it comes to detecting the presence of a person in a room, we can complement the information provided by a door sensor and a motion sensor with other sensors, such as a push button. If a person presses a button on a switch to, for example, change the brightness level or the color temperature and we know that this switch is in the bathroom, that action serves as an indication that there is someone in that bathroom, in such a way that We can complement the information provided by the motion sensor.

# Structure of state machine blueprints
The development of a blueprint using a finite state machine provides us with an easy way to modify the operation since both the definition and the implementation are very methodical.

Blueprints that implement a state machine are structured as follows.
## Transitions between states
In the first part of the automation, the transitions between states are defined. That is, if I am in a state such as 'Not occupied and closed' and a door opening event occurs, it must go to the 'Checking entry' state.

It is implemented in the following way:

```yaml
      - conditions:
          - "{{door_open}}"
          - "{{is_state (area_input_select, 'Not occupied and closed')}}"
        sequence:
          - service: input_select.select_option
            data:
              entity_id:! input "area_state"
              option: Checking entry
```


## Actions to be taken in each state
Once all the transitions between states have been defined, what is done in each state must be defined. Normally what is done is the launching of the occupancy checks with a timeout. In the case of the 'Checking entry' state, what is carried out is the verification that the motion sensor detects movement during the maximum stipulated waiting time. If during that time no movement has been detected, it is considered that no one has entered.

```yaml
      - conditions:
          - condition: state
            entity_id:! input "area_state"
            state: Checking entry
        sequence:
          - wait_template: "{{is_state (occupancy_sensor_id, 'on')}}"
            timeout:! input "checking_occupancy_timeout"
          - choose:
              - conditions:
                  - condition: template
                    value_template: "{{not wait.completed}}"
                sequence:
                  - event: less_push_buttons
                    event_data:
                      occupied: false
                      target_entity_id:! input "area_state"
                      origin_entity_id:! input "area_state"
                      origin_state: Checking entry
            default:
              - event: less_push_buttons
                event_data:
                  occupied: true
                  target_entity_id:! input "area_state"
                  origin_entity_id:! input "area_state"
                  origin_state: Checking entry
```