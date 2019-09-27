## Software prerequisite
### Arduino :   
1. Install  [[the arduino software  | https://www.arduino.cc/en/Main/Software ]]    
2. Then go in Tools/board manager and add the _STM32 Cores by STMicroelectronics_  
3. Then chose your board options : 
 * Nucleo-64
 * Nucleo F303RE
 * CDC generic serial
 * STM32CubeProgrammer (SWD)
 * Enabled (generic serial)  
and let the others options as default

### st-flash
To flash the program you need a st-link  
1. install https://github.com/texane/stlink
2. For more convinience add the PATH environment to st-flash.bin  
  * `gedit ~/.bashrc`
  * add the line : `export PATH=$PATH:"path to your st-flash binarie"`
  * Save the `.bashrc` file. 
 
### SOEM
Linux and Windows compatible.  
Simple Open EtherCAT Master Library [[SOEM | https://github.com/OpenEtherCATsociety/SOEM]] gives examples to test your slaves ethercat.

### Twincat
Windows compatible only.  
[[Twincat | https://www.beckhoff.com/twincat/]] permits to manage masters end slaves devices. 

### ESI file generator

The easiest : [Easy Configurator](https://www.bausano.net/en/hardware/ethercat-e-arduino/easycat.html)  
Limited time license : [Ethercat sdk](https://rt-labs.com/ethercat/ethercat-sdk/)  
Need a member login : [SSC tool](https://www.ethercat.org/en/products/54FA3235E29643BC805BDD807DF199DE.htm)  

