## Validate the board 

Now that you know the STM32 part and the LAN9252 part are working we have to validate the entire board : 

1. Compile and flash the [ethercat_tx.ino](https://github.com/Gepetto/DieBieSlaveduino/tree/master/examples%20/ethercat_tx)

2. If the STM32 return "initialized" all is right, the STM32 and LAN9252 are working together !
3. Launch the `ebox` or `simple_test` from  [SOEM](https://github.com/OpenEtherCATsociety/SOEM/tree/master/test/linux) (for best result you can custom the printf), you should receive something. The RUN LED should light up .   
Other way : read the data sended with wireshark. 


TODO : make this test with Twincat. In a first try nothing was received using Twincat. Wrong ESI htlm file ?  