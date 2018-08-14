## Requirements
* A 64 bit PC 
* Ubuntu 16.04
* A Wi-Fi USB dongle or integrated Wi-Fi modem

## Qt 5.11 installation
Qt is a cross-platform framework mainly targeted to GUI development.\
Although Qt libraries are C++ only, an official Python binding, named PySide2, 
has been released as a technical preview two months ago.\
We're going to install the C++ core libraries anyway, as they serve as the underlying infrastructure
for the binding itself.

Run the following commands in a command shell:
```
sudo apt install -y build-essential python python-pip libfontconfig1 mesa-common-dev libglu1-mesa-dev clang-6.0 libclang1-6.0 libclang-6.0-dev

wget http://download.qt.io/official_releases/qt/5.11/5.11.1/qt-opensource-linux-x64-5.11.1.run
chmod +x qt-opensource-linux-x64-5.11.1.run
./qt-opensource-linux-x64-5.11.1.run
```

Please follow the installation wizard.
Choose your installation path carefully, and write it down for future steps. 
In the components page, select "Qt 5.11.1/Desktop gcc", because we only need core libraries installation.

We need to add Qt to our $PATH:
```
echo export PATH=/path_to_qt_installation/5.11.1/gcc_64/bin:$PATH >> .bashrc
source .bashrc
```

Now we compile from sources and install the PySide2 binding and related tools:
```
git clone --recursive https://code.qt.io/pyside/pyside-setup
cd pyside-setup && git checkout 5.11.1
python setup.py build --ignore-git --jobs=8
sudo env "PATH=$PATH" python setup.py install --ignore-git --jobs=8
cd sources/pyside2-tools
cmake .
make
sudo make install
```

## ROS Kinetic installation
We need the Robotic Operating System framework on this machine too, in order to see which data the robot
publishes and make use of the services it offers on the network.
 
Add repository for ROS framework to package manager
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt -y update
sudo apt install -y ros-kinetic-ros-base python-rosinstall python-rosinstall-generator
```

## ROS workspace setup
We're going to compile and install the subpackages needed for communication (messages and services definitions) and for control purposes (the control panel).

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
catkin_make -DCATKIN_BLACKLIST_PACKAGES="motors;pico" --force-cmake -j4
catkin_make install
rospack profile
```
