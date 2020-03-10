**SMartBoard** installation can be done in two ways:

   * [Using WebUpdaterMS and Arduino IDE](#option-1-using-webupdaterms-and-arduino-ide)
   * [Using Nodemcu-PyFlasher](#option-2-using-nodemcu-pyflasher)

> IMPORTANT: SPIFFS (1M) must be enabled to use **SMartboards**. This is usually done automatically during the installation of **SMartboards** but if you're having issues related to SPIFFs you will need to enable it manually. [Click here for instructions](#how-to-enable-spiffs-from-the-arduino-ide)

***

### Option #1: Using [WebUpdaterMS](https://github.com/jxa13/WebUpdaterMS) and Arduino IDE 
* Download [WebUpdaterMS](https://github.com/jxa13/WebUpdaterMS) from GitHub
  * Open the WebUpdaterMS.ino sketch in your Arduino IDE and update the SSID and Password to match the ones of your network.
  * Upload the sketch to your NodeMCU board.
  * Check the Serial Monitor (Baud 115200) to find the IP address assigned to your board
  * Open your Web Browser at the IP Address of your board, and follow the instructions
on screen to upload the provided firmware in .bin format
  * Wait for your board to update and restart and refresh the webpage, you should see
theWebApp of your new Led/Relay controller

***

### Option #2: Using [Nodemcu-PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher/releases)

* Download [Nodemcu-PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher/releases) for your Operating System
* Open Nodemcu-PyFlasher and set as following:
  * Serial Port: Select your board from the dropdown menu
  * NodeMCU Firmware: select the .bin firmware of your LED/Relay Controller
  * Baud Rate: 115200 (most compatible) or 460800 (faster)
  * Flash Mode: QUAD/IO (QIO) (usually best for NodeMCU)
  * Erase Flash: No. If any problem try selecting Yes
  * Click Flash NodeMCU and wait for the process to complete
  * Once complete, restart the Nodemcu to boot into the new firmware

![NodeMCU PyFlasher](http://www.marcolino.net/files/smartboards/screenshots/nodemcu_py-flasher.png)

***

### How to enable SPIFFS from the Arduino IDE

Using the Arduino IDE, in the `Tools` menu, select the desired SPIFFS size from the list. `1M SPIFFS` is the minimum required to use **SMartboards**.

![NodeMCU PyFlasher](http://www.marcolino.net/files/smartboards/screenshots/how_to_enable_spiffs.png)
