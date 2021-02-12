The objective of this blueprint is to control the occupancy status of a room in which there is only one access door controlled by a door sensor and an occupancy sensor is available inside the room.

This automation works best with occupancy / motion sensors that have a short sleep period such as the philips. With sensors with a longer period such as Aqara's, which is about 2 minutes, the automation does not work quite well since in 2 minutes it has been possible to enter and leave the room several times, causing the state to not be maintained well.

The possible main states arise from the combination of door state and room occupancy and are as follows:
* Not occupied and closed
* Not occupied and open
* Occupied and closed
* Occupied and open

There are also three validation states:
* Checking entry
* Checking occupancy by closure
* Checking occupancy by opening

The events that make it possible to go from one state to another are the following:
* The door opens
* The door closes
* Motion is detected
* No motion detected

# State

The states and the transitions between them are described below.

It must be taken into account that the occupancy check is carried out by checking the status opposite to that of the room. That is, if the room is occupied and the door has been opened, it will be verified that the occupancy sensor goes to unoccupied and vice versa, since if this were not done, it could be the case that the check is instantaneous because it is already in the state before the door was opened.

## Status Not occupied and closed

It is the initial state of the finite state machine and as its name indicates it reflects that the room is empty and with the door closed.

### Events and transitions
The events that can occur in this state and the target state are the following:

* Event the door is opened and the "Checking entry" state is passed.
* Event occupancy is detected (it is redundant, it is set to strengthen operation) and the "Occupied and closed" state is passed

### Actions
You must wait indefinitely for the occupancy detection event to occur and once it occurs, issue the corresponding less_push_buttons event.

This action is as a precautionary measure in the unlikely event that the automation does not maintain the state well and we find that there is someone in the room with, for example, the light off.

## Status Not occupied and open

This state, as its name indicates, reflects that the room is empty and with the door open.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event the door is closed and the status "Not occupied and closed" is entered.
* Event occupancy is detected and the status "Occupied and open" is passed

### Actions

You must wait indefinitely for the occupancy detection event to occur and once it occurs, issue the corresponding less_push_buttons event. Since the door is open there is no possibility of controlling by means of the door sensor if someone has re-entered the room.

## Occupied and closed status

This state, as its name indicates, reflects that the room is occupied and with the door closed.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event the door opens and it goes to the “Checking occupancy by opening” state.

### Actions

This state has no actions since it does not matter exactly what the occupancy / movement sensor says while the door is closed there is someone in the room.

## Occupied and open state

This state, as its name indicates, reflects that the room is occupied and with the door open.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event closes the door and goes to the state "Checking occupancy by closure".
* Event occupancy is detected and the state "Occupied and open" is passed (I think there is plenty of it)
* Event occupancy is not detected and the status "Not occupied and open" is entered.

### Actions

You must wait during the timeout for the NO occupation detection event to occur and once it occurs, issue the corresponding less_push_buttons event. Since the door is open there is no possibility of controlling by means of the door sensor if someone has re-entered the room.

## Checking entry status

This state represents a possible entry from the state of closed door and empty room due to the opening of the door. This state serves to verify the entry with the motion sensor, since it could be that the door has only been opened without actually entering, which should turn off the light.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event the door closes and the status "Not occupied and closed" is entered.
* Event occupancy is detected and the status "Occupied and open" is passed
* Event occupancy is not detected and the status "Not occupied and open" is entered.

### Actions

You must wait during the timeout for the occupancy detection event to occur and once it occurs, issue the corresponding less_push_buttons event.

If occupancy detection does not occur, the less_push_buttons event should be raised.

This state is for verification, so if the preset timeout has passed, the event must be launched so that the state of the room can be updated.

## Status Checking occupancy by closure

Any change in the state of the door sensor causes a room to be checked for occupancy. This state represents a possible exit from the door open and room occupied state due to the door closing.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event occupancy is detected and the status "Occupied and closed" is passed
* Event no occupancy is detected and the status "Not occupied and closed" is passed

### Actions

You must wait during the timeout time for the NO occupancy detection event to occur and once it occurs, issue the corresponding less_push_buttons event.

If occupancy detection occurs, the less_push_buttons event should be raised.

This state is for verification, so if the preset timeout has passed, the event must be launched so that the state of the room can be updated.

## Status Checking occupancy by opening

Any change in the state of the door sensor causes a room to be checked for occupancy. This state represents a possible exit from the door closed and room occupied state due to the opening of the door.

### Events and transitions

The events that can occur in this state and the target state are the following:

* Event the door closes and the status "Not occupied and closed" is entered.
* Event occupancy is detected and the status "Occupied and open" is passed
* Event occupancy is not detected and the status "Not occupied and open" is entered.

### Actions

You must wait during the timeout for the occupancy detection event to occur and once it occurs, issue the corresponding less_push_buttons event.

If the occupancy detection does not occur, the less_push_buttons event should be raised.

This state is for verification, so if the preset timeout has passed, the event must be launched so that the state of the room can be updated.