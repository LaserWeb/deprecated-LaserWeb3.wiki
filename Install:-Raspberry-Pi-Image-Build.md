Start from a clean Rasbian image, on a Raspberry Pi 2 or 3

### Install Node version 4.x
```
wget https://nodejs.org/dist/v4.4.5/node-v4.4.5-linux-armv6l.tar.gz
tar -xvf node-v4.4.5-linux-armv6l.tar.gz
cd node-v4.4.5-linux-armv6l
sudo cp -R * /usr/local/
```

### Confirm you have the correct Node version
```
npm -v
```

     Should be at least 2.15.5

```
node -v
```

     Should be at least v4.4.5


### Install/update git

```
sudo apt-get update
sudo apt-get install git
```

### Download LaserWeb

```
cd /home/pi
git clone https://github.com/openhardwarecoza/LaserWeb3.git
cd LaserWeb3
npm install
```

### Manually start LaserWeb

```
cd /home/pi/LaserWeb3
node server-smoothie-smoothie.js   
```

or

```
cd /home/pi/LaserWeb3
node server-smoothie-grbl.js   
```


### Setup Systemd to automatically start LaserWeb

```
cp /home/pi/LaserWeb3/laserweb3.service /etc/systemd/system/laserweb3.service
sudo systemctl enable laserweb3.service
sudo systemctl start laserweb3
```

You can check the status of LaserWeb with
```
sudo systemctl status laserweb3
```

You can restart LaserWeb with
```
sudo systemctl restart laserweb3
```

The logs will get added to /var/log/syslog
