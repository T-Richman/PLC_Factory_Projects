The first 5 projects 1A, 1B, 2, 3, and 4 were initial training to understand PLC ladder logic and HMI utilization.

-Project 8: A ladder logic program which uses two networks, each containing an
input button, 4 LEDs, and a timer. The first network takes the first input and causes the first 4
LEDs to blink at the same time every second, and the second network takes the second input
and causes the second 4 LEDs to blink in pairs of two at the same time every second. The timers
are set to count every second, and the GUI is used to represent the networks interacting.

-Project 9A: Represents the process of a packaging assembly line. A sensor and counter is used 
to count a number of small boxes, where if the sensor counts 3 small boxes, a signal is sent 
to start packing the small boxes into a big box using a packing mechanism, in this case a hydraulic 
pushing cylinder. A timer or feedback sensor is used to determine if the packing process is complete, 
where another signal is sent to start the loading process for the big box using a conveyor belt. A 
timer or feedback sensor is also used used to determine if the loading process is complete, where a sensor 
resets the entire process, including the box counter and timers.

-Project 9B: Represents the control of 5 fan speed in a building and a light in the building, with a switch 
to allow for manual or automatic control over the fan speeds, and each fan speed can be set to a value 
representing low medium or high speed. Any fan at high speed turns off the light, and the fans causing the 
light to turn off should be displayed. The temperature of the building is displayed in both the original
reading and in Celsius, which can be controlled to check the fan behavior. A switch turns the system on or off, 
and another switch resets the light in needed.

-Project 9C: Represents the control of a water tank that goes through a filling, heating, mixing, and draining process. 
Three sensors for a low-water level, medium-water level, and high-water level are used to determine the proper process 
to occur for the tank. Two valves are used for filling the tank while the low sensor is activated, a heater and timer 
component or logic heats the tank to a specific temperature, a motor and timer component or logic mixes the water in the 
tank for a specified duration of time or when the High sensor is activated, and a valve drains the water in the tank until 
the Low sensor is activated. The process includes displays for showing the temperature of the tank and which process is
occurring. Buttons should be included to manually control which process occurs, and the system is automated to flow smoothly 
into each process.

-Project 9D: Represents the control of a home automation system, which includes a garden irrigation system, 
garage door control system, and economical light control system. The garden irrigation uses a sensor to determine 
the soil moisture, which is shown and low soil moisture triggers the sensor, which activates a water pump first, 
then a solenoid valve. A set real-time range also triggers the pump and valve. If the sensor does not sense low soil 
moisture or the real-time is out of the range, the valve is closed first, then the pump is stopped. The garage door 
system uses two sensors as limit switches to check the position of the door, and a sensor to determine if a car
approaches the door or is gone. If a car does approach the door, the door checks its position and opens if it is low, 
then a timer counts for a duration of time as a delay before the door is automatically closed. The car in the garage 
also counts as the car approaching, and if the car is gone, the door will always close with no delay. The light control
system uses a sensor for the home and garden to determine if people are in the locations, where the system turns on lights 
in the home or garden if the sensors detect people in the locations. A real-time range also turns on the lights, and the 
system turns off the lights if the sensors detect no people in the locations, or if the real-time is out of the range.
