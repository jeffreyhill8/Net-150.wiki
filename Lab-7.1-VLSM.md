## Brief Summery - 
Inside of this lab, we were given a rather large network that we were meant to subnet. Throughout the lab, we had to figure out the subnetting as well as build the network that we were given inside of the packet tracer and make sure that every computer can communicate with one another. 

## Troubleshooting - 
Inside of this lab I did have a good amount of trouble with the actual packet tracer itself: 
For one I had a lot of problems connecting three different networks to a single router inside of packet tracer - For this problem we were able to solve it by turning the router off **zooming in** on to the back of the physical router and adding another gigabit ethernet port onto the router itself. 
The next main problem I had was with connections after fully setting up the RIP - For this problem first remember to go into CLI after connecting to RIP and type in the command version 2 and **save** the configuration. But after saving I still wasn't having any connections. Make sure after all configurations are saved your serial addresses are still put in place because for me it took them out and that took me a few minutes to notice. 

## Commands Used - 
Version 2: Once in the RIP configuration you can type in version 2 to change the RIP version type

## Subnetting Hosts - 
/32 = 1 host \
/31 = 2 hosts \
/30 = 4 hosts \
/29 = 8 hosts \
/28 = 16 hosts \
/27 = 32 hosts \
etc. Hosts double for every less bit there is 