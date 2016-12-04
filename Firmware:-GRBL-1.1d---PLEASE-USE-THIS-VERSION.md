GRBL v1.1 is still in Beta. You can find it here https://github.com/gnea/grbl/

### Starting LaserWeb

Run 'node server.js'

### Configure settings in Grbl 1.1:
+ $10=0
+ $30=1000   (max. S-value for Laser-PWM)
+ $31=0      (min. S-value)
+ $32=1      (Laser Mode on)
+ $100=160   (steps/mm in X, depending on your pulleys and microsteps)
+ $101=160   (steps/mm in Y, depending on your pulleys and microsteps)
+ $110=10000 (max. rate mm/min in X, depending on your system)
+ $111=10000 (max. rate mm/min in Y, depending on your system)
+ $120=1000  (acceleration mm/s^2 in X, depending on your system)
+ $121=1000  (acceleration mm/s^2 in Y, depending on your system)
+ $130=400   (max. travel mm in X, depending on your system)
+ $131=300   (max. travel mm in Y, depending on your system)

(see https://github.com/gnea/grbl/blob/edge/doc/markdown/settings.md for details)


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
