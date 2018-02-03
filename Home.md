Welcome to the VibHub-ESP32 wiki!

Current user design specs:

### LEDS

|Color|Blinking|Meaning|
|---|---|---|
|Faint Blue| |Unit it boot loading|
|Blue|x|Unit is in portal mode, connect to it via wifi|
|Red| |No wifi connection, restart the unit or press the button|
|Yellow| |No connection to the VibHub server, make sure your configuration is correct|

### Button
|Action|Description|
|---|---|
|Held on boot|Resets to factory default|
|Held 5 sec while running|Enter config mode without resetting|
|Pressed in config mode|Exit config mode|