This tutorial shows how to deploy and test the IoTivity protocol for AGAIL. Everything is tested using a Raspberry PI 3 with Docker.

# Index
 * [Scenario](#scenario)
 * [Step 1) Prepare the RaspberryPi](#prep_rpi)
  * [1.1) Install Raspian](#install_raspian)
  * [1.2) First Boot](#first_boot)
  * [1.3) Setup an Internet Connection](#internet_connection)
  * [1.4) Updates](#updates)
 * [Step 2) Docker Setup](#docker_setup)
 * [Step 3) DBus Setup](#dbus_setup)
 * [Step 4) Deploy a DBus Launcher container](#deploy_dbus_cont)
 * [Step 5) Prepare the AGAIL-IoTivity container](#deploy_iotivity_container)
  * [5.1) Download the AGAIL-IoTivity code](#download_agail_iotivity)
  * [5.2) Build container](#build_container)
 * [Step 6) Prepare RIOT nodes](#prep_riot_nodes)
  * [6.1) Download RIOT code](#download_riot)
  * [6.2) Node detection](#node_det)
  * [6.3) Deploy the Server](#deploy_server)
  * [6.4) Deploy the Border Router](#deploy_br)
 * [Step 7) Run Scenario](#scenario_run)
  * [7.1) Boot the container](#boot_container)
  * [7.2) Start the Protocol](#start_protocol)
  * [7.3) Start the Border Router](#start_br)
  * [7.4) Get the Server address](#get_server)
  * [7.5) Setup a Signal Receiver](#signal_recv)
  * [7.6) Test protocol](#run_test)

# <a name="scenario"></a>Scenario
The scenario we are considering is the following:
![Scenario](https://cloud.githubusercontent.com/assets/20279163/22554083/36339b38-e95f-11e6-89fe-23a8a5a2aa35.png)

The AGAIL-IoTivity protocol is running on a RaspberryPi3 (RPi) inside a Docker container. It is equipped with Raspian (Version: September 2016) and IoTivity (Version: 1.2.0) compiled for ARM architecture. The protocol wants to interact with IoTivity servers that are running on RIOT-based nodes (they are SAMR21-XPRO boards) when it receives invokations from DBus. RIOT-based nodes implement the IoTivity-Constrained library, a lightweight implementation of the OCF specifications.

In order to deploy an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of it that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).

# <a name="prep_rpi"></a>Step 1) Prepare the RaspberryPi
Now, we download, install and configure the operating system for the Raspberry Pi. If you have already downloaded and configured your RPi, you can skip this part and go to the [Docker Setup](#docker_setup) step.

## <a name="install_raspian"></a>1.1) Install Raspian
First of all, we have to install Raspian on a Raspberry Pi. You can find SD images and tools on the [official wiki here](https://www.raspberrypi.org/documentation/installation/installing-images/).

## <a name="first_boot"></a>1.2) First boot
Remove the SD from your computer and insert it in the RPi. Connect the power adapter, a keyboard and the HDMI cable to the board. After some seconds, the desktop will be ready. 

For this tutorial, we assume we are using the board connected to a monitor. Everything can also be done through SSH connections.


## <a name="internet_connection"></a>1.3) Setup an Internet Connection
If you have a Wi-Fi enabled RPi, you can connect it to a Wi-Fi network. You can find [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) an exhaustive tutorial for the  board configuration. Otherwise, you can connect it to an Ethernet cable.

## <a name="updates"></a>1.4) Updates
Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ sudo apt-get update && sudo apt-get dist-upgrade
```
and accept any request. Now, you are ready to go to the next step.

# <a name="docker_setup"></a>Step 2) Docker Setup
This step installs Docker on a Raspberry PI 3 from [Hypriot](http://blog.hypriot.com/post/your-number-one-source-for-docker-on-arm/):
```
curl -s https://packagecloud.io/install/repositories/Hypriot/Schatzkiste/script.deb.sh | sudo bash
sudo apt-get install -y docker-hypriot docker-compose
sudo usermod -a -G docker pi
# you can make the group change effective without logout/login (http://superuser.com/questions/272061/reload-a-linux-users-group-assignments-without-logging-out)
sudo su - $USER
```

# <a name="dbus_setup"></a>Step 3) DBus Setup
With this step we install DBus and some libraries. 
```
 $ sudo apt-get update
 $ sudo apt-get install -y dbus libdbus-glib-1-dev python-dbus
```

# <a name="deploy_dbus_cont"></a>Step 4) Deploy a DBus Launcher container
With this step we deploy a Docker Container that runs a DBus daemon for AGAIL. Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ docker pull agileiot/agile-dbus-armv7l
 $ docker run -v ~/.agile_bus:/usr/src/app/.agile_bus agileiot/agile-dbus-armv7l
```
After the bootstrap phase, the daemon is running and the bus is ready. This terminal window must stay open.

# <a name="deploy_iotivity_container"></a>Step 5) Prepare the AGAIL-IoTivity container
This step setups the Docker container for IoTivity. It takes a long time to be done due to the IoTivity compilation.
## <a name="download_agail_iotivity"></a>5.1) Download the AGAIL-IoTivity code
Open a terminal window and type
```
 $ git clone https://github.com/Agile-IoT/agile-iotivity
 $ cd agile-iotivity
```
## <a name="build_container"></a>5.2) Build container
This step requires a long time (3-4 hours on a RPi3). In a terminal type:
```
 $ docker build .
```
During the cooking of the container the terminal prints all the command outputs. Once it is completed, the terminal returns a string similar to
```
Successfully built 86bac2dbb7b0
```
The hex string (86bac2dbb7b0) is the IMAGEID of our container. We will refer to our container with IMAGEID.

# <a name="prep_riot_nodes"></a>Step 6) Prepare RIOT nodes
During this step, we will flash the IoTivity server and the Border Router  code on nodes.

## <a name="download_riot"></a>6.1) Download the RIOT code
Open a terminal window and type
```
 $ git clone https://github.com/RIOT-OS/RIOT
 $ cd RIOT
 $ git checkout 2016.10
```
The RIOT Release 2016.10 is compatible with the IoTivity pkg. Now, copy the `RIOT/pkg/iotivity` and the `RIOT/examples/iotivity_examples` folders from the `agile-iotivity` clone-directory into the `RIOT` clone-directory (under the `pkg` and `examples` folders, respectively).

Examples are now available.

## <a name="nodes_det"></a>6.2) Nodes detection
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

## <a name="deploy_server"></a>6.3) Deploy the Server
We are in `/examples/iotivity_examples/server/`. Now, we compile compile and flash the server on the node, so type
```
 $ make all BOARD=samr21-xpro
 $ make flash BOARD=samr21-xpro SERIAL=server_node_serial
```
After this step the server is deployed on the node. Finally, we open the node shell in order to see the terminal output by typing
```
 $ make term BOARD=samr21-xpro SERIAL=server_node_serial
```
The server output should be like
```
2016-11-25 12:52:33,599 - INFO # Connect to serial port /dev/ttyACM1
Welcome to pyterm!
Type '/exit' to exit.
2016-11-25 12:52:38,747 - INFO # main(): This is RIOT! (Version: 2016.07-devel-1173-g3e410-mattia-Latitude-E6410-pkg/iotivity)
2016-11-25 12:52:48,783 - INFO # server_oic: Waiting for address autoconfiguration...ipadapter: waiting for server requests...
2016-11-25 12:52:48,787 - INFO # ipadapter: waiting for multicast requests...
2016-11-25 12:52:48,789 - INFO # server_oic: LED0 is OFF
2016-11-25 12:52:48,792 - INFO # oc_main: Stack successfully initialized
2016-11-25 12:52:48,796 - INFO # server_oic: Configured network interfaces:
2016-11-25 12:52:48,802 - INFO # Iface  6   HWaddr: 44:8a  Channel: 26  Page: 0  NID: 0x23
2016-11-25 12:52:48,806 - INFO #            Long HWaddr: 5a:59:1c:2a:64:c7:c4:8a 
2016-11-25 12:52:48,813 - INFO #            TX-Power: 0dBm  State: IDLE  max. Retrans.: 3  CSMA Retries: 4 
2016-11-25 12:52:48,820 - INFO #            ACK_REQ  CSMA  MTU:1280  HL:64  6LO  RTR  IPHC  
2016-11-25 12:52:48,822 - INFO #            Source address length: 8
2016-11-25 12:52:48,824 - INFO #            Link type: wireless
2016-11-25 12:52:48,828 - INFO #            inet6 addr: ff02::1/128  scope: local [multicast]
2016-11-25 12:52:48,834 - INFO #            inet6 addr: fe80::5859:1c2a:64c7:c48a/64  scope: local
2016-11-25 12:52:48,840 - INFO #            inet6 addr: ff02::1:ffc7:c48a/128  scope: local [multicast]
2016-11-25 12:52:48,846 - INFO #            inet6 addr: ff02::1a/128  scope: local [multicast]
2016-11-25 12:52:48,863 - INFO #            inet6 addr: ff03::158/128  scope: global [multicast]
2016-11-25 12:52:48,869 - INFO #            inet6 addr: 2001:db8::5859:1c2a:64c7:c48a/64  scope: global
2016-11-25 12:52:48,875 - INFO #            inet6 addr: ff02::2/128  scope: local [multicast]
2016-11-25 12:52:48,876 - INFO #            
```

## <a name="deploy_br"></a>6.4) Deploy the Border Router
Now, we flash the Border Router code on a node. Move to `/example/iotivity_examples/br_fw` and type
```
 $ make all BOARD=samr21-xpro
 $ make flash BOARD=samr21-xpro SERIAL=br_node_serial
```
When the flashing finishes, the BR is ready. You can go to the next step.

# <a name="scenario_run"></a>Step 7) Run Scenario
Our scenario is ready to be used. We will assume the serial port of the BR is `/dev/ttyACM0`

## <a name="boot_container"></a>7.1) Boot the container
Open a new terminal window by pressing **CTRL+ALT+T** and type
```
 $ docker run -it --privileged -v /lib/modules:/lib/modules \
    -v ~/.agile_bus:/usr/src/app/.agile_bus \
    -e DBUS_SESSION_BUS_ADDRESS=unix:path=/usr/src/app/.agile_bus/agile_bus_socket \
    --device=/dev/ttyACM0 --entrypoint=/bin/bash IMAGEID
```
This command starts the container in privileged mode and it maps the DBus socket, the serial device (BR) from the host to the container. The terminal will look like
```
root@9e10a393b22e:/usr/src/app# 
```
## <a name="start_protocol"></a>7.2) Start the Protocol
In the container terminal type
```
 D# /usr/src/app/agile-iotivity/scripts/start.sh &
```
and the terminal output will be like
```
>> DBUS_SESSION_BUS_ADDRESS available, reusing current instance
Send kill signal to iot.agail.protocol.iotivity
make: Entering directory '/usr/src/app/agile-iotivity/iot.agail.protocol.iotivity'
rm -f bin/agail_iotivity
g++ -o bin/agail_iotivity src/IoTivityDevice.o src/Resource.o src/IoTivityProtocol.o src/common/Logger.o src/common/DelayedCallback.o src/common/PeriodicCallback.o src/common/utility.o src/agail/DBusUtility.o src/agail/Protocol.o src/agail/DeviceOverview.o src/agail/RecordObject.o src/agail/constants.o src/agail/PayloadObject.o -Wl,-rpath=/usr/local/lib -loc -loc_logger -loctbstack -lpthread -ldbus-1 -lglib-2.0 -lgio-2.0 -lgobject-2.0
exit
make: Leaving directory '/usr/src/app/agile-iotivity/iot.agail.protocol.iotivity'
Launching... AGAIL IoTivity protocol
I - IoTivityProtocol : Protocol starting...
D - IoTivityProtocol : Initializing DBus
D - IoTivityProtocol : Initializing IoTivity
D - IoTivityProtocol : Platform configured
V - IoTivityProtocol : Multicast Destination address is: ff03::158
I - IoTivityProtocol : IoTivity initialized!
I - IoTivityProtocol : Press CTRL+C to exit...
D - IoTivityProtocol : Bus Acquired!
D - IoTivityProtocol : Name iot.agail.protocol.iotivity acquired!
I - IoTivityProtocol : DBus initialized!
```
### Protocol logs colors
Verbosity of logs is encoded with colors. The legend is the following

![Legend](https://cloud.githubusercontent.com/assets/20279163/22588750/76ae85e4-ea07-11e6-9017-00a38e1c9320.png)

## <a name="start_br"></a>7.3) Start the Border Router
Firstly, we have to clone the RIOT code. Type
```
 D# git clone https://github.com/RIOT-OS/RIOT
 D# cd RIOT
 D# git checkout 364874f7e1659f23400d1f9414f3f6692aa55c1f
```
The startup script requires a small fix, so move to `examples/iotivity_examples/br_fw` and edit (i.e. with nano) the `start_network_mcast.sh` file by changing the first line in `create_tap()` from
```
ip tuntap add ${TAP} mode tap user ${USER} 
```
to
```
ip tuntap add ${TAP} mode tap
```
Now, reset all nodes and type in the terminal
```
 D# make host-tools
 D#./start_network_mcast.sh /dev/ttyACM0 tap0 2001:db8::/64 ff03::158
```
The output will look like 
```
net.ipv6.conf.tap0.forwarding = 1
net.ipv6.conf.tap0.accept_ra = 0
----> ethos: sending hello.
----> ethos: activating serial pass through.
----> ethos: hello reply received
uhcp_client(): timeout waiting for reply
uhcp_client(): sending REQ...
```
We have to complete the routing strategy by typing in the border router shell
```
 > ifconfig 7 add 2001:db8::2
 > fibroute add :: via 2001:db8::1 dev 7
```
Now, the network is ready and configured as follow:
 - Serial Port: /dev/ttyACM0
 - Interface: tap0
 - Address Prefix: 2001:db8::\64
 - Routing on tap0 of multicast packet with destination ff03::158

## <a name="get_server"></a>7.4) Get the Server address
If you have followed this tutorial step by step, the server should be ready. In the router shell type
```
 > routers
```
it will prompt something like
```
if  Router                          state      type
---------------------------------------------------
 6  2001:db8::5859:1c2a:64c7:c48a   REACHABLE   REG
```
The IPv6 address should be the server address.

## <a name="signal_recv"></a>7.5) Setup a Signal Receiver
Signals are one of the most used feature of DBus. It allows to fire events and send payloads. We can receive signals by hearing on the DBus socket. Open a terminal window and type
```
 $ sudo su
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket dbus-monitor "type='signal',sender='iot.agail.protocol.iotivity',interface='iot.agail.Protocol',path='/iot/agail/protocol/iotivity'"
``` 

## <a name="run_test"></a>7.6) Test protocol
Open a new terminal window and type
```
 $ sudo su
 # cd agile-iotivity/protocol_test_scripts/
```
At this point we can run test to our protocol. We should have 4 terminal windows: the running docker container for IoTivity protocol, the running docker container for DBus daemon, the signals receiver and test window.
In the test window we can run our python scripts by typing
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python <script name>.py <args>
```
### Start Discovery
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python startdiscovery.py 5
```

Response on Test Window:
```
PARAM: 

5

RET: 

None
```

Response on Protocol-BR window:
```
V - IoTivityProtocol : StartDiscovery invoked!
V - IoTivityProtocol : Performing discovery...
D - IoTivityProtocol : Duration: 5 seconds
V - IoTivityProtocol : Resource Discovered
I - IoTivityProtocol : New device discovered! ID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : NewDeviceFound signal emitted!
V - IoTivityProtocol : New resource discovered coap://[2001:db8::5859:1c2a:64c7:c48a]:56789/oic/p
V - IoTivityProtocol : Resource Discovered
V - IoTivityProtocol : Device with ID coap://[2001:db8::5859:1c2a:64c7:c48a]:56789 is already known
V - IoTivityProtocol : New resource discovered coap://[2001:db8::5859:1c2a:64c7:c48a]:56789/oic/d
V - IoTivityProtocol : Resource Discovered
V - IoTivityProtocol : Device with ID coap://[2001:db8::5859:1c2a:64c7:c48a]:56789 is already known
V - IoTivityProtocol : New resource discovered coap://[2001:db8::5859:1c2a:64c7:c48a]:56789/light/1
...
```

Response on Signals Window:
```
signal sender=org.freedesktop.DBus -> dest=:1.42 serial=2 path=/org/freedesktop/DBus; interface=org.freedesktop.DBus; member=NameAcquired
   string ":1.42"
signal sender=:1.49 -> dest=(null destination) serial=5 path=/iot/agail/protocol/iotivity; interface=iot.agail.Protocol; member=FoundNewDeviceSignal
   string "IoTivity Node"
   string "IoTivity"
   string "coap://[2001:db8::5859:1c2a:64c7:c48a]:56789"
   string "AVAILABLE"
   double 1.48612e+09
```

### Stop Discovery
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python stopdiscovery.py
```

Response on test window:
```
PARAM: 

None

RET: 

None
```

Response on Protocol-BR window:
```
V - IoTivityProtocol : StopDiscovery invoked
D - IoTivityProtocol : DiscoveryPeriodicCallback removed
```

### Read
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python read.py coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
```
Response on test window:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)

RET: 

dbus.Struct((dbus.String(u'coap://[2001:db8::5859:1c2a:64c7:c48a]:56789'), dbus.Array([dbus.Struct((dbus.String(u'URI'), dbus.String(u'/light/1', variant_level=1)), signature=None)], signature=dbus.Signature('(sv)')), dbus.String(u'{"state": false}', variant_level=1), dbus.Double(1486115784.0)), signature=None)
```
Response on Protocol-BR window:
```
V - IoTivityProtocol : Read invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
D - IoTivityProtocol : onReadMutex LOCKED
D - IoTivityProtocol : Resource found in cache
V - IoTivityProtocol : onReadCallback invoked
V - IoTivityProtocol : Read Payload: {"state": false}
D - IoTivityProtocol : onReadMutex UNLOCKED
```
Response on test window on request timeout:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)

RET: 

dbus.Struct((dbus.String(u'coap://[2001:db8::5859:1c2a:64c7:c48a]:56789'), dbus.Array([dbus.Struct((dbus.String(u'URI'), dbus.String(u'/light/1', variant_level=1)), signature=None)], signature=dbus.Signature('(sv)')), dbus.String(u'timeout', variant_level=1), dbus.Double(1486117652.0)), signature=None)
```
Response on Protocol-BR window on request timeout:
```
V - IoTivityProtocol : Read invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
D - IoTivityProtocol : onReadMutex LOCKED
D - IoTivityProtocol : Resource found in cache
W - IoTivityProtocol : Read Timeout
W - IoTivityProtocol : deviceId: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
W - IoTivityProtocol : URI: /light/1
D - IoTivityProtocol : onReadMutex UNLOCKED
```

### Write
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python write.py coap://[2001:db8::5859:1c2a:64c7:c48a]:56789 <true/false>
```

Response on test window:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)
{"state":true}

RET: 

None
```
Response on Protocol-BR window:
```
V - IoTivityProtocol : Write invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
V - IoTivityProtocol : Payload: {"state":true}
D - IoTivityProtocol : Resource found in cache
D - IoTivityProtocol : (Boolean) state: true
D - IoTivityProtocol : onWriteMutex LOCKED
V - IoTivityProtocol : onWriteCallback invoked
V - IoTivityProtocol : Write successful
D - IoTivityProtocol : onWriteMutex UNLOCKED
```
Response on test window on request timeout:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)
{"state":false}

RET: 

None
```
Response on Protocol-BR window on request timeout:
```
V - IoTivityProtocol : Write invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
V - IoTivityProtocol : Payload: {"state":false}
D - IoTivityProtocol : Resource found in cache
D - IoTivityProtocol : (Boolean) state: false
D - IoTivityProtocol : onWriteMutex LOCKED
W - IoTivityProtocol : Write Timeout
W - IoTivityProtocol : deviceId: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
W - IoTivityProtocol : URI: /light/1
W - IoTivityProtocol : Payload: {"state":false}
```

### Subscribe
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python subscribe.py coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
```

Response on test window:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)

RET: 

None
```
Response on Protocol-BR window:
```
V - IoTivityProtocol : Subscribe invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
D - IoTivityProtocol : onSubscribeMutex LOCKED
D - IoTivityProtocol : Resource found in cache
D - IoTivityProtocol : onSubscribeMutex UNLOCKED
V - IoTivityProtocol : onObserveCallback invoked
D - IoTivityProtocol : onNotificationMutex LOCKED
V - IoTivityProtocol : deviceId: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
V - IoTivityProtocol : URI: /light/1
V - IoTivityProtocol : SequenceNumber: 0
V - IoTivityProtocol : Payload: {"state": true}
D - IoTivityProtocol : NewRecordSignal emitted
D - IoTivityProtocol : onNotificationMutex UNLOCKED
```
Response on signals window:
```
signal sender=:1.49 -> dest=(null destination) serial=18 path=/iot/agail/protocol/iotivity; interface=iot.agail.Protocol; member=NotificationSignal
   struct {
      string "coap://[2001:db8::5859:1c2a:64c7:c48a]:56789"
      array [
         struct {
            string "URI"
            variant                string "/light/1"
         }
      ]
      variant          string "{"state": true}"
      double 1.48612e+09
   }
```
When we receive a notification the terminal window is similar to the above prompt.

### Unsubscribe
Command:
```
 # DBUS_SESSION_BUS_ADDRESS=unix:path=/home/pi/.agile_bus/agile_bus_socket python unsubscribe.py coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
```

Response on test window:
```
PARAM: 

dbus.Array([dbus.Struct(('URI', '/light/1'), signature=dbus.Signature('(sv)'))], signature=dbus.Signature('a(sv)'), variant_level=1)

RET: 

None
```
Response on Protocol-BR window:
```
V - IoTivityProtocol : Unsubscribe invoked
V - IoTivityProtocol : DeviceID: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
D - IoTivityProtocol : Key URI is present
V - IoTivityProtocol : URI: /light/1
D - IoTivityProtocol : onUnsubscribeMutex LOCKED
D - IoTivityProtocol : Resource found in cache
D - IoTivityProtocol : onUnsubscribeMutex UNLOCKED
V - IoTivityProtocol : onObserveCallback invoked
D - IoTivityProtocol : onNotificationMutex LOCKED
V - IoTivityProtocol : deviceId: coap://[2001:db8::5859:1c2a:64c7:c48a]:56789
V - IoTivityProtocol : URI: /light/1
V - IoTivityProtocol : SequenceNumber: 16777216
V - IoTivityProtocol : Payload: {"state": true}
D - IoTivityProtocol : NewRecordSignal emitted
D - IoTivityProtocol : onNotificationMutex UNLOCKED
```
Response on signals window:
```
signal sender=:1.49 -> dest=(null destination) serial=21 path=/iot/agail/protocol/iotivity; interface=iot.agail.Protocol; member=NotificationSignal
   struct {
      string "coap://[2001:db8::5859:1c2a:64c7:c48a]:56789"
      array [
         struct {
            string "URI"
            variant                string "/light/1"
         }
      ]
      variant          string "{"state": true}"
      double 1.48612e+09
   }
```