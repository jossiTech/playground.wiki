# Introduction

(BILD mit Gehäuse offen und Gehäuse geschlossen)

I have built a TTN-Node bringing 4x 1-Wire-Channels to screw-terminals. I personally connect 4x 18B20 Temperature-sensors to visualize the diffrent temperatures of my heating system, i messure the inlet temperature, the return temperature, the temperatur oft the hot water tank and the outside temperature.

There is also a connector to plug in a cheap DHT11-Sensor, so you can measure the humidity (and temperature of course) near to the enclosure.

I don´t want this on a breadboard so i have designed a little PCB that fits in a suitable enclosure. You can find an use the EAGLE-Files here (LINK). 

The Node consist of a Arduino Pro Micro (3.3V) and a RFM95W Radio to communicate with „The Things Network.“ The RFM95W-Radio-Model use 3.3 Volt, so when using the 3.3 Volt Version of the Arduino Pro Micro no level shifting is necessary.
 
 You can find the EAGLE-Files with the PCB design here (LINK). You find the fitting enclosure by searching for "strabubox MUGE45"
I have ordered a few PCBs from eurocircuits.com (LINK) and a few sets of componentes of my favorite distributer in China. If you´re interested in the PCB or the PCB with the components and the enclosure you can find it here (LINK) at Tindie.

Here (LINK) you can find the sketch that work fine for the board, feel free to use and modify it for your needs.

I descirbed HERE a straightforward way to visualize the 4 Temperatures on Cayenne: LINK


## Required-hardware

a)	Build on a Breadboard
-	Breadboard
-	Arduino Pro Micro 3.3V (Link Quelle)
-	RFM95W 
-	…


b)	Build with PCB
-	Arduino Pro Micro 3.3V (Link Quelle)
-	RFM95W  
-	Antenna with SMA-Connector
-	enclusre strabubox MUGE54
-	…



You can find the PCB only or the PCB with the components and the enclosure also on tindie…(LINK)


# Build it

If you use a breadboard make the following connections:

RFM95W	Arduino Pro Micro 3.3V
DIO0	D2
DIO1	D6
DEO2	D7
NSS	D10
SCK	SCK (ISCP) 15
MOSI	MOSI (ISCP) 16
MISO	MISO (ISCP) 14

Bild von RFM95W und ARduino 

If you connect the components in this way the LMIC-Part in the Arduino-Sketch should be like this :

EINFÜGEN aus ONENOTE

<Bild von Breadboard>


If you use the PCB then simple solder the components on the right position oft he board. The positions are labeled, it is not difficult.

<BILD von bestücktem PCB>

Please note: You will find an area on the board with is labeld as optional. This can be used to connect a Relais with a transistor as a driver. If you use this, the Relais is triggered with the Port A1 of the Arduino.


# Connect the Sensors

On a 1-Wire Bus you can basically connect serveral 1-Wire-Devices. On the PCB 4 connectors are available for connect 4 1-Wire-Busses. Because of the identification of the diffrent sensors it might be a good idea to connect only one Device to each bus, in most cases the possibility to connct 4 devices is enough.

18B20-Temperature-Devices are available with 1-3 meters of connection cable. Typically they have 3 wires: VCC, GND and DATA. On the PCB the connectors have labels, so it is easy to connect.

Breadboard:
If you connect the wires direct to a breadboard, connect the DATA-PINS to A3, A4, A7 and A8. The provided sketch expect the sensors on this pins. Please spend the used DATA-Pins a 4.7k Resistor to VCC. (see Shematic LINK)


# Configure TTN
DEVEUI…
Cayenne LPP Format und Integration
OTAA


Transfer the Arduino Sketch

Here you can find a working Arduino Sketch (LINK). You should verify that you have install the nessesary libraries in your Arduino IDE Environment:
-	Aufzählen….

Please replace the DEVEUI, …. with your specific values. You find them on the Settings-Page for the Device in the TTN-Console.

The USB-Typ-B Connector on the PCB-Board only supplies the cuircuit with power. So for uploading the sketch please disconnect the Typ-B-Connector and only connect your PC to the Micro-USB-Connector on the Arduino Pro Micro.


# Visualize in cayenne

Of course you need a account in cayenne.mydevices.com. For visualize you only need the DEVEUI of the Device. 
Steps for register:
Klick ….
….
…
<Bilder>

Then be patient. If the first Data drops in, the fields get visible and the values refresh.


Ausblick: NodeRed, Influx, Grafana

Another very nice alternative is to use NodeRed, InfluxDB and Grafana to visualize your Data. Here is a screenshoot of Grafana.

This Link shows an example of a Grafana Dahboard monitoring 4 diffrent Temperature Values an a humidity value.

I have install Node Red, InfluxDB and Grafana in Docker Containers. 
Please give me a hint, if you´re interest in a Lab Story how to configure this….





