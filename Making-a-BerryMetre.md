Here is a quick one minute video-summary on how to make your own BerryMetre, just click on the picture to watch the youtube video: 

[![Making a BerryMetre](https://img.youtube.com/vi/dZz_GExXVw8/0.jpg)](https://www.youtube.com/watch?v=dZz_GExXVw8)

Components recommended for a BerryMetre:
* 1x Wemos D1 Mini
* 1x Arduino Pro Mini 5V
* 12x PN2222A transistors
* 12x 680 Ohm base resistors
* 12 Load resistors: 1 Ohm, 120 Ohm, 330 Ohm, 820 Ohm, 1 kOhm, 1.5 kOhm, 2.2 kOhm, 3 kOhm, 4.7 kOhm, 5 kOhm, 22 kOhm, 82 kOhm
* A power supply that can provide both 3.3V and 5V
* PCB(s) using the [BerryMetre design files](https://github.com/freitaglab/BerryMetre/tree/main/Design/ThroughHole)
* Female pin connectors and jumpers
* Male pin connectors for the Wemos and Pro Mini if you want to reuse the micro controllers

The Arduino Pro Mini needs to be flashed using an FTDI cable with the code [here](https://github.com/freitaglab/BerryMetre/tree/main/BerryMetreProMiniSerialMeasure) and the Wemos D1 mini with the code [here](https://github.com/freitaglab/BerryMetre/tree/main/BerryMetreWemosWiFiRelay).
 
