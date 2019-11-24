# Introduction
MQTT Bridge is a broker between Smartthings and MQTT Broker.

<add image to show flow - simplify existing diagram to show 4 parts item, mqttbroker, ST mqtt bridge, ST hub>

This is an upate from the smartthings-mqtt-broker orginally developed by St. John Johnson. (https://github.com/stjohnjohnson/smartthings-mqtt-bridge). I have borrowed with abandon from his work, both in compiling this readme; and the server/client codeset, so a big thank you to him.

The primary motivation was having a pure MQTT solution for Tasmota devices in Smartthings. Unfortunately, the old solution was more targeted towards HASS-IO integration. Most of the architecture and basic concepts remain the same but significant refactoring and changes have been made.

# Architechture

comment: This drawing is now wrong, so needs changing.
![](https://camo.githubusercontent.com/95fb86cb124af6930aba44d8619be99539fe468e/68747470733a2f2f7777772e77656273657175656e63656469616772616d732e636f6d2f6367692d62696e2f63647261773f6c7a3d64476c306247556755323168636e525561476c755a334d675043302d49453152564651674367707759584a3061574e706347467564434261563246325a53424d6157646f64416f4b4141634754573930615739754945526c6447566a644739794c54355456434249645749364142454952585a6c626e51674b466f74563246325a536b4b41426747414345465456465556454a796157526e5a534242634841364945526c646d6c6a5a534244614746755a3255414d416848636d3976646e6b414d775541496734414d7841414f4159364945316c63334e684144594b536c4e50546741754541426a4269302d4148594c5532567941446b4741484156556b565456436b4b414230534144304749454a796232746c6367434261516b3949485279645755674b453152564651704367417942514163427742644667434353675567505341696232346941433449414667554149466146674342466873416757415741494a6e4577434345534d41676d6f4941494e5742565231636d344167544148543234416778634e41494e584251434547777341675659495432344167336f4a26733d64656661756c74)

any device (doesnt have to be Zwave) that speaks MQTT, can communicate between the ST Hub via the MQTT broker with the appropriate device handler.
Tasmota devices and ESP devices are the easiest to communicate with, but that does not exclude any other device.

