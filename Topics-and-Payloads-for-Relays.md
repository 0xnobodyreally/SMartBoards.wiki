### MQTT Log Topic:
This topic is only used for logging so it doesn't accept incoming messages.
* State topic: `MqttLog`

***

> * Replace `smartboard` with your device name. Check the `mqtt_advanced` webpage of your board to verify the MQTT topics in use.
> * The `Command` topic is where you will send your command to control the board
> * The `State` topic is where the board will reply to confirm its current state

***

### Power Topics for Relay 1:
* Command topic: `smartboard/relay1/power/set`
* State topic: `smartboard/relay1/power/state`

Accepted Payloads:
* `on`
* `off`
* `reboot`

> Send `reboot` to the command power topic of Relay 1 to restart the **SMartBoard** via MQTT

***

### Power Topics for Relay 2:
* Command topic: `smartboard/relay2/power/set`
* State topic: `smartboard/relay2/power/state`

Accepted Payloads:
* `on`
* `off`

***

### Power Topics for Relay 3:
* Command topic: `smartboard/relay3/power/set`
* State topic: `smartboard/relay3/power/state`

Accepted Payloads:
* `on`
* `off`

***

### Power Topics for Relay 4:
* Command topic: `smartboard/relay4/power/set`
* State topic: `smartboard/relay4/power/state`

Accepted Payloads:
* `on`
* `off`
