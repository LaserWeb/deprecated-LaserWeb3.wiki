(Note: Although these instructions were written for Windows, they are general and should apply to other operating systems.)


`1.`  Download and install Arduino IDE 1.6.x for your operating system from https://www.arduino.cc/en/Main/Software

`2.`  Install Arduino ESP8266 support using the Additional Boards Manager.

`2.1:` Start Arduino and open the Preferences window.

`2.2:` In the Additional Board Manager URLs field, enter http://arduino.esp8266.com/stable/package_esp8266com_index.json. Multiple URLs can be added by separating them with commas.

`2.3:` Open the Boards Manager from Tools > Board > Board Manager menu and install the ESP8266 platform. After installation, select the ESP8266 board from Tools > Board menu.

`3.`  Download and install the following libraries:

`3.1:`  WifiManager: https://github.com/tzapu/WiFiManager#install-through-library-manager

`3.2:`  arduinoWebSockets: https://github.com/Links2004/arduinoWebSockets

`4.` Download WiFiManager.h and websocketserver.ino from https://github.com/openhardwarecoza/LaserWeb3/tree/master/ESP8266%20Wifi%20Bridge

`4.1:`  Open the WiFiManager library directory in the Arduino folder and replace the WifiManager.h file with the new WiFiManager.h file downloaded in Step 4.

`4.2:`  Open the websocketserver.ino.ino sketch downloaded in Step 4 in the Arduino app.

`5.` Prepare your ESP8266 for sketch upload.

![Preparing ESP8266](wifibridge.png)

`5.1:`  Connect the ESP8266 to a USB to TTL serial adapter with a 3.3V pin as shown. Note: powering the ESP8266 with 5V will damage the ESP8266.  The USB to TTL serial adaptor may require installation of a driver to work.

`5.2:`  Connect the USB to TTL serial adapter to your computer and in the Arduino app, select the port the adaptor is connected to.

`6.`  From the Arduino app, upload the websocketserver.ino.ino sketch to the ESP8266.

`6.1`  Note: If required for testing, uncomment  https://github.com/openhardwarecoza/LaserWeb3/blob/master/ESP8266%20Wifi%20Bridge/websocketserver.ino/websocketserver.ino.ino#L116 - to delete the saved AP details on each reboot to make sure the WifiManager starts. This is unwanted in general use, so line 116 should be commented out with a // in front.

`7.`  Disconnect the ESP8266 from the USB to TTL serial adapter. Connect power to the ESP8266.  Connect the TX pin on the ESP8266 to RX (pin 0.3) on the Smoothie, and the RX pin on the ESP8266 to TX (pin 0.2) on the Smoothie. Power up the ESP8266 and Smoothie.

`8.`  On your computer, connect to the Emblaser2 WiFi access point and follow the instructions in the pop-up windows  to connect the ESP8266 to your local Wifi.

`6.1`  Switch back to your local wifi (Animation below shows the details).

`9.`  Update LaserWeb to the version released on 12 October 2016 or newer and start LaserWeb.

`10.` In LaserWeb, select the connection as ESP8266, and connect to the IP assigned to the ESP8266 by the DHCP server on your router.  An IP scanner has been implemented to help identify the ESP8266 IP address.

![Setting Up Wifi](wifibridge.gif)