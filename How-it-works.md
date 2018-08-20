In order to launch the whole set of robot ROS subsystems and a remote control GUI, you have to be connected either directly to the WiFi AP configured on the RPi, or on a LAN (or WLAN) where both your pc and the robot are connected and visible to each other, with network interfaces configured to belong to the same subnet.

You can then modify the Bioloid IP address in the launch file (`gui.launch`) supplied with the raspbioloid_gui package, and issue the following commands on your remote machine:  

```
cd ~/ros_bioloid

source devel/setup.sh

export ROS_IP=your.own.ip.address
export ROS_HOSTNAME=your.own.ip.address
export ROS_MASTER_URI=http://your.own.ip.address:11311

roslaunch raspbioloid_gui gui.launch
```

Remember that you can get all the IP assigned to your machine (or to the robot) by issuing on each machine the command `hostname -I` and disambiguating among multiple addresses by querying more details with `ip address`