# Project Introduction
In this project, I designed and built a pair of pinball flippers using 12V solenoids. These flippers were part of a larger pinball machine project that will be linked below but not detailed within this report. Flippers are a pivotal part of any pinball machine, and the mechanization of these flippers allows for much more consistent and quality gameplay. 
## Introduction to Solenoids
![image](https://github.com/fronklp/PinballFlippers/assets/148278491/59db1c32-0f15-4bb9-a6cb-82780944c175)
Solenoids such as the one above are used in a number of systems such as locks, starter motors, and... pinball machines! The component operates by taking in an electrical current which passes through its coil, which creates a magnetic field. This magnetic field activates a piston, causing the plunger to shoot out rapidly. The plunger stays extended until the current stops, removing the magnetic field and sending the plunger back to its resting position. Solenoids are very useful for pinball flippers because the rapid movement of the piston is strong enough to propel a ball across the playfield, and the solenoids will always act in a uniform manner.
## Components and Materials
- Solenoids: As explained previously, the solenoids were the main driver of this build. The motion created by the solenoids is directly transferred into the flipper itself, pushing the flipper forward in a way that will be demonstrated later in the report.
https://www.amazon.com/dp/B07Z4GDH31?psc=1&ref=ppx_yo2ov_dt_b_product_details 
- 12V Power Supplies: Since the solenoids are 12Vs, connecting them to a 12V power supply was one of the simplest ways to power them. These power supplies came with a 2-pin (+/-) adapter that allowed for the positive and negative wires of the Solenoid be easily connected. Each solenoid is powered by its own Power Supply. 
https://www.amazon.com/dp/B077PW5JC3?psc=1&ref=ppx_yo2ov_dt_b_product_details
- Pushbuttons: In order to control when the solenoids are being supplied with power, they are connected to the power supply through pushbuttons. Pressing the button would connect the circuit from the power supply to the solenoid, activating the solenoid.
- Breadboard + Wires: In order to connect the circuit containing the Solenoids, Power Supply and Push Buttons, I used a number of wires connected to a breadboard. This allowed for easy and reliable circuit connectivity.
- Cardboard: The pinball kit our team used was made of cardboard, and I used the cardboard flippers from the pinball kit. Cardboard is a hard enough material to apply the necessary force to the pinball.
- Bolts: The pinball flippers needed to turn around an axis that stayed in place, so I used a pair of bolts. They're very sturdy and allow for smooth rotation.
- Rubber Bands: Rubber bands are a very important part of this design. Each flipper is connected to a rubber band that pulls the flipper back to its initial position once the solenoid is deactivated.
## Initial Design
![IMG_7096](https://github.com/fronklp/PinballFlippers/assets/148278491/fb769c7d-c884-4c4f-96d8-4b7fa65f9575)
The initial design that I chose to implement can be seen above. The solenoid was attached below the play surface, and when activated, would push a piece of cardboard connected to the rotating axis of the bolt. The cardboard being pressed would cause the whole axis to rotate, including the flipper which was attached to the same axis above the playfield. The final piece of this design was the rubber band attached to the cardboard below the playing surface. This rubber band would pull the cardboard and axis back to its original position when the solenoid is deactivated. 

Without the rubber band, the force created from the solenoid was enough to rotate the flipper at least 20 degrees, which is ideal for hitting a pinball. However, the connection of the rubber band caused too much tension to allow the solenoid to fully extend, causing the flipper to only turn a few degrees. This is can most likely be attributed to the force being dampened during the multiple exchanges of force. The motion had to go through the following path: solenoid -> cardboard -> axle -> flipper. I decided that the best way to fix this issue was to eliminate the middle men of this equation and connect the solenoid directly to the flipper.
## Final Design & Results
![IMG_7104](https://github.com/fronklp/PinballFlippers/assets/148278491/e8537f21-9883-4fe6-bed6-f2f3e4266318)
_**Solenoid Inactive**_

![IMG_7105](https://github.com/fronklp/PinballFlippers/assets/148278491/34ac15cf-0f48-4a49-bae0-ee44f37e1983)
_**Solenoid Active**_

The final flipper design that I implemented was much simpler than the initial design. The solenoids are above the playfield and directly behind the flipper. When activated, the full force of the solenoid goes directly into the flipper, rotating it the desired 20 degrees. Once deactivated, the attached rubber band pulls the flipper back to its original position. One important design note is that the rubber band is attached through the back of the moving piston of the solenoid. This allows for less force of tension when the piston is extended, and increased tension when the piston goes back to its deactivated position. This was done in order to counter the issue of too much tension going against the force produced by the active piston which cause decreased flipper movement in the original design.

![IMG_7106](https://github.com/fronklp/PinballFlippers/assets/148278491/5d0eb9fd-4014-47ae-b820-880b1736c4e7)
**_Final Design_**

As you can see in the final design image, the flippers were set up on the board in a way that allows for the ball to roll between them if the player doesn't properly operate the flippers. This is a primary function of pinball, and is included in most pinball builds. Another important aspect to note in this image is the wiring. The solenoids both have two black wires which can be connected to positive or negative in either order. As you can see on the left solenoid, one of the black wires is connected directly to one of the two nodes on the 12V power supply adapter (green piece). The other node on the power supply is connected to a button on the breadboard. On the other side of the button is a wire that is soldered to the second black wire coming from the solenoid, completing the circuit. 

The right solenoid has an undiagnosed issue which causes it to not react to the press of the pushbutton around 30% of the time. When working on this solenoid, I soldered the solenoid's wire directly to the power supply adapter in order to keep the wire in place. The solenoid was correctly responding to button presses before I soldered the two components, which leads me to believe that soldering caused the issue. It's likely that some of the plastic on the adapter melted during soldering, causing the adapter to perform differently than intended and possibly overheat. Due to this issue, I decided not to solder the wires of the left solenoid to the power supply and instead stick the wires into the clamping system on the adapter. This is a less sturdy connection, but resulted in the right solenoid correctly responding to all button presses. 

Below are a few videos taken during the process of building this design.

First working flipper: https://youtube.com/shorts/xkW2wZFX9f0
 
Flipper hitting pinball: https://youtube.com/shorts/eK55cuEgOS4 

Both working flippers: https://youtube.com/shorts/pm4EHSCZJB4 

## Conclusion
I would consider this project to be a success, as the flippers are able to fulfill their intended use of hitting a pinball across the playing surface. There are a few quality changes that I would make to the design if I were to continue working on it. First, I would use larger push buttons as the buttons that were used in this design were small and difficult to interface with. I would also replace the rubber bands with springs, as springs are more likely to hold onto their initial structure as time goes on. This project gave me a great grasp of the design process as a whole, along with valuable experience of interfacing with electrical components.