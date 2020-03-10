### Connecting your relay to the controller (supports up to 4 relays):
- Pin `D1` (`GPIO5`) of Controller to pin `IN1` of Relay
- Pin `D2` (`GPIO4`) of Controller to pin `IN2` of Relay
- Pin `D5` (`GPIO14`) of Controller to pin `IN3` of Relay
- Pin `D6` (`GPIO12`) of Controller to pin `IN4` of Relay
- `Vin` pin of Controller to `VCC` pin of Relay
- `GND` pin of Controller to `GND` pin of Relay
> you can also use an external power supply to power the relay

### Wiring example:

![Circuit for Relay](http://www.marcolino.net/files/smartboards/screenshots/smartboard_relay_circuit.png)