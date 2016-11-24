This tutorial shows how to deploy and test IoTivity among RaspberryPi and RIOT-based nodes.

#Scenario
The scenario we are considering is the following:

**TODO: add scenario image**

An IoTivity client is running on a RaspberryPi3 (RPi) equipped with Raspian (Version: September 2016) and it wants to interact with IoTivity servers that are running on RIOT-based nodes. 

In order to create an IEEE802.15.4 constrained network, a Border Router(BR) is necessary. It is able to forward unicast packets between the RPi and constrained nodes. Our scenario requires an enhanced version of the BR that forwards also multicast packets with destination IPv6 address ff03::158 and port 5683 (OCF multicast packets).

