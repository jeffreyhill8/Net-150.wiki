## Brief Summery 
Inside of this lab we ended up doing multiple pings to both our own default gateway as well as to partner workstations. After these pings were executed we would use a Wireshark capture and observe what we notice about the ARP captures found within these Wireshark images. We were able to find MAC addresses for the networks that were on our LAN but we were also able to notice that when capturing addresses outside our LAN we are not able to actually capture their MAC addresses. 

## Questions 
**How do you dump ARP cache inside of Linux?** \
If you wanted to use Linux to dump your ARP cache one way to do this is by -d flag inside of terminal. This can be helpful if you had an entry of arp cache causing issues with your network or if you just wanted to dump the ARP cache for any other reason. 