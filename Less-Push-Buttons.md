Less Push Buttons was born as an initiative to help increase the level of intelligence in a house managed with Home Assistant through automations that combine information from various sensors and a communication framework between automations that allows creating an ecosystem that facilitates cooperation between the different automations .

# Intelligence levels

The smart home concept typically encompasses many levels of intelligence in a home. We can group them into three levels based on the participation of the inhabitant of the house:

1. The inhabitant explicitly launches an action.
2. The inhabitant implicitly launches an action.
3. The house launches an action.

## The inhabitant explicitly launches an action

This level is the least intelligent, in fact it is more an automated house than intelligent, since the inhabitant of the house must explicitly perform an action such as giving a button on a push-button or launching a request to an Alexa-style virtual assistant , Siri or Google to launch the associated action.

In our case, we could give an example of pressing a switch to turn on a light in a room. Regardless of whether there is an automation that turns on the light with a certain level of intensity or color temperature depending on whether it is night or day, the trigger is an explicit action of the inhabitant of the house.

## The inhabitant implicitly launches an action

Unlike the previous level, in this one, the inhabitant does not have to do anything explicitly, the house simply reacts to the use they make of it. Therefore there is a certain level of intelligence, let's say an intermediate level.

In our case, the inhabitant enters a room and only with that fact the house turns on the lights in the room and when he leaves, he turns them off.

## The house launches an action

At this level the house is capable of taking the initiative and launching actions without any intervention from the inhabitant.

An example of this level can be the ventilation of a house. If the house has sensors that indicate the level of Co2, if the house is occupied or not, what is the internal temperature, the external temperature and the weather forecast for the next few hours, etc., based on the usage patterns indicate us when is the best time to ventilate the house with the minimum energy loss.

# Requirements

To build this project we start from a series of requirements, both functional and non-functional.

## Functional requirements

The functional requirements are as follows:

* **Minimally intrusive in the privacy of the inhabitants**. The use of intrusive tools in the privacy of the inhabitants of the house, such as monitoring through Bluetooth or similar, should be avoided, opting for less intrusive alternatives.
* **Intuitive use**. The experience of using the house has to be at least as easy and good as with traditional use.
* **Energy efficient**. The solution must favor the efficient use of energy by helping, for example, to turn off the lights as soon as someone is not in a room.
* **Contingency plan**. The house must be able to function if the system is down, although of course without automation.

## Non-functional requirements

The non-functional requirements are as follows:

* **Sole responsibility**. An automation must perform a single task. If it is the presence control, it will only carry out that task and not for example the management of the lights. In this way we avoid having infinite combinations of devices, lighting management criteria, room occupancy determination criteria, etc.
* **Extendable**. Following the open / closed principle, the solution should make it possible to add new automations that complement the existing ones without having to modify them.
* **Encapsulated**. Automations have to depend on the minimum possible external elements.