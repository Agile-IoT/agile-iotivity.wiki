This tutorial shows how to deploy and test the IoTivity protocol for AGAIL. Everything is tested using a Raspberry PI 3 with Docker.

#Index
 * [Scenario](#scenario)

#<a name="scenario"></a>Scenario
The scenario we are considering is the following:
![Scenario](https://cloud.githubusercontent.com/assets/20279163/22554083/36339b38-e95f-11e6-89fe-23a8a5a2aa35.png)

The AGAIL-IoTivity protocol is running on a RaspberryPi3 (RPi) inside a Docker container. It is equipped with Raspian (Version: September 2016) and IoTivity (Version: 1.2.0) compiled for ARM architecture. The protocol wants to interact with IoTivity servers that are running on RIOT-based nodes (they are SAMR21-XPRO boards) when it receives invokations from DBus. RIOT-based nodes implement the IoTivity-Constrained library, a lightweight implementation of the OCF specifications.

In order to deploy an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of it that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).