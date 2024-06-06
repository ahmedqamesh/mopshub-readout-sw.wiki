The cornerstone of the software lies in the _UHALWrapper_ class, which serves as a central component for managing various operations necessary for configuring and communicating with the hardware platform. 

## Transmitted Frame 
The frame structure in Python for requesting a message to the MOPS-Hub using the uHAL package is illustrated in the following figure. This frame encapsulates the parameters required for a CANOpen SDO within itself before transmission to the IPBus master via the write_elink_message function.<p align="center">
  <img src="[uploads/72f24d38b3f02d2a25dc9be8597d06d7/Screenshot_from_2024-06-06_14-07-13.png](https://github.com/ahmedqamesh/mopshub-sw-kcu102/assets/8536649/1f9bad00-e155-47ad-a019-5d4d915e746b.pn)" width="400" height="200">
</p>

## Recieved Frame
The following figure illustrates the frame structure of the data extracted from registers 0, 1, and 2 during the reception of a CAN message. The 96-bit frame received from the hardware system carries the payload received from the MOPS-Hub, including all information regarding the MOPS chip.<p 
align="center">
  <img src="uploads/6397a3b9ec65ee5ea21dc42fe9555b38/Screenshot_from_2024-06-06_14-07-30.png" width="400" height="200">
</p>


The status of the internal FIFO of the readout system is monitored by reading back the data accompanied by the condition "ipb_addr = 3", indicating the availability of data on the data_rec_elink register.