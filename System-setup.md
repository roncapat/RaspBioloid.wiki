## Requirements
- Raspberry Pi 3 (or newer);
- SD card (recommended Class 10 with at least 16 GB of space);
- A PC running a Linux distro (recommended Ubuntu 16.04 or 18.04).

## System image installation
- Plug the SD card in your system;
- Run the following commands. Note that `/dev/sdx` has to be replaced with the real device identifier associated with your SD card. 
``` bash
wget https://ubuntu-mate.org/raspberry-pi/ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
sudo apt-get install gddrescue xz-utils
unxz ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
sudo ddrescue -D --force ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img /dev/sdx
```
- Move the SD card from the Linux host to the Raspberry Pi;
- Connect mouse, keyboard and an HDMI screen to the board. Connection to internet-enabled LAN thru an RJ45 cable is also recommended and will be required in the next paragraph of this guide.
- Connect power. After some reboots, the Ubiquity setup will popup. 
- Select language, location, keyboard layout. 
- Use `bioloid` as username and `bioberry` as hostname. Choose to log in automatically.
- Wait for completion and the last reboot.

## Preliminary setup
Open a terminal on the Raspberry Pi (CTRL+T).

Enable SSH access
```
sudo /lib/systemd/systemd-sysv-install enable sshguard
sudo /lib/systemd/systemd-sysv-install enable ssh
```

Get the local IP address
```
hostname -I
```

Now you can move to any machine on your LAN and connect via SSH. It is recommended to assign the rPi a fixed IP address by adding a MAC rule to your network configuration. 
```
echo the.rpi.ip.addr bioberry | sudo tee -a /etc/hosts 
ssh bioloid@bioberry
```

Upgrade the firmware
```
sudo rpi-update
```

Add repository for ROS framework to package manager
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt -y update
apt-cache search ros-kinetic
```

Remove unneeded packages and services
```
sudo apt purge -y firefox cups cups-* thunderbird scratch snapd ubuntu-mate-welcome vlc pidgin fonts-nanum youtube-dl minecraft-pi
sudo apt autoremove
sudo systemctl disable ureadahead.service
sudo systemctl mask ureadahead.service
sudo rm /etc/modules-load.d/cups-filters.conf
```

Update packages
```
sudo apt -y upgrade
```

Install required packages for RaspBioloid
```
sudo apt install -y ros-kinetic-desktop-full python-rosinstall python-rosinstall-generator python-wstool python-dev python-serial python-smbus python-jinja2 python-xmltodict python-psutil python-pip python-rpi.gpio build-essential git libusb-dev i2c-tools
```

## ROS setup
```
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
cd ~
mkdir -p ros_bioloid/src
cd ros_bioloid
catkin_make
```

## Peripheral setup
```
sudo adduser bioloid dialout
echo "SUBSYSTEMS==\"usb\", ACTION==\"add\", ATTRS{idVendor}==\"06c2\", ATTRS{idProduct}==\"0033\", MODE=\"666"\" | sudo tee /etc/udev/rules.d/99-phidgets.rules
echo "dtparam=i2c_arm=on" | sudo tee -a /boot/config.txt
```

[Workaround proposed here](https://github.com/raspberrypi/firmware/issues/828)
```
cd ~/ros_bioloid/src
git clone --recurse-submodules -j4 git@github.com:roncapat/RaspBioloid.git
cd RaspBioloid
sudo cp i2c1-bcm2708.dtbo /boot/overlays
echo "dtoverlay=i2c1-bcm2708" | sudo tee -a /boot/config.txt
```
```
cd ~
git clone git@github.com:modmypi/PiModules.git
cd ~/PiModules/code/python/package
sudo python setup.py install
cd ~/PiModules/code/python/upspico/picofssd
sudo python setup.py install
sudo systemctl enable picofssd.service
sudo systemctl start picofssd.service
```

sudo reboot
