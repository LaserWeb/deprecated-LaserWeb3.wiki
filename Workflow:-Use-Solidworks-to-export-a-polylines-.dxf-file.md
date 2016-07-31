LaserWeb likes “polyline” artwork. Using Solidworks we can export Polyline .DXF files easily.


1. Draw a circle in Solidworks
2. Go to File – Save As   select .dxf  then select options and make sure “Export all splines as polylines” is selected.
3. Then Press OK
4. Now fire up LaserWeb  and load your DXF file that you just created
5. Go to CAM tab and set your laser power and speed.
6. Press Generate G-Code

G-CODE  should look similar to this below without a bunch of M3/M5 commands

(NB:How do I format the gcode to be line after line?)

G0 X3 Y1.5

G1 F1500 X3 Y1.5 Z0

G1 F1500 X2.998 Y1.574 Z0 S0.40
G1 F1500 X2.993 Y1.647 Z0 S0.40
G1 F1500 X2.984 Y1.72 Z0 S0.40
G1 F1500 X2.971 Y1.793 Z0 S0.40
G1 F1500 X2.955 Y1.864 Z0 S0.40
G1 F1500 X2.935 Y1.935 Z0 S0.40
G1 F1500 X2.912 Y2.005 Z0 S0.40
G1 F1500 X2.886 Y2.074 Z0 S0.40
G1 F1500 X2.856 Y2.141 Z0 S0.40
G1 F1500 X2.823 Y2.207 Z0 S0.40
G1 F1500 X2.787 Y2.271 Z0 S0.40