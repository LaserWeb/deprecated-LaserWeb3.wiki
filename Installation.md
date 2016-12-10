_Here you get instructions to install LaserWeb3 on different platforms._

###General
LaserWeb consists of two parts:
- Backend: A node-server which serves the webpage for LaserWeb and is a bridge for frontend to USB (serial) connection.
- Frontend: A web-application which should be opened in Chrome browser (or Chromium).

###Requirement
- LaserWeb needs Nodejs v6.x LTS to run:   
Go to <https://nodejs.org/en/download> for download and installation instructions for your platform.
- You need Git to download or update LaserWeb:  
Go to <https://git-scm.com/download> for download an installation instructions for your platform.
- You should have Google Chrome (or Chromium) browser to run LaserWeb:  
Got to <https://www.google.com/chrome/browser/desktop/index.html> for download and installation instructions for your platform.

###Install LaserWeb3
Open a command window and enter the following commands:

    cd \
    git clone https://github.com/LaserWeb/LaserWeb3.git
    cd LaserWeb3
    npm install

###Update LaserWeb

    git pull

###Run LaserWeb
Navigate to the folder, where LaserWeb is installed and type:
`node server.js`