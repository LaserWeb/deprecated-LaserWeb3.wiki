# Welcome to the LaserWeb3 wiki!


## VERY IMPORTANT - AFTER INSTALLATION ALWAYS START BY UPDATING TO THE LATEST BUILD

While on Windows CMD or Apple / Linux Terminal in the Laserweb3 directory type "git pull" (do not type the quotes) to get your version updated.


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

1.  Start a windows command prompt by typing "cmd" in windows search 
2.  Type:  cd \
3.  Type "git clone https://github.com/openhardwarecoza/LaserWeb3.git" 
4.  Type "cd LaserWeb3" 
5.  Type "npm install" (note we test on SerialPort v3.1.2 - if you have issues make sure that you use the same

The software is now installed.

###To start the software:

1.	Start a windows command prompt by typing "cmd" in windows search 
2.	In the command prompt window type "cd \laserweb3" at the command prompt 
3.	In the command prompt window type "node server-smoothie.js"  

NBNBNB AS OF JUNE 2016 I HAVENT HAD TIME TO ADD MARLIN AND GRBL TO LASERWEB3.   SEE THE OPEN ISSUES.WE'LL   GET THERE WHEN WE ARE DONE WITH SMOOTHIEWARE.  IF YOU WANT TO HELP,  PLEASE FORK. AND CONTRIBUTE.  OR,  JUST SPEND THE LITTLE BIT OF MONEY AND GET YOURSELF SOME SMOOTHIEWARE BASED CONTROLLER.  STOP HOLDING YOURSELF BACK WITH ARCHIAC HARDWARE (8BIT)

4.	Start Google Chrome 
5.	At the top of the Chrome window type "localhost:8000" in the web address bar

Note: Node.js will ask you to grant it access the first time you run the server

You should now see the software in the Chrome browser window.


#####Create a bat / cmd file on windows to update and run the server and open Chrome with LaserWeb ( thanks Maxime Favre )
1. Open Notepad
2. Copy the following but change directory and server type
CD \
CD \laserweb3 ( or the complete path to you Laserweb folder )
git pull
start node server-smoothie.js
start C:\"your location here"\chrome.exe --app="http://localhost:8000/"
3. Save as type the name you want to call this file ( example LW3.cmd ) and select at the bottom "all files" then save
4. Just double click the file on the saved location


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
4.  Type "cd LaserWeb3" 
5.  Type "npm install" (do not type the quotes) - you'll get an error about node serialport. ignore that

The software is now installed.

###To start the software:

1.	Open Terminal app 
2.	In the command prompt window type "cd \laserweb3" at the command prompt (do not type the quotes)
3.	In the command prompt window type "node server-smoothie.js"  

NBNBNB AS OF JUNE 2016 I HAVENT HAD TIME TO ADD MARLIN AND GRBL TO LASERWEB3.   SEE THE OPEN ISSUES.  WE'LL GET THERE WHEN WE ARE DONE WITH SMOOTHIEWARE.  IF YOU WANT TO HELP,  PLEASE FORK. AND CONTRIBUTE.  OR,  JUST SPEND THE LITTLE BIT OF MONEY AND GET YOURSELF SOME SMOOTHIEWARE BASED CONTROLLER.  STOP HOLDING YOURSELF BACK WITH ARCHIAC HARDWARE (8BIT)


4.	Start Google Chrome 
5.	At the top of the Chrome window type "localhost:8000" in the web address bar (do not type the quotes)

You should now see the software in the Chrome browser window.

##Create a script file on OSX ( should work on Linux ) to update and run the server and open Chrome with LaserWeb
1. Open TextEdit
2. Copy the following but change directory and server type
cd laserweb3 ( or the complete path to you Laserweb folder )
git pull
start node server-smoothie
google-chrome http://localhost:8000
3. Save the file to your preferred location, choose a cool name
4. Remove the .txt extension from the file
5. open terminal an make the file executable by typing "chmod 744 yourfilename" ( you need to be in the same folder )
6. Double click to run Laserweb3


## Ubuntu

Outdated, please help us with updated procedures
Old instructions were https://github.com/openhardwarecoza/LaserWeb/wiki/Installation


## Vagrant, Docker, etc

Outdated, please help us with updated procedures
Old instrucions was https://github.com/openhardwarecoza/LaserWeb/wiki/Installation

## Update to the current build

While on Windows CMD or Apple / Linux Terminal in the Laserweb3 directory type "git pull" (do not type the quotes) to get your version updated.