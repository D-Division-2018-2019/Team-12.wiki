
## SUB-SYSTEM LIST
![UKH](https://user-images.githubusercontent.com/42580332/45581655-d95fd200-b8bf-11e8-9045-1ce90a5334a7.png)

## FUNCIONAL STRUCTURE WITH CLUSTRING
![FF](https://user-images.githubusercontent.com/42580332/45581696-8a666c80-b8c0-11e8-810f-336d744195a1.png)

## CLUSTERING
![fig 0](https://user-images.githubusercontent.com/42583800/45581974-7709d000-b8c5-11e8-8a0b-e8784d8cabdd.PNG)

## COMPONENT HIERARCHY

![fig 0](https://user-images.githubusercontent.com/42583800/45581989-bc2e0200-b8c5-11e8-81b7-c2db1c151ecb.png)
## GEOMETRIC LAYOUT

![gll](https://user-images.githubusercontent.com/42498831/45581636-7837fe80-b8bf-11e8-9c34-5b3e259002b3.png)

## INTERACTIONS BETWEEN SUBSYSTEMS

* WRITING UNIT

| INPUTS       | CYLINDER HOLDING UNIT| DRAWING UNIT|
|--------------|----------------------|-------------|
|1.MATERIALS   |                   1  |        0    |
|2.ENERGY      |                   0  |        0    |
|3.DATA        |                   1  |        0    |
|4.SPATIAL     |                   1  |        0    |


* CYLINDER UNIT 

| INPUTS       | WRITING UNIT         | DRAWING UNIT|
|--------------|----------------------|-------------|
|1.MATERIALS   |                    0 |          0  |
|2.ENERGY      |                    0 |          0  |
|3.DATA        |                    0 |          1  |
|4.SPATIAL     |                   0  |       0     |


* DRAWING UNIT

| INPUTS       | CYLINDER HOLDING UNIT| WRITING UNIT|
|--------------|----------------------|-------------|
|1.MATERIALS   |                    0 | 0           |
|2.ENERGY      |                    1 | 1           |
|3.DATA        |                    1 | 1           |
|4.SPATIAL     |                    1 | 1           |



