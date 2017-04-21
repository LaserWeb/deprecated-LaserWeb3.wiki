Start from a clean Rasbian image, on a Raspberry Pi 2 or 3

### Install Node  6.x
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
apt-get install -y nodejs
```

### Confirm you have the correct Node version
```
npm -v
```
NPM version should be >= 3.10.10
```
node -v
```
NodeJS version should be >= 6.9.4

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
node server.js   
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
