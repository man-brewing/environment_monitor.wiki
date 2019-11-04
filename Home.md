# Overview
The beerroom environmental monitor was created to record temperature and humidity data in our fermentation room. During the winter of 2018 the room's temperature dropped dramatically and caused two batches of beer to crash during primary fermentation and resulted in the team having to dump ten gallons of wort.

# Design
The main board is an Arduino Leonardo with an Ethernet breakout board stacked on top of it. Environment data is measured by an Adafruit Sensirion SHT31-D temperature and humidity sensor. A 5mm fan is mounted to the side to minimize the effect of the waste heat the PCBs produce inside the project box. Both the fan and sensor are connected through the standard I/O pins on the Arduino via a small breadboard. Panel mount ports for the Ethernet and micro-USB power are included to make installation easy. A PIR (motion) sensor is embedded on the front panel of the project box and is used to control a relayed power strip for automated lighting.

# Images

![Overview Image](https://i.imgur.com/Cfu38rX.jpg)

![Detail Image](https://i.imgur.com/u2raeXi.jpg)