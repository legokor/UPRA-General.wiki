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

##### _In normal conditions the connections are already set up, only Step 4. and Step 5. should be applied_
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

---
## Simulation in LabView environment
LabView environment provides a simulation solution where continuous GPS signal of one geo-coordinate. Latitude, longitude and altitude can be set for this point. This is ideal to test GPS modules on different altitudes, and validate their flight capability.
### Open the simulation environment with the _GPS_SIM_ desktop shortcut
__The simulation environment works only with LabView 2014! Please check on startup if the proper LabView version is launched!__<br>
After startup, the GPS Simulation VI will appear:
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_controlpanel.jpg)<br>
Before the simulation starts the proper configuration shall be set
### Setup USRP Configurations
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_USRP_configjpg.png)<br>
Set the following parameters:
* __carrier frequency__ : 1,57542G
* __IQ rate (S/s)__ : 2M
* __Gain__ : 6,00
* __Freq Offset, Hz__ : 4,00E+6

##### _In normal conditions only the __Gain__ property would need to be configured_

### Setup GPS parameters
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_GPS_configjpg.png)<br>
Set the following parameters:
* __Max Relative Power Level (dB)__ : 30

##### _In normal conditions the default parameters of the other settings works for us_

### Set up the geo-coordinates
Use LLA coordinate format (dd°mm'ss'' dir)!

![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_latitude.jpg)
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_longitude.jpg)
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_altitude.jpg)

### Start the simulation
After everything is set up run the VI by clicking on the _RUN_ button of the toolbar:<br>
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_vi_toolbar.jpg)<br>
If no error occoures the signal queue will start to fill up. Check it on the _Simulation Control_ panel:<br>
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_simulation_control01.jpg)<br>
Wait until the __Queue__ is full then click on the __Play__ button of the _Simulation Control_ panel.<br>
The __Number of Bits Created__ progress bar will indicate the simulation status:<br>
![](https://github.com/legokor/UPRA-doksik/blob/master/Wiki_Pictures/GPS_simulator/labwiew_simulation_control02.jpg)<br>
<br><br>
To set new coordinates the simulation must be stopped, set the new coordinates and restarted.<br>
### Stop the simulation
The simulation will stop automatically after about 15 minutes or can be manually terminated by the __Stop__ button of the _Simulation Control_ panel.



