### Default settings

LaserWeb3's default settings won't work with grbl. For LW3 to work at all, you must remove the unrecognized codes before you try to do anything.

+ Under Start G-Codes, M80 is unrecognized.
+ Under End G-Codes, M81 is unrecognized.

Other options:

+ grbl supports G1, so you can leave Laser On and Laser Off blank. (too be tested, AFAIK)
+ For End G-Code, you could just home (G28) but M20 should also shut down the laser and air-assist.
