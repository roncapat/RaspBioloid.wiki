## Requirements
- Raspberry Pi 3 (or newer);
- UPS Pico Shield HW 3.0 (or newer);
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
ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

Get the local IP address
```
hostname -I
```

Now you can move to any machine on your LAN and connect via SSH. It is recommended to assign the rPi a fixed IP address by adding a MAC rule to your network configuration. 
```
echo the.rpi.ip.addr bioberry | sudo tee -a /etc/hosts
ssh-keygen -f "/home/patrick/.ssh/known_hosts" -R the.rpi.ip.addr
ssh-keygen -f "/home/patrick/.ssh/known_hosts" -R bioberry
ssh bioloid@bioberry -oHostKeyAlgorithms='ssh-rsa'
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
sudo apt install -y ros-kinetic-ros-base ros-kinetic-phidgets-imu ros-kinetic-dynamixel-sdk python-rosinstall python-rosinstall-generator python-wstool python-dev python-serial python-smbus python-jinja2 python-xmltodict python-psutil python-pip python-rpi.gpio build-essential git libusb-dev i2c-tools
```

## ROS workspace setup
```
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
cd ~
mkdir -p ros_bioloid/src
cd ~/ros_bioloid
catkin_make
cd src
git clone --recurse-submodules https://github.com/roncapat/RaspBioloid.git
cd ~/ros_bioloid
export ROS_LANG_DISABLE=genlisp:gennodejs:geneus
catkin_make -DCATKIN_BLACKLIST_PACKAGES="raspbioloid_gui" --force-cmake -j4
rospack profile
```

## Peripheral setup
Fix read/write permissions for USB2AX
```
sudo adduser bioloid dialout
```

Fix read/write permissions for Phidgets Spatial 3/3/3 
```
echo "SUBSYSTEMS==\"usb\", ACTION==\"add\", ATTRS{idVendor}==\"06c2\", ATTRS{idProduct}==\"0033\", MODE=\"666"\" | sudo tee /etc/udev/rules.d/99-phidgets.rules
```

The UPS Pico Shield includes FSSD feature. FSSD stands for "File Safe ShutDown", and consists of a system daemon that monitors the power sources. If the battery runs out of charge, or the user presses the FSSD button, the rPi will safely shutdown.

```
cd ~
git clone https://github.com/modmypi/PiModules.git
cd ~/PiModules/code/python/package
sudo python setup.py install
cd ~/PiModules/code/python/upspico/picofssd
sudo python setup.py install
sudo systemctl enable picofssd.service
sudo systemctl start picofssd.service

printf "
i2c-dev
i2c-bcm2708
rtc-ds1307
" | sudo tee /etc/modules

printf "
enable_uart=1
dtparam=i2c_arm=on
enable_uart=1
dtoverlay=i2c1-bcm2708,i2c-rtc,ds1307
" | sudo tee -a /boot/config.txt

printf "
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
sleep 4; hwclock -s &
exit 0
" | sudo tee /etc/rc.local

printf "
[Unit]
Description=Bioloid Pico rele' enabler during system uptime
After=rc-local.service

[Service]
Type=oneshot
RemainAfterExit=true
ExecStart=/usr/sbin/i2cset -y 1 0x6B 0x0C 0x01
ExecStop=/usr/sbin/i2cset -y 1 0x6B 0x0C 0x00

[Install]
WantedBy=multi-user.agent
" | sudo tee /etc/systemd/system/pico-rele.service

sudo systemctl enable pico-rele.service

sudo apt-get -y remove fake-hwclock
sudo update-rc.d -f fake-hwclock remove

sudo perl -0777 -i.bak -pe 's%if \[ -e /run/systemd/system \] ; then\n    exit 0\nfi%#if \[ -e /run/systemd/system \] ; then\n#    exit 0\n#fi\n%igs' /lib/udev/hwclock-set

sudo reboot

sudo hwclock -w
sudo hwclock -r

```

At the time of writing, i2c does not works out-of-the-box; a workaround [proposed here](https://github.com/raspberrypi/firmware/issues/828) has done the trick for us. 
We included a copy of the required overlay in this repo. A reboot is needed.
```
sudo cp ~/ros_bioloid/src/RaspBioloid/i2c1-bcm2708.dtbo /boot/overlays
```

## Wireless hotspot setup
In order to have a 0-wires setup, we need to create a WiFi network with the rPi acting as AP. 
The robot will be then controlled on WiFi connection. 
```
nmcli radio wifi on
nmcli con add type wifi ifname wlan0 con-name Bioloid autoconnect yes ssid Bioloid
nmcli con modify Bioloid 802-11-wireless.mode ap 802-11-wireless.band bg ipv4.method shared
nmcli con modify Bioloid wifi-sec.key-mgmt wpa-psk
nmcli con modify Bioloid wifi-sec.psk "put_the_password_you_like_here"
nmcli con modify Bioloid connection.autoconnect true
nmcli con up Bioloid
```

## PolicyKit authorizations
By default, PolicyKit rules associated to the Logind daemon does not allow to shut down system in remote or "inactive" sessions without a password request. As the ROS node that manages the UPS Pico board needs to trigger FSSD, and could be launched remotely as part of a ROS launch configuration on a remote machine, we need to loosen a bit the authorization for shutdown.

Check the PolicyKit version:
```
pkcheck --version
```
If the version is < 0.106 (if you used Ubuntu 16.04 as advertised, it should be the case):
```
printf "
[Shutdown Robot]
Identity=unix-user:bioloid
Action=org.freedesktop.login1.power-off;
ResultAny=yes
" | sudo tee /etc/polkit-1/localauthority/50-local.d/it.unige.dibris.bioloid.pkla
```

Otherwise, if you have a newer version:
```
printf "
polkit.addRule(function(action, subject) {
  if (action.id == "org.freedesktop.login1.power-off"){
    if (subject.user == "bioloid") {
      return polkit.Result.YES;
    }
  }
});
" | sudo tee /usr/share/polkit-1/rules.d/it.unige.dibris.bioloid.rules

```

then, you should reboot.