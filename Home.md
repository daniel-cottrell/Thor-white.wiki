# Project - Cu.1 Synchronised Mult-display

## Group Members
##### Felix Pountney - 46986700
##### Daniel Cottrell - 46991656

Need to include two paragraphs on roles and team photo.

## Milestone

### Project and Scenario Description
The project we have decided to do is the Synchronised Mult-display. This involves:
- Using the M5Core2s to create a synchronised display that can show a graphics animation, using 9 M5Core2 displays
- The array of M5Core2s will be synchronised, in such a way that it appears as a single display
- Use zephyr on the M5Core2
- Use the wifi protocol
For further details, refer to the Key Performance Indicator section below.

### Key Performance Indicators
The KPIs for this project are:
1. Time synchronisation of M5 Core2
This is measured through a combination of the data displayed on the GUI and the visual synchronisation of the animations between different M5 Core2’s. This shows the success of using MQTT to transfer information, JSON to package data, and the time synchronisation algorithm. The following performance threshold would be used,

| Time delay  | Condition | 
| :---        |    :----:   |
| <150ms      | Good       |
| <800ms   | Satisfactory        |
| >800ms | Imporvement Needed        |

2. Gyroscope rotation reaction
This would be measured through visual changes of flipping on an animation on a display as the device is rotated 180 degrees. This index would show the ability to read the gyro sensor and convert this into information about the orientation. The following performance threshold would be used,

| Time delay  | Condition | 
| :---        |    :----:   |
| <500ms      | Good       |
| >500ms   | Imporvement Needed        |


| Rotation Angle Detection Error  | Condition | 
| :---        |    :----:   |
| <10°     | Good       |
| <40°  | Satisfactory        |
| >40°   | Imporvement Needed       |



3. The PC GUI should successfully receive real-time sensor data from the M5Core2 displays, which is the gyroscope and accelerometer readings, and display it in a user-friendly format within 1 second of transmission.
4. The PC should be able to send commands or instructions to the M5Core2 displays with a success rate of at least 95% over a continuous 5-minute period, with an average latency of less than 50 milliseconds.
5. The system should maintain a library of 10 different animations that cycle continuously, with each animation transitioning smoothly to the next at intervals of 10 seconds.
6. The M5Core2 displays should accurately detect and respond to shakes, which will trigger the next animation to appear within 100 milliseconds of detecting a shake.

### System Overview
The system overview involves showing how the hardware components interact with each other, and a top-level flowchart of the software implementation of them. This is in the diagrams below.

![hardware_architecture](https://github.com/daniel-cottrell/Thor-white/assets/140556705/b7abc6ef-5994-494c-a040-d25c3dad7405)

### Sensor Integration
The sensors used are in the M5Core2s, which are the gyroscope and accelerometer sensor. They are used to determine the orientation of the M5Core2, as well as the acceleration. They are integrate by sending information to the PC, which processes it and sends back an updated display for the M5Core2s. This is outlined in the diagram underneath.

![system_integration](https://github.com/daniel-cottrell/Thor-white/assets/140556705/77277e33-5ba6-43da-8fdb-cc6eead97401)

### Wireless Network Communication


### Algorithm Schemes


### DIKW Pyramid Abstraction
An example scenario that the system can operate in is a billboard display or advertisements, which use multiple displays to get people's attention but also need to be synchronised to look good.

![DIKW_pyramid_abstraction](https://github.com/daniel-cottrell/Thor-white/assets/140556705/400043a9-025b-42cf-b61b-6dff8641e7b9)

### Equipment
The equipment used in this project are the 9 M5Core2s, and a PC to display a GUI of real-time information received.
