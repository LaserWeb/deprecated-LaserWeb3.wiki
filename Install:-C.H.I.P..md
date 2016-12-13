##USE 9$ CHIP from www.getchip.com as LW3 Server

_Courtesy of Claudio Prezzi_

Connect to chip via SSH and log in as user:`chip` (default password: `chip`).

###Install **Node v6.x LTS**
_See: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions for details._
```
sudo apt-get update
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

###Check versions
```
npm -v
node -v
```
Versions should be: npm >= 3.10.9 | node >= v6.9.2.


###Install**Build-Essentials**
```
sudo apt-get install -y build-essential
```

###Install Git
```
sudo apt-get install git
```

###Install Python
```
sudo apt-get install python
```

###Install LaserWeb3
```
cd /home/chip
git clone https://github.com/LaserWeb/LaserWeb3.git
cd LaserWeb3
sudo npm install
```

###Start LaserWeb server
```
cd /home/chip/LaserWeb3
node server.js   
```
