> This section apply only to **SMartBoards for WS821x LED Strip**

There are a few extra parameters that you can customise to get the most out of your WS8211/WS8212 LED Strip. You can change these from the `Settings` page of your **SMartBoard**.

1. Current Limit (in milliAmps):
    * Use this option to limit the maximum current (in mA) that your LED strip can draw. This is particularly useful to ensure a low power consumption of your strips, especially when powered from a battery. 
    * A value of `0` or over `3000mA` will disable the limit (`Unlimited`), which will allow the strip to use as much power as needed, up to `3000mA` (`3 Amp`).  
    * A value between `1mA` and  `30mA` will be rounded up to `30mA`, this is because with a lower current than `30mA` the LEDs in your strip might not light up correctly or display all colours.
    * Values between `30mA` and `3000mA` will be used to limit the power consumption of the LED strip.
    * By default the LED consumption is not limited and your strip will draw as much current as it needs (or that your power adaptor can supply), which will variate depending on the type of LED, number of LED in your strip and brightness.


2. Number of LEDs
    * Change this to match the number of LEDs in your strip. This can be a minimum of `1` until a maximum of `255`.
    * The default value is `8`. If you change this value, make sure to restart your **SMartBoard** in order to start using the new number of LEDs.

![LED Strip Settings](http://www.marcolino.net/files/smartboards/screenshots/led_strip_settings.png)