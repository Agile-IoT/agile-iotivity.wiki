This tutorial shows how to deploy and test IoTivity among RaspberryPi and RIOT-based nodes.

#Index
* [Scenario](#scenario)
* [Step 1) Prepare the RaspberryPi](#prep_rpi)
  * [1.1) Install Raspian](#install_raspian)
  * [1.2) First Boot](#first_boot)
  * [1.3) Setup an Internet Connection](#internet_connection)
  * [1.4) Updates](#updates)
* [Step 2) Install IoTivity on a RaspberryPi](#iotivity_setup)
  * [2.1) Clone the Agile-IoTivity Repo](#clone_agile_iotivity)
  * [2.2) Start the installation script](#start_installation)
* [Step 3) Setup the RIOT-OS building environment on a RaspberryPi](#riot_setup)
* [Step 4) Prepare RIOT nodes](#prep_riot_nodes)
  * [4.1) Download RIOT code](#download_riot)
  * [4.2) Node detection](#node_det)
  * [4.3) Deploy the Server](#deploy_server)
  * [4.4) Deploy the Border Router](#deploy_br)
* [Step 5) Run the scenario](#run_scenario)
  * [5.1) Start the Border Router](#boot_scenario)
  * [5.2) Check the Server reachability](#check_server)

#<a name="scenario"></a>Scenario
The scenario we are considering is the following:

**TODO: add scenario image**

The IoTivity client is running on a RaspberryPi3 (RPi). It is equipped with Raspian (Version: September 2016) and IoTivity (Version: 1.2.0) compiled for ARM architecture. The client wants to interact with IoTivity servers that are running on RIOT-based nodes (they are SAMR21-XPRO boards). They implements the IoTivity-Constrained library, a lightweight implementation of OCF specification for constrained nodes.
In order to deploy an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of it that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).

#<a name="prep_rpi"></a>Step 1) Prepare the RaspberryPi
Now, we download, install and configure the operating system for the Raspberry Pi. If you have already downloaded and configured your RPi, you can skip this part and go to the [IoTivity Setup](#iotivity_setup) step.

##<a name="install_raspian"></a>1.1) Install Raspian
First of all, we have to install Raspian on a Raspberry Pi. You can find SD images and tools on the [official wiki here](https://www.raspberrypi.org/documentation/installation/installing-images/).

##<a name="first_boot"></a>1.2) First boot
Remove the SD from your computer and insert it in the RPi. Connect the power adapter, a keyboard and the HDMI cable to the board. For this tutorial, we assume we are using the board connected to a monitor. Everything can also be done through SSH connections.
After some seconds after the power on, the desktop will be ready.

##<a name="internet_connection"></a>1.3) Setup an Internet Connection
If you have a Wi-Fi enabled RPi, you can connect it to a Wi-Fi network. You can find [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) an exhaustive tutorial for the  board configuration. Otherwise, you can connect it to an Ethernet cable.

##<a name="updates"></a>1.4) Updates
Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ sudo apt-get update && sudo apt-get dist-upgrade
```
and accept any request. Now, you are ready to go to the next step.

#<a name="iotivity_setup"></a>Step 2) Install IoTivity on a RaspberryPi
Now, we compile and install IoTivity 1.2.0 on a RaspberryPi.

##<a name="clone_agile_iotivity"></a>2.1) Clone the Agile-IoTivity Repo
Open a terminal window and type
```
 $ git clone https://github.com/Agile-IoT/agile-iotivity
```
this command download the entire repo.

Now, enter in the agile-iotivity folder typing
```
 $ cd agile-iotivity
```

##<a name="start_installation"></a>2.2) Start the installation script
Inside this folder there is a script called `install_iotivity.sh`, run it by typing
```
 $ sudo -k ./install_iotivity.sh
```
The terminal will prompt:
```
IoTivity will be installed with the following settings:

TARGET_OS: linux
TARGET_ARCH: arm
TARGET_TRANSPORT: ALL
SECURED: 0tart the Border Router
RELEASE: yes
ROUTING: EP
BUILD_SAMPLE:OFF
IoTivity Version: 1.2.0
IoTivity working directory: /home/pi/agile-iotivity/iotivity_wdir

If you agree type Y otherwise N: 
```
If you enter Y, the setup starts, otherwise it exits. You can change this configuration by editing the **#Setup Params** section inside the file.
The installation step requires some hours (usually 2/3 hours on a RPi3).

Whet it finishes you can go to the next step.

#<a name="riot_setup"></a>Step 3) Setup the RIOT-OS building environment on a RaspberryPi
With this step we install the building environment for RIOT-OS on a RaspberryPi. We will install only tool-chain for ARM architecture and native. 
Go to the root directory of the `agile-iotivity` repository and type
```
$ sudo -k install_build_env_RIOT.sh
```
When it finishes, the environment is ready.

Go to the next Step!

#<a name="prep_riot_nodes"></a>Step 4) Prepare RIOT nodes
During this step, we will flash an IoTivity server and the Border Router on nodes.

##<a name="download_riot"></a>4.1) Download RIOT code
Open a terminal window and type
```
 $ git clone https://github.com/mattiantonini/RIOT
 $ cd RIOT
 $ git checkout pkg/iotivity
```
Now, Iotivity examples are available.

##<a name="nodes_det"></a>4.2) Nodes detection
Now, connect your nodes to the USB ports, go to `/examples/iotivity_examples/server/` and type
```
 $ make list-ttys
```
This command shows the list of USB-Connected nodes. The output will be similar to
```
/sys/bus/usb/devices/2-1.3: Atmel Corp. EDBG CMSIS-DAP serial: 'ATML2127031800001234', tty(s): ttyACM0
/sys/bus/usb/devices/2-1.4: Atmel Corp. EDBG CMSIS-DAP serial: 'ATML2127031800004321', tty(s): ttyACM1
```
We will use Serial Numbers in order to identify the designed node during the compilation phase.

##<a name="deploy_server"></a>4.3) Deploy the Server
We are in `/examples/iotivity_examples/server/`. Now, we compile compile and flash the server on the node, so type
```
 $ make all BOARD=samr21-xpro
 $ make flash BOARD=samr21-xpro SERIAL=server_node_serial
```
After this step the server is ready on the node. Finally, we open the node terminal in order to see the shell output by typing
```
 $ make term BOARD=samr21-xpro SERIAL=server_node_serial
```

##<a name="deploy_br"></a>4.4) Deploy the Border Router
Now, we flash the Border Router code on a node. Move to `/example/iotivity_examples/br_fw` and type
```
 $ make all BOARD=samr21-xpro
 $ make flash BOARD=samr21-xpro SERIAL=br_node_serial
```
When the flashing finishes, the BR is ready. You can go to the next step.

#<a name="run_scenario"></a>Step 5) Run the Scenario
Our scenario is ready to be used.

##<a name="boot_scenario"></a>5.1) Start the Border Router
You should be in `RIOT/examples/iotivity_examples/br_fw`, if not go to this directory. Now, reset every node by pressing the RESET button on board and type
``` 
$ PORT=/dev/ttyACM0 make term
```
It creates and configures a TAP interface. We have to complete the routing strategy by typing in the border router console
```
 > ifconfig 7 add 2001:db8::2
 > fibroute add :: via 2001:db8::1 dev 7
```
Now, the network is ready and configured as follow:
```
 Serial Port: /dev/ttyACM0
 Interface: tap0
 Address Prefix: 2001:db8::\64
 Routing on tap0 of multicast packet with destination ff03::158
```
It is possible to configure the network with different parameters by invoking directly the initialization script instead of executing the `make term` command:
```
 $ make host-tools
 $ sudo ./start_network_mcast.sh <serial-port> <tap-device> <IPv6-prefix> <IPv6-mcast>
```
If you boot the network with different parameters, you have to change also the routing strategy inside the BR.

##<a name="check_server"></a>5.2) Check the Server reachability
