## MOTOR SIZING

|SL NO |OBJECT|MASS(in kg) |AREA(in mm^2)|VOLUME(in mm^3) |  
|------|------|------------|-------------|----------------|
|01|Cleaner shaft  1|0.172 |5637.065|17029.687|
|02|Cleaner shaft  1|0.172 |5637.065|17029.687|
|03|Conveyor belt|0.039|78576.86|38836.83|


*Total mass of the slider crank(m) = 0.383 kg*

*Torque= total mass * radius*
 Torque = m X r

         =0.383kg X 2.0 cm

         =0.766 kg-cm
### Therefore, 1 DC Motor of 60 rpm is required.

|SLNO|OBJECT|QUANTITY|VOLTAGE| CURRENT|
|----|------|--------|-------|--------|
|01|DC Motor|1|12V|300mA|
|02|Arduino UNO|1|5V|100mA|

Factor Of Safety(FOS)=1.2
|CURRENT * FOS|
|-------------|
|300*1.2=360mA|
|100 X 1.2=120mA|

### The total power required:-
12V-360mA

5V-120mA
 
### Battery Specifications
Battery runtime= 5 hours
|VOLTAGE|AMPERE-HOURS|
|-------|------------|
|12|1.8Ahr|
|5|0.6Ahr|