## MOTOR SIZING and BATTERY SIZING

|SL NO |OBJECT|MASS(in kg) |AREA(in mm^2)|VOLUME(in mm^3) |  
|------|------|------------|-------------|----------------|
|01|Cleaner shaft  1|0.172 |5637.065|17029.687|
|02|Cleaner shaft  1|0.172 |5637.065|17029.687|
|03|Conveyor belt|0.039|78576.86|38836.83|


Weight of one 10 cm PVC pipe = 60g Weight of Shaft = 5g Weight of pinion = 75g

Total weight of rotating part, M = 60 + 5 + 75 = 140g ~ 0.150kg

Coefficient of friction, n = 0.25 Coefficient of gravity, g = 9.8m^2/s

Force = n * M * g = 0.25 * 0.150 * 9.8 = 0.3675N

Radius of Disc, r = 101mm = 10.1cm Torque, T = F * r = 0.3675 * 0.1 = 0.03675Nm = 0.375kgcm Factor of safety, FOS = 1.5

Required torque = T * FOS = 0.375 * 1.5 = 5.6kgcm

Therefore , we require 200 rpm DC motor

**POWER CALCULATIONS**

|Components	|Quantity	|Voltage (in Volts)	|Current (in mA)|
|---------|------------------|---------------------|---------------------|
|DC motor	|    1	     |           5	   |            300      |
|LED Bulbs	 |   2	     |           5	   |             30      | 
|Arduino	 |   1	     |          5-12	   |            100      |
|PIR Sensor	 |   1	     |           5	   |             60      | 
|Buzzer	         |   1	     |           5	   |             30      |
| LCD DISPLAY	 |   1	     |           5	   |             1       |
|Total	          |    ---	|      ----	   |            521      |
Required Total Current = 521 * 1.5 = 650mA

Therefore, We need an adapter of 12v 650 mA