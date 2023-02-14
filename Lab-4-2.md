# Introduction 
This week in Net-150-01 I learned how to configure and observe a simple routed network/networks. The goal of this lab was to observe the Layer 2 header changes as a packet crosses a router and recognize the role of the default gateway. 

# Info
How you set the default gateway on a workstation in Packet tracer is 1: Click on the PC0, PC1, or PC2. 2: Click on the config tab. 3: go to settings. 4: go down to gateway and enter in your gateway IP address.

How you can set the IP and subnet mask on different interfaces of a multilayer switch is to click on the multilayer switch, choose the Config tab in the window that appears, and then pick the FastEthernet interface that you want to configure. 

How you enter simulation mode in Packet Tracer is to simply click on the Simulation button in the bottom-right corner of the Packet Tracer window. 

# What we did 
In this lab we configured and observed a simple routed network. 

# Screenshots and Question Answers 

![ping 02](https://user-images.githubusercontent.com/113706426/218794022-1d2635bc-d705-42b2-ae38-a78793388ff5.png)

a successful ping between ping between PC0 and PC1  

![Ping](https://user-images.githubusercontent.com/113706426/218793213-99ce48b7-5499-48d2-ad7b-4a88e7fc6768.png)

successful ping between PC0 and PC2.

Source and Destination MAC address of the packet as it arrives at the switch?

![cap2](https://user-images.githubusercontent.com/113706426/218794288-2d037448-c836-4acc-97cc-479690663644.png)

Source and Destination MAC address of the packet as it leaves the switch?

![cap3](https://user-images.githubusercontent.com/113706426/218794462-9a08f5e3-f534-4700-a482-dabb94ddb11f.png)

# Notes
Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch? 

It is the same source because the MAC address doesn't change.

Define default gateway? 

A default gateway is a route to which information is passed when the device does not know where the destination is present.

What is a subnet mask?

A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s. In this way, the subnet mask separates the IP address into the network and host addresses.












