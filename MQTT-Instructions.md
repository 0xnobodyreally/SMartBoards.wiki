SMartBoards can be controlled via MQTT and it's fully compatible with smart home automation services like [Home Assistant](https://www.home-assistant.io/), [OpenHAB](https://www.openhab.org/) and similar.

From the `settings` page of your SMartBoard, fill in the information about your MQTT server.

![MQTT Settings](http://www.marcolino.net/files/smartboards/screenshots/mqtt_settings.png)

Once you're done click on the `Save MQTT` button to save your settings to the EEPROM.

At this point you can enable the `MQTT service`, the board will restart and connect to your MQTT server. If you had already enabled the `MQTT service` beforehand you can wait about 60 seconds for the board to try connecting automatically or restart the board manually to connect to your MQTT server at startup.

![Services](http://www.marcolino.net/files/smartboards/screenshots/services_mqtt_on.png)

You can verify that the board is connected to MQTT by listening to the `MqttLog` topic using a MQTT client (like [MQTT.fx](https://mqttfx.jensd.de/) or another from [this list](https://www.hivemq.com/blog/seven-best-mqtt-client-tools/)), the board will publish a message like `SMartBoard connected to MQTT` (where _SMartBoard_ is the name of your board). When MQTT is connected it will also show `Connected` in the Services section (as shown in the screenshot above).

To control the board you will send your command (payload) to the `Command topic`. Once the board received this command it will send reply to the `State topic`, confirming its current state.


### MQTT Topics and Payloads for SMartBoards:
* Topics and Payloads for WS8211/WS8212 LED Strips 
* Topics and Payloads for Relays
* Topics and Payloads for RGB LEDs and RGB Strips

