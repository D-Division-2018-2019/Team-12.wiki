## USE CASE DIAGRAM:

![USE CASE](https://user-images.githubusercontent.com/42489709/45231605-23f2b480-b2ea-11e8-9a7b-e6118e953d27.png)


 ## USE CASE :LOADING
|Steps|User Action      | Machine Action       |
|-----|-----------------|----------------------|
|  1  |                 |Indicate empty to user|
|  2  | Load the cylinder|                     |
|  3  |                  |Accept the cylinder   |
|  4  | Load the pen    |                        |
|  5  |                 | Accept the pen       |


   ## USE CASE :INPUT DATA
|Steps|User Action     | Machine Action |
|-----|----------------|----------------|
|  1  | Input the data |                 |
|   2  |               | Accept the data  |
|   3 |                | Draw the design  |
|  4  |                |  Notification after completion|
|  5  |Unload the cylinder|                  |


# BLACK BOX


![fig 0](https://user-images.githubusercontent.com/42583800/45174015-61dad480-b227-11e8-9252-ca5fd9a60dc4.png)


# GLASS BOX:


![GLASS BOX](https://user-images.githubusercontent.com/42580332/45232434-0115cf80-b2ed-11e8-8fb1-0ed06b325b56.png)



# CONCEPTUAL DESIGN


## DESIGN IDEA 1

-Cylinder is loaded on the holder horizontally.

-Penholder moving along x axis draws on the rotating cylinder.

-Both cylinder and penholder movements are synchronised.

-Cylinder rotates along x axis as required.

-Takes ready image as pattern to draw on cylinder.

-Indicates the progress of the process.

## DESIGN IDEA 2


-Cylinder is loaded vertically.

-Penholder moves along the curve of the cylinder.

-Penholder moves along both y axis.

-Completes the drawing in parts.

-Only simple design possible ,complete design needs to be coded.

-Indicates the completion of process only.



## DESIGN IDEA 3


-Cylinder is loaded on the holder horizontally.

-Penholder moves 180 degree about the cylinder completing half 
drawing on cylinder at a stretch.

-Cylinder rotates 180 degree only once during whole process.

-Takes ready image as pattern to draw on cylinder.

-Indicates the completion of two half drawings on the cylinder. 



## DESIGN IDEA 4


-Cylinder loaded on stationary cylinder which does not rotate.

-An arm with 2 joints with pen at its end moves freeely about the cylinder 
to draw.

-Takes ready image as pattern to draw on cylinder.

-Indicates the process of completion at each step.

-The pen holder arm is capable of drawing at any point on the cylinder
with easy and speed.


## MORPHOLOGICAL CHART:

|    Function    |    Mean 1    |    Mean 2    |    Mean 3    |    Mean 4    |
|----------------|--------------|--------------|--------------|--------------|
|1.              |              |              |              |              | 
|2.              |              |              |              |              |
|3.              |              |              |              |              |
|4.              |              |              |              |              |