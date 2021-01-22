# Objetive

Manage the on and off of the lights in a room automatically without the need to use buttons.

## Starting situation

In the search for the maximum possible automation, we are going to address how to automate the management of lights in a room, such as a bathroom, in which the door is usually closed.

The casuistry that we are going to address is different from, for example, passageways in which the door either does not exist or is normally open. In the case of a room with a door that is usually closed, this condition can help us more accurately determine the occupancy of the room.

It is intended to make efficient use of energy such that the light is on only while the room is in use.

The user experience must be at least as satisfactory as in a non-automated room.

The solution has to be expandable with more sensors that help determine the occupancy of the room.

### Use only one sensor

Perhaps the first option that we can assess is to use a motion sensor in the room to synchronize it with the lights in such a way that when it detects movement it turns on and off when it stops detecting it.

We have to take into account that motion sensors have some peculiarities.

### Delay in activating the light

Until the room is entered, the motion sensor will not detect and consequently it will not turn on the light, so the same experience could not be offered as in a non-automated room in which before entering the room the light comes on.

If the sensor is oriented so that it focuses on the door and thus covers that area, there is a risk that when the door remains open as soon as someone passes by, the light will turn on even if you do not want to enter, making inefficient use Of the same.

### Dark areas

A single sensor is difficult to cover all areas of a room. For example, in a bathroom, you probably have difficulty detecting the movement of a person bathing behind a screen or curtain. With which he will proceed to turn off the light.

### Slight movements

Motion sensors only detect it when it is evident, not when it is mild, such as when you are cleaning your teeth or in the toilet, which will proceed to turn off the light.

### TimeOut

You can play with the time in which a motion sensor has to be not detecting movement for us to proceed to turn off the light, but normally a fixed value is not optimal.

If we put a short timeout like 15 seconds we will turn off the light very quickly, which is fine, but it is likely that someone is inside the room and it has not been detected, for the reasons we have mentioned above, which would proceed to turn off the light and we generate a very bad user experience.

If we put a long timeout like 2 minutes we can reduce the situations in which we turn off the light with someone inside, but at the cost of keeping the light on during those 2 minutes when the person leaves, which is not valid with the requirement to use energy efficiently.

### Conclusion

A single sensor does not provide sufficient reliability in a room with the characteristics we want to address.

## Solution approach

To solve the shortcomings of managing light with a single sensor, we can complement it with a door sensor.

If a person enters the room and closes the door, if movement is later detected, it is evident that from that moment until the door is opened, someone is in the room, regardless of what the motion sensor says.

By complementing the motion sensor with the door sensor we can have more precision.

### Current and past events

Normally simple automations are based on the current state not on the interrelationship between events from different sensors at different times. If, for example, the motion sensor does not detect motion, the action to be taken will depend on whether the door has not been opened since the last motion detection.

That is, we need to know what state the room is in when an event has occurred. This situation is challenging.

### MFinite state machine

In order to keep track of the state of the room and also to facilitate the development of automation, the most comfortable thing to do is to use a finite state machine.

In a finite state machine states and the transitions between them are defined.

The possible main states arise from the combination of door state and room occupancy and are as follows:

* Door open and room not occupied
* Door closed and room not occupied
* Door open and room occupied
* Door closed and room occupied

It also exists tree validation states:

* Possible entry
* Possible exit 1
* Possible exit 2

The events that make it possible to pass from one state to another are the following:

* The door opens
* The door closes
* Motion detected
* No motion detected
