---
title: Team Block Diagram
---

![Block Diagram](image/BlockDiagram.png)

Our Block Diagram was formatted in a cascading manner to illustrate the flow of communication between boards, from the sensing to actuation.

This diagram clearly shows an analog sensor light. The sensor measurement communicates with the  actuation board (rightmost) to move motors in accordance with light measurements raising and lowering shade. This block diagram clearly defines the way the light sensor communicatioes with the motor to fulfill the requirement for light-motion sensing-reaction

**draw.io source files:**
* [draw.io Diagram](https://drive.google.com/file/d/1BznkUa1by3xQgYbDyQd3GJP6zFWMoI7X/view?usp=sharing)

### Message Structure
Originally in the full team, the messages would be passed with UART along the stream. This was scrapped in order to simplify the communication between two board, just sending high and low signals based on the ADC value being higher or lower than a threshold value.

### Software Changes
1. The first big software change was removing UART communication between boards to a screen displaying data. This both due to simplifying the project and the split of the team, as UART is much too complicated for a simple design. This was an easy resolution to change to High/Low signals that conveyed the same information.
1. The second big change was communicating with ADC values directly into GPIO instead of the original ADC-DAC communication. One of the reasons for this was that the PIC only has 2 DAC pins, and neither of them were routed to. This meant DAC would've had to be wired above the board, but communicating digitally was just much easier. 
1. The third big software change was moving from PWM to Forward/Backward. Originally, the level of light would indicate both the direction and speed of the motor to create a smooth actuation. This was also too complicated for the scope of the project, and wasn't even needed since the motor would reach the desired point faster without PWM.
1. The fourth change was changing the amount of signals that needed to be read on the acutation board. Since the split of the original group, the actuation board only needed to communicate with the light sensor, making the whole system a lot easier to program.
1. The fifth software change was in the way the sensor read the signal. Originally it was meant to check against multiple different thresholds to determine direction and speed, but with the elimination of PWM came the elimination of all but one threshold. This threshold made the whole motor movement a lot simpler, as anything above that value went forward and anything below went backward.