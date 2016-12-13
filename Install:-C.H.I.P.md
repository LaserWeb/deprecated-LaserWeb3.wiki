_Courtesy of Claudio Prezzi -> **NOT WORKING YET**_

##Use CHIP as a LaserWeb server and USB serial gateway
CHIP is a 9$ Linux mini computer (1/2 the size of a Rapberry Pi) with integrated WiFi, Bluetooth and USB host. You can get it from www.getchip.com.

###Getting started
Connect to chip via SSH and log in as user:`chip` (default password: `chip`) or use local console / teminal window.

###Install Node v6.x LTS
_See: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions for details._
```
sudo apt-get update
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

###Check Versions
```
npm -v
node -v
```
Versions should be: npm >= 3.10.9 | node >= v6.9.2.


###Install Build-Tools
```
sudo apt-get install -y build-essential
```

###Install Git
```
sudo apt-get install git
```

###Install LaserWeb3
```
cd /home/chip
git clone https://github.com/LaserWeb/LaserWeb3.git
cd LaserWeb3
sudo npm install serialport --build-from-source
sudo npm install
```

###Start LaserWeb server
```
cd /home/chip/LaserWeb3
node server.js   
```
