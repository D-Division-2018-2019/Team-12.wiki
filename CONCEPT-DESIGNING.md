## PROBLEM DEFINITION :

A computerised drawing machine is to prepared to draw patterns and design on cylinder as aspired by the client.It must be user friendly and draw desired pattern covering full extent of the cylinder.Complete drawing within 20 mins(min). The dimensions of the machine should be 30 cms in length , 20cms in breadth and 30 cms in height. Cost of the machine should not exceed Rs.4000/-. Diameter of cylinder being 7cm and height 25cm. It should be able to write on paper surface. Machine must be able to draw computerised patterns interacting with the computer, it should hold and rotate the cylinder and move the pen as required.Atlast indicate on completion of the process.

## USE CASE DIAGRAM:

![usecase](https://user-images.githubusercontent.com/42489709/45311774-c65ba380-b547-11e8-88c2-1e514170ce21.png)



 ## USE CASE :LOADING THE CYLINDER:
|Steps|User Action      | Machine Action       |
|-----|-----------------|----------------------|
|  1  |Switch on the Machine|     ***             |
|  2  |   ***              |Notification to load the cylinder|
|  3  | Load the cylinder|    ***                 |
|  4  |  ***                |Accept the cylinder   |
|  5  | ****                 |Hold the cylinder  |


## USE CASE: LOADING THE PEN:
|Steps|User Action      | Machine Action       |
|-----|-----------------|----------------------|
|   1   |   ***              |notification to load the pen|  
|   2| Load the pen    |           ***            |
|   3 |  ***               | Accept the pen       |
|   4  |   ***              | Hold the pen      |


   ## USE CASE :INPUT DATA:
|Steps|User Action     | Machine Action |
|-----|----------------|----------------|
|  1  | Input the data |     ***            |
|   2  |   ***            | Accept the data  |
|  3   |   ***             | Movement of pen |
|   4  |   ***             | Movement of cylinder|
|   5 |    ***            | Draw the design  |
|  6 |     ***           |  Notification after completion|
|  7  |Unload the cylinder|     ***             |



## List the functions of the system :
|Functions|
|---------|
|1.Code authentication|
|2.Holding and rotating the cylinder|
|3.Interaction of robot with computer|
|4.Indication of process after completion|
|5.Movement of the pen as required|


## List the tasks (action performed by the user)
|Function 1|Function 2|Function 3|
|----------|----------|----------|
|Loading materials|Data input|Unloading materials|
|Loding pen|Upload design pattern|Unloading pen|
|loading cylinder|               |Unloading cylinder|


# BLACK BOX:

![BB](https://user-images.githubusercontent.com/42583800/45318448-9ec20680-b55a-11e8-90a8-af6c42905e63.PNG)


## INPUTS AND OUTPUTS:
|INPUTS|OUTPUTS|
|------|-------|
|1.ELECTRICITY(ENERGY)|1.HEAT|
|2.DATA|2.DATA|
|3.LOADING PEN|3.PEN|
|4.CYLINDER|4.DESIGNED CYLINDER|



# GLASS BOX:

![glass box](https://user-images.githubusercontent.com/42583800/45306764-0ec09480-b53b-11e8-8699-567a8f428299.png)

## MORPHOLOGICAL CHART:

|    Function    |    Mean 1    |    Mean 2    |    Mean 3    |    Mean 4    |
|----------------|--------------|--------------|--------------|--------------|
|1.Design input |Computer  |Virtual drawing     |Cell phone             |  Scan image            | 
|2.Convey signal|Digital |Analog |Bio metric sensor| Gesture sensor|    
|3.Hold the cylinder  |Screw holder  | Rubber bush            |  Pneumatic holder            | Tool holder             |
|4.Microcontroller|8051|AVR| ARM |PIC    | 
|5.Notification|LED lights|Buzzers|LCD display| Audio message       |
|6.Sense the cylinder |Ultrasonic  | Pneumatic          |  Photoelectric          |   Capacitive           |
|7.Rotating and movements | Stepper motor    | Servo motor       |   DC Motor        |              |



# CONCEPTUAL DESIGN:


## DESIGN IDEA 1

![fig 0](https://user-images.githubusercontent.com/42583800/45356251-695ffc00-b5e0-11e8-9e42-77c7f6667f90.PNG)
### FEATURES

-Penholder moving along x axis draws on the rotating cylinder.

-Both cylinder and penholder movements are synchronised.

-Cylinder rotates along x axis as required.

-Takes ready image as pattern to draw on cylinder.

-Indicates the progress of the process.


## DESIGN IDEA 2

![fig](https://user-images.githubusercontent.com/42580332/45357353-9cf05580-b5e3-11e8-90db-6da348533fd4.jpg)
### FEATURES

-Cylinder is loaded vertically.

-Penholder moves along the length of the cylinder.

-Pen is connected to a y slider.

-The pen holder and slider holder revolves 360 degree. 

-Indicates the completion of process only.



## DESIGN IDEA 3
![3](https://user-images.githubusercontent.com/42498831/45400103-57c23700-b668-11e8-86cb-13e8d9ccd30b.jpg)

### FEATURES

-Cylinder is loaded  and rotated on the holder vertically.

-Penholder moves on the rack and pinion mechanism with the help of motor 
and the pen is moved horizintally with servo motor for adjusting.

-Cylinder rotates 360 degree during the process.

-Takes ready image as pattern to draw on cylinder.

-Indicates the completion of two half drawings on the cylinder. 



## DESIGN IDEA 4


![fig 0](https://user-images.githubusercontent.com/42583800/45352560-66600e00-b5d6-11e8-83bc-f340de47957f.PNG)
### FEATURES

-Cylinder loaded on stationary cylinder which does not rotate.

-An arm with 2 joints with pen at its end moves freeely about the cylinder 
to draw.

-Takes ready image as pattern to draw on cylinder.

-Indicates the process of completion at each step.

-The pen holder arm is capable of drawing at any point on the cylinder
with easy and speed.




