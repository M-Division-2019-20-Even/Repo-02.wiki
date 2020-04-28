# 3-D IMAGES.
###  SUB-SYSTEM:BASE.
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200414_154352556.jpg)
###  SUB-SYSTEM:MOVING UNIT.
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200414_154655021.jpg)
###  SUB-SYSTEM:PLAYING UNIT.
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200414_153649720.jpg)
###  SUB-SYSTEM:DRIVING UNIT.
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/Screenshot%20(9).png)
###  SYSTEM:
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/Screenshot%20(8).png)
# CIRCUITS                
### Driving Unit
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/Screenshot_20200419-144927.png)      
### Playing Unit
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/Screenshot_20200419-144923.png)
### System                                                                                        
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/WhatsApp%20Image%202020-04-25%20at%2018.42.05.jpeg)
# 3D MODELS ZIP FILE
[https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/3D.zip](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/3D.zip)
# ALGORITHM
|||
|-|-|
|step 1| Start [Main supply to be given]|
|step 2|If started, goto step 4 and step 5.|
|step 3|Else goto step 6.|
|step 4|[Description and initialization]|
||int ledPin=13 [select the pin for the LED]|                                                                            
||pinMode(ledPin,OUTPUT) [declared the ledPin as an output]|                                                          ||servo1.write(110) [put finger at starting position]|                                                                 
||servo2.write(71) [position slider at starting position]|
||servo3.write(slidepos) [move the slider servo to key position]|                                                    
||servo1.write(85) [move finger down and press the key]|                                                             
||servo2.write(110) [pick the finger back up]|                                                                      
|step 5|voiod loop()|                                                                                                
||{|                                                     
||playkey(slidepos) [in loop play key function is called to play the tune]|                                         
||}|                                                                                                               
|step 6|Stop [off the main]|      
# MOTOR SIZING
   We will need 2 servo motors.1 metal servo and another toy servo.                                                        
   ### METAL SERVO                                                                                                        
   T=Fxr                                                                                            
   T=mxgxr                                                                                         
   T=0.2x9.8x0.1                                                                      
   T=0.196x1.5(FACTOR OF SAFETY)                                                         
   T=0.294Nm                                                                 
   Hence,torque required=0.294Nm                                                 
   ### TOY SERVO
   T=Fxr                                                                                                       
   T=mxgxr                                                                                               
   T=0.02x9.8x0.07                                                                                     
   T=0.01372x1.5(FACTOR OF SAFETY)                                                                              
   T=.02058Nm                                                                                                 
   Hence,torque required=0.02058Nm                                                                      
# BATTERY SIZING
CURRENT REQUIRED FOR METAL SERVO(MG-90)=550mAx1x2=1100mA                                                                                                                                                                      
CURRENT REQUIRED FOR TOY SERVO(SG-90)=250mAx1x2=500mA                     
# BILL OF MATERIALS.
|Sl.No|Material|Specifications|Quantity|
|-|-|-|-|
|1|Foam sheet|Thickness=10mm Dimensions=60cmx60cm|1|
|2|Foam sheet|Thickness=12mm Dimensions=60cmx60cm|1|
|3|Nuts and bolts|M5,50mm|25|
|4|Nuts and bolts|M4,75mm|20|
|5|Aluminium rod|l=40cm,d=6mm|3|
|6|Acrylic sheet|6mm,6cmx9cm|1|
|7|Nylon pipe|l=30cm,d=8mm|1|               
|8|Wire|L=40cm|1|     
|||Male-Male|10| 
|9|Ardino|Mega 2560|1|
|10|Servo motor|Toy servo|1|
|||Metal servo|1|
|11|Piano||1|
|12|Beard board||1|
