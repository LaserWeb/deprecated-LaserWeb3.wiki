Welcome to the LaserWeb3 wiki!

## Windows

Procedure courtesy of @fuininthefalls (Anthony Bolgar)

On Windows 7 and above, please use the following instructions. We are assuming from a vanilla Windows installation so your mileage may vary depending on things you already have installed. If you find conflicts, please let us know via a GitHub Issue

###Prerequisites:

1. Download and install Node.js version Node LTS from https://nodejs.org/en/download/
2. Install Google Chrome if not already installed
3. Download and install Git For Windows from https://git-scm.com/download/win
4.  Upgrade your Smoothie based controller to the latest Edge build of the firmware.  This is NB - LaserWeb3 wont work with old builds.
5.  Uninstall old versions of node.js (version 0.12 etc) - we are going to need a clean install of Node 4 LTS

###LaserWeb install instructions:

1.  Start a windows command prompt by typing "cmd" in windows search (do not type the quotes)
2.  Type:  cd \
3.  Type "git clone https://github.com/openhardwarecoza/LaserWeb3.git" (do not type the quotes)
4.  Type "cd LaserWeb3" (do not type the quotes)
5.  Type "npm install" (do not type the quotes)
6.  Optionally: Enter npm install serialport@4.0.0-beta3 (I am running on 4.0.0Beta3 and it seems much more stable than the old v2.0.0) 


The software is now installed.

###To start the software:

1.	Start a windows command prompt by typing "cmd" in windows search (do not type the quotes) 
2.	In the command prompt window type "cd \laserweb3" at the command prompt (do not type the quotes)
3.	In the command prompt window type "node server.js" at the command prompt (do not type the quotes)
4.	Start the google Chrome web browser (software is only tested to work with Chrome)
5.	At the top of the Chrome window type "localhost:8000" in the web address bar (do not type the quotes)

You should now see the software in the Chrome browser window.


## Ubuntu

Outdated, please help us with updated procedures
Old instrucions was https://github.com/openhardwarecoza/LaserWeb/wiki/Installation

## Mac

###Prerequisites:

1. Download and install Node.js version Node LTS from https://nodejs.org/en/download/
2. Install Google Chrome if not already installed
3. Download and install Git For Windows from https://git-scm.com/download/mac
4.  Upgrade your Smoothie based controller to the latest Edge build of the firmware.  This is NB - LaserWeb3 wont work with old builds.
5.  Uninstall old versions of node.js (version 0.12 etc) - we are going to need a clean install of Node 4 LTS


###LaserWeb install instructions:

1.  Open Terminal app
2.  At this point you will be on root of your user profile, its recommended to install Laserweb here
3.  Type "git clone https://github.com/openhardwarecoza/LaserWeb3.git" (do not type the quotes)
4.  Type "cd LaserWeb3" (do not type the quotes)
5.  Type "npm install" (do not type the quotes) - you'll get an error about node serialport. ignore that
6.  Enter "npm install serialport@4.0.0-beta3" (I am running on 4.0.0Beta3 and it seems much more stable than the old v2.0.0)

The software is now installed.

###To start the software:

1.	Open Terminal app 
2.	In the command prompt window type "cd \laserweb3" at the command prompt (do not type the quotes)
3.	In the command prompt window type "node server-smoothie.js"  OR  "node server-grbl.js"  OR  "node server-marlin.js" at the command prompt (do not type the quotes)  (Pick which firmware you are running) (At the time of writing, Marlin and Grbl is WIP)
4.	Start the google Chrome web browser (software is only tested to work with Chrome)
5.	At the top of the Chrome window type "localhost:8000" in the web address bar (do not type the quotes)

You should now see the software in the Chrome browser window.
## Vagrant, Docker, etc

Outdated, please help us with updated procedures
Old instrucions was https://github.com/openhardwarecoza/LaserWeb/wiki/Installation

## Update to the current build

While on windows cmd or Apple / Lunix Terminal in the Laserweb3 directory type "git pull" (do not type the quotes) to get you version updated.