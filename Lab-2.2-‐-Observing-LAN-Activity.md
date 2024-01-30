##  **Brief Summery**
Inside of this lab it had us really look into the ping command and seeing how we can gather both the sender and destinations IP and Mac address through the use of Wireshark. We tested this both with our current default gateway address as well as a random website and in both cases with a successful pin you can look up exactly what mac address the person you pinged has. 

## **Useful Code**
**ipconfig /all -** Shows IP information for all network adapters in use on your current system \
**ping -** Test reachability of a network 

## **Questions**
_**What is a MAC address and what are its components?**_ \
A MAC address (media access control address) is a 12-digit hexadecimal number assigned to each device connected to the network, this address is normally found within the NIC (Network Interface Card) and can be used as a unique identifier during manufacturing. \
_**How to get a MAC address.**_ \
MAC addresses are normally pre programmed onto your computer by the manufacturer of the parts. In order to find out what your preexisting MAC address is you can find it through commands such as ipconfig /all, ways such as Wireshark which was shown through this lab and more. \
_**What is Wireshark and how to use it.**_ \
Wireshark is a free packet analyzer that you are able to use to capture what is going on in your computer and analyze the capture to make sure everything is running smoothly. In order to use Wireshark you have to have it downloaded onto your system, select what network you want to analyze, and click on the shark fin on the top right of the application which starts a capture. Once you feel comfortable with the capture you took you can click on the red square next to the shark fin to stop the capture and analyze it in whatever way you need. \
_**How to find a protocol in Wireshark.**_ \
While in Wireshark you are able to either look under the protocol section of the Wireshark capture and scroll through the capture until you find the protocol you were looking for or search up in the search bar on the top of Wireshark whatever protocol you are looking for and it will give you everything that was found using that protocol. 