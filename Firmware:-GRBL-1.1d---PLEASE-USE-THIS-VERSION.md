GRBL v1.1 is still in Beta. You can find it here https://github.com/gnea/grbl/

### Starting LaserWeb

Run 'node server.js'

### Configure new Laser Mode settings in Grbl 1.1:
+ $30=1000 (max. S-value for Laser-PWM)
+ $31=0    (min. S-value)
+ $32=1    (Laser Mode on)

### Settings - GCODE
The shown examples under Settings - GCode should not be blindly followed for Grbl. Please find your own settings.

Often working example:
+ Start G-Code: $X and M3S0 (each on one line)
+ Laser On Command: empty
+ Laser Off Command: empty
+ PWM max S value: 1000 (depending on $30 setting of Grbl)
+ Homing sequence: $H
+ End G-Code: M5S0 and G0X0Y0 (ech on one line)
+ Travel Moves (mm/s): 30 (depending on your machine)
+ LaserTest Power: S value for test shot (depending on your laser and usage)
+ LaserTest Duration: in ms (0 means permanent for toggle on/off)
