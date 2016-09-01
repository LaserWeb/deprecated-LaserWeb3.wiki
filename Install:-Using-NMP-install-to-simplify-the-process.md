Procedure courtewsy of RoaddogLabs

This has been tested with Windows 7 under emulation on a Mac. It has also been tested with Windows 10 on a Windows computer.

Installation Procedure:

1) Download node from https://nodejs.org/ I use the current version though the LTS version will work as well. Once finished the download appears as a .msi installer. Run it and you'll have node and npm.

2) Open the command prompt (terminal).

    start menu
    all programs
    accessories
    command prompt

3) The terminal opens in C:\Users\<YourUserName>. Remember in Win/DOS speak the ls command is dir and / is \ .

4) Check your node/npm install

    Run node -v && npm -v which should return the respective version numbers. If not, something happened in your node install.

5) Install LaserWeb3 and the dependencies

    Run npm install laserweb It will create a node_modules dir if you don't already have one.

6) Change dir to the laserweb dir

    Run cd node_modules\laserweb

7) Start LaserWeb3

    Run node server-smoothie.js and LaserWeb3 should start.

