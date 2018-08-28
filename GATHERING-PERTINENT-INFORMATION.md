## INTRODUCTION:

 Robotics is an exceptional engineering science that deals with the design,modelling,control and use of robots.Today robots helps people in many aspects in daily life and these are used in wide range that is from small toys to industrial robots. Robots are particularly programmed by computers that are capable of doing series of action automatically.[1.1]

As the technology increases, robots not only become self-sufficient through autonomous behaviour but actually manipulate the world around them. Robots are capable of amazing feats of strength, speed, and seemingly intelligent decisions; however this last ability is entirely dependent upon the continuing development of machine intelligence and logical routines.[1.2]


The robot is a  drawing machine that creates a text and images using pens, markers. The creators build it as a useful tool in industries as well as an easy and interchangeable way to decorate the vessels, glass, etc., The robot draws its image either from an app or from files that users upload themselves. And the machine should reach its goal within desired time.Basically our project, cylindrical drawing robot- Here the robot arm is used and the pen attached with it is used to  move across xy plane. The control system may be embedded within or users upload themselves.[1.3]

![fig 0](https://i.ytimg.com/vi/gTH3VjvCfpA/maxresdefault.jpg)
*   Figure 1: Drawing robot[i.1]

##  EXISTING SOLUTIONS:

   An inkjet printer could be a great example for us to look into and there are many more other gadgets having same 
   function but the surface could be different.Robots drawing on cylindrical objects are rarely seen and used.We easily 
   get machines and robots drawing on plane surface .There are some models done by enthusiasts wherein computer operated 
   arduino microcontroller do desired design and pattern on plane surfaces .Studying these machines a robot can be made 
   with simultaneously moving pen and cylinder using a arduino microcontroller as per needed pattern.  
Example 
https://www.hackster.io/gatoninja236/cnc-part-picking-machine-744ea2

## DRAWBACKS OF EXISTING MODELS:
* High budget.
* Use of four stepper motor.
* There are very few cylindrical drawing robot existing.

## ADVANTAGES OF OUR MODEL:
   *  Low budget.
   *  Use of two stepper motor.
   *  Use of only one X-axis slide along with simultaneous rotation of cylinder.
   *  Desired design can be drawn.

Example of our expected project
https://www.instructables.com/id/Mini-CNC-Plotter-Arduino-Based/

##  DIY PROJECTS ON CYLINDRICAL DRAWING ROBOT:

1.Drawing robot from www.instructables.com
-https://youtu.be/4-5kw9dnq-o

 DIY Projects made using CD driver
 coupled with arduino microcontroller

2.Drawing robot from creative buzz.org
https://www.youtube.com/watch?v=atkGcfnsK3A

Drawing machine with x y axis search

3.DIY Arduino CNC machine4
https://www.instructables.com/id/DIY-Arduino-Drawing-Machine/

4.Egg drawing robot (youtube)
https://www.youtube.com/watch?v=0votjYVGK3o

5.Polar drawing machine (engineersgarage.com)
https://www.youtube.com/watch?v=u6XwKxZuxqk

6.CNC drawing machine(forum.arduino.cc)
https://www.youtube.com/watch?v=xnZI0ovzb4c

##  COMPONENTS AND SUBCOMPONENTS USED:

| SL no  |    Components required  |      Working principle      |                        Links                          |
|--------|-------------------------|-----------------------------|-------------------------------------------------------|
|   1    |     Arduino UNO         |    Microcontroller          |(https://store.arduino.cc/arduino-uno-rev3  )          |
|   2    |     Pen holder            | For proper design making|                                                       |
|   3    |   Bread board       |      For connections|           (https://en.wikipedia.org/wiki/Breadboard) |
|   4    |     USB Cable             |    Interactor |                                                       |
|   5    |    X Axis slider      |                           |                                                       
|   6    | 2 Axis Stepper motor Driver |Theory of operation for magnets|   (https://www.youtube.com/watch?v=l7u7Vda_uyI) |
|   7    |  Mg90S Metal Gear Servo   |  Positioning using feedback  |                                                
|   8    |     Rectifier          |                                  |  https://en.wikipedia.org/wiki/Rectifier    |
|   9    |     2M Belt set           |Power transmission element|                                                |
|   10   |     Soldering kit         |Heat is generated when current is passsed through high resistant|       |                                             
|   11   |   2 Pcs Nema 17 Stepper motor |    Accurate positioning    |(https://reprap.org/wiki/NEMA_17_Stepper_motor)|
|   12   |      Mechanics kit        |                                  |                                                
|   13   |   Jumper wires            |     Conductivity                | (https://en.wikipedia.org/wiki/Jump_wire)  |                                 |   14   |   Cylinder holder         |    spring              |                                           |



## DETAILS OF COMPONENTS AND SUBCOMPONENTS:
* **Arduino UNO** - Arduino is a micro-controller which is used to coordinate actuators using sensors and commands sent by the IDE. Arduino boards are able to read inputs.[b]
* **Stepper motor**-A stepper motor is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed.[a]
* **Bread board**- It is a construction base for prototyping of electronics. This makes it easy to use 
for creating temporary prototypes and experimenting with circuit design.[a]
* **Stepper motor driver**-A stepper motor drive is a circuit which is used to drive or run a stepper motor. It is often called a stepper motor driver. A stepper motor drive usually consists of a controller, a driver and the connections to the motor.[a]
* **Servo motor-** A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.[c]
* **Jumper wires**-A jump wire is an electrical wire, or group of them in a cable, with a connector or pin at each ends,which is normally used to interconnect the components of a breadboard or 
other prototype or test circuit, internally or with other equipment or components, without soldering.[a]


##  SOFTWARE USED : 
 1. Arduino IDE
https://www.arduino.cc/en/Guide/Windows
 1. Matlab(with arduino IO)
http://playground.arduino.cc/Interfacing/Matlab

## COST ESTIMATION:

| SI no  |    Components required     |      Cost(in Rs)            |
|--------|----------------------------|-----------------------------|
|   1    |       Arduino Kit          |         700                |
|   2    |      Mechanical kit        |         399                 |                
|   3    |      Stepper motor         |        1250                 |
|   4    |(Mg 90s) Metal gear servo   |         370                 |                             
|   5    |     2M belt set            |         325                 |                             
|   6    |     X - Axis slidder       |         700                 |                             
|   -    |         TOTAL              |        3744                 |


## DIRECT SOLUTION  AVAILABLE:
 
**SOLUTION 1**: 
Following steps given in www.instructables.com under DIY arduino controlled bot.
* Assembling parts according to plan
* Connections as required
* Prepare frame for the machine
* Connecting pen arm 
* Code for arduino

**SOLUTION 2**
CNC plotter using CD Driver -Arduino based taken from www.istructables.com as shown in fig 2.1
Parts list
* Arduino uno,breadboard,2*L293d ICs Motor Driver,Mini servo Motor,2*DVD/CD Drives

* First disassemble two dvd\cd drives and take off them the stepper motors

* Attach the stepper rails and cylinder holder

* Curcuit connections involving one microcontroller ,stepper driver,ICs,ets

* Testing the components 

* Uploading the CNC code

                                                          
![fig 2.1](https://cdn.instructables.com/F0P/ZJ2X/IDZSI2P0/F0PZJ2XIDZSI2P0.LARGE.jpg)
* Fig 2. Drawing robot [i.2]


## RELATED IMAGES:

![Figure 1.cylindrical drawing robot](https://cdn.instructables.com/F8D/TRF0/I85QOYNN/F8DTRF0I85QOYNN.LARGE.jpg)
* Fig 3.Cylindrical Drawing robot [i.3]


Mini CNC Machine Arduino Based & Adafruit Driver Motor L293D V1 & 2*Mini Stepper CD/DVD Player

![Figure 2. Drawing robot](https://cdn.instructables.com/FIZ/EIWS/IN4TTEHR/FIZEIWSIN4TTEHR.LARGE.jpg?auto=webp&crop=3:2)

* Fig 4.Drawing robot [i.4]



![Figure 3. Pattern designing on egg](https://i.ytimg.com/vi/0votjYVGK3o/hqdefault.jpg)

* Fig 5.Example for Cylindrical drawing machine [i.5]



![fig 4](http://www.projehocam.com/wp-content/uploads/minicncdevre.jpg)

* Fig 6.Basic diagram of connections [i.6]


## REFERENCES:

[1.1] Introduction https://www.sciencedirect.com/

[1.2] Introduction https://www.sine.edu.com/

[1.3] Introduction https://en.wikipedia.org/wiki/Robot

[i.1] (https://i.ytimg.com/vi/gTH3VjvCfpA/maxresdefault.jpg)

[i.2] (https://cdn.instructables.com/F0P/ZJ2X/IDZSI2P0/F0PZJ2XIDZSI2P0.LARGE.jpg)

[i.3] (https://cdn.instructables.com/F8D/TRF0/I85QOYNN/F8DTRF0I85QOYNN.LARGE.jpg)

[i.4] (https://cdn.instructables.com/FIZ/EIWS/IN4TTEHR/FIZEIWSIN4TTEHR.LARGE.jpg?auto=webp&crop=3:2) 

[i.5] (https://i.ytimg.com/vi/0votjYVGK3o/hqdefault.jpg)

[i.6] (http://www.projehocam.com/wp-content/uploads/minicncdevre.jpg)



## BOOK:
 [a]Brock craft ,Arduino projects for dummies,John Wiley & sons,ltd. Choosing your Arduino or Arduino kit Working of breadboards
link for the book refered
 https://books.google.co.in/books?id=YM8AQKa9nHIC&printsec=frontcover&dq=arduino+projects&hl=en&sa=X&ved=0ahUKEwi3uqr0yo3dAhUDSY8KHeTcBlAQ6AEIKTAA#v=onepage&q=arduino%20projects&f=false

[b]Enrique Ramos Melgar and Ciriaco Castro Diez,ARDUINO and KINECT PROJECTS.Kinect Driven Drawing Robot (chapter 8)





link of the book refered
https://books.google.co.in/books?id=FkvCeLBgFA0C&printsec=frontcover&dq=arduino+drawing+robot&hl=en&sa=X&ved=0ahUKEwiD3pzIzo3dAhUiSo8KHdVtDgMQ6AEIKDAA#v=onepage&q=arduino%20drawing%20robot&f=false

[c] Page no.176
https://books.google.co.in/books?id=FkvCeLBgFA0C&printsec=frontcover&dq=arduino+drawing+robot&hl=en&sa=X&ved=0ahUKEwiD3pzIzo3dAhUiSo8KHdVtDgMQ6AEIKDAA#v=onepage&q=arduino%20drawing%20robot&f=false


## JOURNAL: 
ARDUINO USAGE GUIDE
Leo Louis,WORKING PRINCIPLE OF ARDUINO AND USING ITAS A TOOL FOR STUDY AND RESEARCH,International Journal of Control, Automation, Communication and Systems (IJCACS), Vol.1, No.2, April 2016
https://airccse.com/ijcacs/papers/1216ijcacs03.pdf

### Webpages:
The Drawing Machine
https://create.arduino.cc/projecthub/kramick/the-drawing-machine-05f7df

Youtube

https://www.youtube.com/watch?v=2VFOU-WUQIY&t=67s

https://www.youtube.com/watch?v=E9p_zA0w-XM

