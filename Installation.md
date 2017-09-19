# Setting up the Infoscreen
## Installing Base System
Installing the Base System is pretty easy and can be done in three simple steps:  

1.  Download the [latest release](https://github.com/debian-pi/raspbian-ua-netinst/releases/latest) of the [raspbian-ua-netinst](https://github.com/debian-pi/raspbian-ua-netinst) and flash it to the SD-Card  
**OR**  
Download [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/) and flash it to the SD-Card.
2.  Copy `installer-config.txt` into `/` of the SD-Card  
3.  Connect the pi to the internet and power it up. The script will install the system  

If you are using the net image, the last Step may take some time (ETA 90 Minutes)

## Configuration
Congratulations! You have successfully installed the Raspbian image! Now it's time to configure it. Therefore, log in as `root` at infoscreen.ifsr.de (you may use the IP instead of the hostname if there is an old Infoscreen instance still running). The password is `fsrberry`, as usual. You can also attach a screen and a keyboard to the Pi and do the configuration there.

At first, run `apt-get update` and `apt-get dist-upgrade` to update the system.

Then run `download-mibs` to configure all SNMP-Modules.

Run `dpkg-reconfigure locales` and select the locales you want to use and set a standard locale.

Run `dpkg-reconfigure tzdata` and set the correct timezone.

Add a new user named `pi` to the system. We recommend using the same password the root account has.
```
adduser pi
```

Next, add the `pi` user to the sudoers file using the `visudo` command. Add the following line to the file:
```
pi ALL=(ALL) NOPASSWD:ALL
```

## Installing Python and nodejs
Then, download, unpack and install the latest release of **python3**. This is necessary since Debians/Raspbians package management sucks and doesn't provide the required Python version (3.5+) for Wheezy ARMv7, unfortunately.

```
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz
tar xzf Python-3.5.2.tgz
cd Python-3.5.2 && sed -ie 's/^#zlib/zlib/' Modules/Setup.dist
./configure --enable-optimizations
make -j4
make test
make install
```

Now would be an excellent time to get a coffee, do your homework or get some sleep. This will take hours. Seriously.

```
cd ..
rm -rf Python-3.5.2*
```

It is time to install Node.js to use electron

```
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
apt install nodejs
```

## Setup the Infoscreen itself
You can now switch to the `pi` user and clone the infoscreen repository:
```
su pi
cd /home/pi
git clone https://github.com/fsr/infoscreen.git
cd infoscreen
sudo pip3 install -r requirements.txt
npm install
```
Copy the `backend.json.example` file in the middleware folder to `backend.json` and provide it with the required information.

## Setup the Bürostatus
```
cd /home/pi
git clone https://github.com/fsr/buerostatus.git
cd buerostatus
sudo pip3 install -r requirements.txt
```

## Setup the Printerscript
```
cd /home/pi
git clone https://github.com/fsr/printer-monitor.git
cd printer-monitor/pi
sudo pip3 install -r requirements.txt
```

## Final Steps
This final steps are needed to autostart everything and configure the lightdm
```
sudo cp deployment/infoscreen /etc/init.d/
sudo update-rc.d infoscreen enable
sudo ./deployment/lightdm.sh
sudo ./deployment/cron.sh
```
