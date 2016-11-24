This tutorial shows how to deploy and test IoTivity among RaspberryPi and RIOT-based nodes.

#Index
* [Scenario](#scenario)
* [Step 1) Prepare the RaspberryPi](#prep_rpi)
  * [1.1) Install Raspian](#install_raspian)
  * [1.2) First Boot](#first_boot)
  * [1.3) Setup an Internet Connection](#internet_connection)
  * [1.4) Updates](#updates)
* [Step 2) Install IoTivity on a RaspberryPi](#iotivity_setup)

#<a name="scenario"></a>Scenario
The scenario we are considering is the following:

**TODO: add scenario image**

The IoTivity client is running on a RaspberryPi3 (RPi). It is equipped with Raspian (Version: September 2016) and IoTivity (Version: 1.2.0) compiled for ARM architecture. The client wants to interact with IoTivity servers that are running on RIOT-based nodes (they are SAMR21-XPRO boards). They implements the IoTivity-Constrained library, a lightweight implementation of OCF specification for constrained nodes.
In order to deploy an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of it that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).

#<a name="prep_rpi"></a>Step 1) Prepare the RaspberryPi
Now we download, install e configure the operating system for the Raspberry Pi. If you have already downloaded and configured your RPi, you can skip this part and go to the [IoTivity Setup](#iotivity_setup) step.

##<a name="install_raspian"></a>1.1) Install Raspian
First of all, we have to install Raspian on a Raspberry Pi. You can find SD images and tools on the [official wiki here](https://www.raspberrypi.org/documentation/installation/installing-images/).

##<a name="first_boot"></a>1.2) First boot
Remove the SD from your computer and insert it in the RPi. Connect the power adapter, a keyboard and the HDMI cable to the board. For this tutorial, we assume we use the board connected to a monitor. Everything can also be done through SSH connection.
After some seconds after the power on, the desktop will be ready.

##<a name="internet_connection"></a>1.3) Setup an Internet Connection
If you are using a RPi3, you can connect it to a Wi-Fi network. You can find [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) an exhaustive tutorial the board configuration. Otherwise, you can connect it to an Ethernet cable.

##<a name="updates"></a>1.4) Updates
Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ sudo apt-get update && sudo apt-get dist-upgrade
```
and accept any request. Now, you are ready to go to the next step.

#<a name="iotivity_setup"></a>Step 2) Install IoTivity on a RaspberryPi