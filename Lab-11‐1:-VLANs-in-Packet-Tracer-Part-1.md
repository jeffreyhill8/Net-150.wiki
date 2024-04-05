## **Brief Summary -**
In this lab we start off by configuring three different VLAN environments connected in a network. We setup each switch to connect each VLANS as well as trunks so that the switches can communicate with each other using VLANS. Once the VLANs were all configured we were asked to set up network addresses for each PC in the network and do some test pings between each of the PCs to make sure those who are in the same VLAN can connect to one another while those who are in different VLANs cannot. 

## **Problems/Troubleshooting - **
This lab for the most part was pretty straight forward and I did not run into any problems where it was not working I would just say to make sure all the computers are connected to the right ports that you set the VLAN up to or else you will run into problems. I feel like you could easily forget which port you set each VLAN too and if you connect the wrong PCs to the wrong VLANs then you won't have the connectivity you need in the network. 

## **Useful Code -** 
**VLAN (number) -** Creates a VLAN under the specified number \
**name (name of VLAN) -** Sets name to whatever you specified when making a VLAN \
**switchport access VLAN (number) -** Brings you into the directory of the specified VLAN \
**switchport mode trunk -** Changes mode from access to trunk 