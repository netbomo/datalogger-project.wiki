# ROADMAP V1

Here are collected all needs before have a ready to deploy WINDLOGGER V1

### General
* move to V1 master branch


### Hardware
#### Shield Board
* Increase solder pad size
* Correct R19 pad glitch
* Rename shield V2.0.1 to digital beta V2
* Create the WINDLOGGER Shield V1 repository
* Add 2.5 V reference  on ADC5 pin in order to be able to auto calibrate the software powerSupply value
* Create fab files
* Create BOM file
* Create board symbole library
* Clean DJD


#### Digital Board
* Rename digital v1.1.1 to digital beta V1
* Create the WINDLOGGER Digital V1 repository
* Increase solder pad size
* Move power suply diode after P2 header (remove diode bridge)
* Remove Q2 crystal
* Electrical test for GPRS
* Electrical test for Wifi
* Create fab files
* Create BOM file
* Create board symbole library
* Clean DJD


### Firmware
#### Windlogger firmware
* Add SD card output possibility
* Add WIFI output possibility
* Add GPRS output possibility
* 2 output string style : csv and json -> gilou
* Clean code
* Add documentation


#### Test Firmware
* Blink led with external RTC each second
* Create inputs report
* Send report on uart
* Write report on SD card if connected
* Clean code
* Add documentation


### Software
* Clean my_windturbine emoncms plugin
* Input processing
* Add my_windturbine display

### Script
* Improve script to made it easier to use