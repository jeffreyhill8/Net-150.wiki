## Brief Summary - 
Inside of lab 10.1 we are already given a network that has all IP addresses and subnets already configured and our job was to set up RIP for these networks. It had us input all the RIP commands and get all computers to connect to one another and then go into simulation mode and see exactly what RIP is doing and how it works. 

## Troubleshooting - 
The only main thing that I found confusing when doing this lab is after configuring and inputting all of the RIP commands if you go back into the configure tab of the router and go to the RIP section it will state that the addresses you input as 10.10.20.0 or 10.10.30.0 all got turned into 10.0.0.0. When first seeing this it made me think I did something wrong and input the wrong stuff but then realized it still works perfectly fine and all the computers still worked properly. 

## Commands used - 
**router rip -** Enters rip configuration in CLI \
**version 2 -** enters version 2 of RIP \
**network "IP Address" -** adds specific network address into RIP \