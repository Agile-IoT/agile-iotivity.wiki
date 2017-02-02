This tutorial shows how to deploy and test the IoTivity protocol for AGAIL. Everything is tested using a Raspberry PI 3 with Docker.

#Index
 * [Scenario](#scenario)
 * [Step 1) Prepare the RaspberryPi](#prep_rpi)
  * [1.1) Install Raspian](#install_raspian)
  * [1.2) First Boot](#first_boot)
  * [1.3) Setup an Internet Connection](#internet_connection)
  * [1.4) Updates](#updates)
 * [Step 2) Docker Setup](#docker_setup)
 * [Step 3) DBus Setup](#dbus_setup)
 * [Step 4) Deploy a DBus Launcher container](#deploy_dbus_cont)

#<a name="scenario"></a>Scenario
The scenario we are considering is the following:
![Scenario](https://cloud.githubusercontent.com/assets/20279163/22554083/36339b38-e95f-11e6-89fe-23a8a5a2aa35.png)

The AGAIL-IoTivity protocol is running on a RaspberryPi3 (RPi) inside a Docker container. It is equipped with Raspian (Version: September 2016) and IoTivity (Version: 1.2.0) compiled for ARM architecture. The protocol wants to interact with IoTivity servers that are running on RIOT-based nodes (they are SAMR21-XPRO boards) when it receives invokations from DBus. RIOT-based nodes implement the IoTivity-Constrained library, a lightweight implementation of the OCF specifications.

In order to deploy an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of it that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).

#<a name="prep_rpi"></a>Step 1) Prepare the RaspberryPi
Now, we download, install and configure the operating system for the Raspberry Pi. If you have already downloaded and configured your RPi, you can skip this part and go to the [Docker Setup](#docker_setup) step.

##<a name="install_raspian"></a>1.1) Install Raspian
First of all, we have to install Raspian on a Raspberry Pi. You can find SD images and tools on the [official wiki here](https://www.raspberrypi.org/documentation/installation/installing-images/).

##<a name="first_boot"></a>1.2) First boot
Remove the SD from your computer and insert it in the RPi. Connect the power adapter, a keyboard and the HDMI cable to the board. After some seconds, the desktop will be ready. 

For this tutorial, we assume we are using the board connected to a monitor. Everything can also be done through SSH connections.


##<a name="internet_connection"></a>1.3) Setup an Internet Connection
If you have a Wi-Fi enabled RPi, you can connect it to a Wi-Fi network. You can find [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) an exhaustive tutorial for the  board configuration. Otherwise, you can connect it to an Ethernet cable.

##<a name="updates"></a>1.4) Updates
Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ sudo apt-get update && sudo apt-get dist-upgrade
```
and accept any request. Now, you are ready to go to the next step.

#<a name="docker_setup"></a>Step 2) Docker Setup
This step installs Docker on a Raspberry PI 3 from [Hypriot](http://blog.hypriot.com/post/your-number-one-source-for-docker-on-arm/):
```
curl -s https://packagecloud.io/install/repositories/Hypriot/Schatzkiste/script.deb.sh | sudo bash
sudo apt-get install -y docker-hypriot docker-compose
sudo usermod -a -G docker pi
# you can make the group change effective without logout/login (http://superuser.com/questions/272061/reload-a-linux-users-group-assignments-without-logging-out)
sudo su - $USER
```

#<a name="dbus_setup"></a>Step 3) DBus Setup
With this step we install DBus and some libraries. 
```
 $ sudo apt-get update
 $ sudo apt-get install -y dbus libdbus-glib-1-dev python-dbus
```

#<a name="deploy_dbus_cont"></a>Step 4) Deploy a DBus Launcher container
With this step we deploy a Docker Container that runs a DBus daemon for AGAIL. Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ docker pull agileiot/agile-dbus-armv7l
 $ docker run -v ~/.agile_bus:/usr/src/app/.agile_bus agileiot/agile-dbus-armv7l
```
After the bootstrap phase, the daemon is running and the bus is ready.

