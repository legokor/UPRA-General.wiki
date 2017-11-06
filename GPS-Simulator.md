# USRP Based GPS Simulator
`todo: ide egy leírást az eszközről`
## Preparation for Startup
Before Startup Antenna, Clock Reference, Communication Port and Power Supply shall be connected to the USRP.
#### USRP Front panel and connectors
![USRP Front panel](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/USRP_front.jpg)<br>
#### Clock Reference (REF CLK)
![REF CLK](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/ref_clk.jpg)<br>
#### STEPS:
1. Connect the Antenna (_GPS Antenna_ pigtail) to _RX1 | TX1_ SMA connector
1. Connect Clock Reference (_REF CLK Output_ pigtail) to _REF IN_ SMA connector
1. Connect ethernet cable to _Gb ETHERNET_ RJ45 connector
1. Connect REF CLK power supply (_REF CLK 12V_ adaptor) to _12V_ DC Jack on REF CLK 
1. Connect USRP power supply (_USRP 6V_ adaptor) to _POWER_ on USRP

---
---
## ALWAYS CHECK POLARITY OF THE POWER SUPPLY!!!!!!
* USRP has a wall adaptor provided by the manufacturer. This always has the proper polarity.
* REF CLK has an universal wall adaptor with changeable heads. Check the polarity before application:

![REF CLK power supply](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/clk_ref_supply_jack.jpg)
* The arrows on the jack-head and the adaptor cable must always match. The polarity of the REF CLK Supply is shown in the picture.
---
---
#### USRP GPS Simualtor is ready to use:
![Everything connected](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/GPS_sim_assembled.JPG)



