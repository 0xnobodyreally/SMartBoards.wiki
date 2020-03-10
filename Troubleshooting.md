## Known errors:

* `Error 900`: If you see this error during the activation process make sure `SPIFFS (1M)` is enabled on your NodeMCU/ESP8266. [Click here for instructions](./Installation#how-to-enable-spiffs-from-the-arduino-ide)

## Unexpected behaviours:

* `Not connecting to MQTT`:
  * Make sure MQTT details are correct. Connecting to MQTT requires both username and password of the MQTT broker. Connecting without password is currently untested.
  * Check the `Timers` page and make sure that the timers are set correctly. A value of `zero` will disable the timer.

* `Random restarts`:
  * This could be caused by memory corruption. Try resetting your **SMartBoard** to defaults settings, this will reset your EEPROM and SPIFFS to the optimal state.
  * Although this might seem trivial, make sure your board is powered correctly and from a stable power supply.

## Still experiencing issues?
If you are still experiencing issues with **SMartBoards** please [log an issue on this page](../issues) and provide the following information to help identify and resolve your issue:

* Which version of **SMartBoards** are you using?
* Is your **SMartBoard** activated or running in trial mode?
* Can you replicate your issue at will?
  * `YES`. Explain the steps to replicate the issue.
  * `NO`. Try to explain the issue as best as you can and how often it occurs (to the best of your knowledge).
* Any other information that might be useful. More info is better than less info ;)

