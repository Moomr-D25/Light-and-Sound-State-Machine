# Light-and-Sound-State-Machine
A simple state machine that measures light and sound levels using TL082.

## The Light
The Light measurements have four levels, thresholds for which can be set by the user using the potentiometers.
It's done by using 5 voltage dividers; the first one is the main reference, and the LDR is located there. And the next four are the thresholds. 

## The Sound
The sound measurement level is shown by how bright the LED shines.
The signal from the microphone goes through two amplifiers and then to the peak detector.
