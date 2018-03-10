##  Broker

For test propouse we use [Mosquitto](http://www.mosquitto.org) or [HiveMQ](http://broker.mqtt-dashboard.com)

MQTT connection settings: `lib/Radio/brokerparam.h`

* Broker: test.mosquitto.org or broker.hivemq.com
* TCP Port: 1883

##  MQTT client

Library for esp8266: [https://github.com/knolleary/pubsubclient](https://github.com/knolleary/pubsubclient)

## Topics

* _/gamesp/_ : root topic
* _/gamesp/XXXX/_ : identification, _"XXXX"_ is different for each robots, the las bytes of mac address. 
* _/gamesp/XXXX/state_ (publish by robot): message 'ON count' the robot is online, 'connected' it's connected
* _/gamesp/XXXX/commands_ (subscribe by robot): string message with uppercase letters (for ex. "FFRFFLB"). The commands to execute the robot. This message is published by the online platform or mobile app.
* _/gamesp/XXXX/executing_ (publish by robot): message with the command that the robot is running

The format of the messages are JSON.

1. Mov: Command, see below

2. X: Coordenate X (integer) at the board

3. Y: Coordenate Y (integer) at the board

4. Compass: Cardinal point pointing the fornt of robot. Values N(orth), S(outh), E(ast), W(est).


### Commands

Letters upcase
* "F" : forward, go forward. Published message "F"
* "R" : right, turn right. Published message "R"
* "L" : left, turn left. Published message "L"
* "B" : back, go back. Published message "B"
* "S" : Sleep/Stop the robot. Published message "S"
