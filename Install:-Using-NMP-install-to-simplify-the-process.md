Procedure courtewsy of RoaddogLabs

This has been tested with Windows 7 under emulation on a Mac. It has also been tested with Windows 10 on a Windows computer.

##Installation Procedure:

1) Download node from https://nodejs.org/ I use the current version though the LTS version will work as well. Once finished the download appears as an .msi installer. Run it and you'll have node and npm.

2) Open the windows command prompt. This can be accessed by:

    For Windows 7
    a. Start menu
    b. All programs
    c. Accessories
    d. Command prompt

    For Windows 10
    Type CMD in the search box beside the start menu button 

3) The command prompt terminal opens in C:\Users\<YourUserName>. Remember in Win/DOS speak the ls command is dir and / is \ .

4) Check your node/npm install. Type "node -v && npm -v" (do not type the quotes)and press Enter. This should return the respective version numbers. If not, something has gone wrong with the node install.

5) Install LaserWeb3 and the dependencies by:
   Type "npm install laserweb" (do not type the quotes) and press Enter. It will create a node_modules directory if you don't already have one.

6) Change the directory to the  Laserweb directory 
    Type "cd node_modules\laserweb" (Do not type the quotes) and press Enter.

7) Start LaserWeb3
    Type "node server-smoothie.js" or "node server-grble.js" (do not type the quotes) depending which controller you are using and press Enter. LaserWeb3 should start.

