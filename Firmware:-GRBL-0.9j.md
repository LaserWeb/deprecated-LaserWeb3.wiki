# **Please use Grbl 1.1  - older versions are dangerous: pause etc doesn't turn off the laser!﻿**

### Starting LaserWeb

Run 'node server-grbl.js'


### Settings- GCODE
The shown example GCODE under Settings -  GCode should not be blindly followed for Grbl.   Since Grbl does not support MCodes like M80,  etc

+ Homing sequence for Grbl is '$H' 
+ Start sequence: entirely up to you.  Usually a home command,  and maybe enabling Coolant (M8)  (which you can hook up to a solenoid to control your air assist
+ End sequence:  entirely up to you,  but if you had an Enable coolant command in your start sequence,  its probably a good idea to turn it off in your end gcode (M9) 
+ Max PWM S Value:  Grbl  = 255
+ Laser On Command:  M3
+ Laser Off Command:  M5