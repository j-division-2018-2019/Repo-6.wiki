# Clustering of subsystems:
![img 1](https://user-images.githubusercontent.com/47117875/53485769-17873180-3aad-11e9-9f47-f74643e38952.png)

# Weight assigned to prioritized objective:
OBJECTIVES|WEIGHTAGE
-|-
**Stability with payload**|08
**Time Efficiency**|06	
**Safety with alarm system**|05	
**Compact**|04


# PUGH Chart:
OBJECTIVE|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4
-|-|-|-|-|-|
**Stability with payload**|08|++|Datum|--|+					
**Time Efficiency**|06|+|Datum|++|0					
**Safety with alarm system**|05|0|Datum|0|0					
**Compact**|04|-|Datum|+|0					
**+Score**|-|22|0|16|08					
**-Score**|-|4|0|16|0					
**Total**|-|18|0|0|08


					
# Justification:
Design idea no|Obective|Score Given|Justification
-|-|-|-|
1.|**stability with payload**|++|Since there are 4 clamps, the support is more to prevent falling		
-|**Time Efficiency**|+|Speed can be accordingly customised as we are using gear train
-|**Safety with alarm**|0|No different from datum
-|**Compact**|-|More number of components like gear train is used and there are 2 more clamps involved than the Datum which makes the design complex from the Datum and there is a considerable increase in the size.
2.|**stability with payload**|Datum|
-|**Time Efficiency**|Datum|	
-|**Safety with alarm**|Datum|	
-|**Compact**|Datum|	
3.|**stability with payload**|--|Mechanical claws are used in which there is a possibility of the load slipping and falling		
-|**Time Efficiency**|++|Since rollers are used, the speed will be comparatively more		
-|**Safety with alarm**|0|No different from Datum		
-|**Compact**|+|The size of the component container is significantly small which makes it more compact 		
4.|**stability with payload**|+|Electromagnetic container is used which keeps the load connected to the robot inturn keeping the stability intact		
-|**Time Efficiency**|0|The movement is piston linked and can be increased through the actuator		
-|**Safety with alarm**|0|No different from the Datum		
-|**Compact**|0|No more compact than Datum


# Selected Design:**Design idea 1**
![img 2](https://user-images.githubusercontent.com/47117875/52975462-a92adb00-33eb-11e9-9715-6d1a581c9d6e.jpg)

# Identified List of Subsystems:
SL NO.|SUBSYSTEM NAME
-|-
1.|**STORAGE SYSTEM**|	
2.|**INPUT/OUTPUT SYSTEM**|	
3.|**TRANSPORTATION SYSTEM**|	


# System Interaction Details Table:

## Storage System:
**|INPUT/OUTPUT SYSTEM|TRANSPORTATION UNIT|
|-|-|-|
ENERGY INTERACTION|0|0
DATA INTERACTION|0|0
MATERIAL INTERACTION|0|1
SPECIAL INTERACTION|0|1	
Explanation: Material interaction is there between storage and transportation units as the payload is received from the storage unit which is to be transported. Spatial interaction is also present with transportation unit which serves the above purpose.

## Input/Output System:
**|STORAGE SYSTEM|TRANSPORTATION UNIT|
|-|-|-|
ENERGY INTERACTION|0|0
DATA INTERACTION|0|1
MATERIAL INTERACTION|0|0
SPECIAL INTERACTION|0|0	
Explanation:Data interaction is present between Input/Output and Transportation units as the signal from the user is received by the transportation unit via Input/Output unit which initiates the moving mechanism.

## Transportation System:
**|STORAGE SYSTEM|INPUT/OUTPUT SYSTEM|
|-|-|-|
ENERGY INTERACTION|0|0
DATA INTERACTION|0|1
MATERIAL INTERACTION|1|0
SPECIAL INTERACTION|1|0	
Explanation:Data interaction is present between Transportation and Input/Output units as the signal from the user is received by the transportation unit via Input/Output unit which initiates the moving mechanism.Material interaction is there between transportation and storage units as the transportation unit depends upon the storage unit to receive the payload which is to be transported. Spatial interaction is also present with storage unit which serves the above intention.
		
				
# Components Hierarchy:

SUBSYSTEMS|COMPONENTS|
-|-|
STORAGE SYSTEM|	Hook
INPUT/OUTPUT SYSTEM|App/Remote/Joystick and Buzzers and LED lights for alerting		
TRANSPORTATION SYSTEM|CLamps linked to Gear Train and an Actuator to run it.


