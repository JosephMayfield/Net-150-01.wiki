## Introduction 
In this lab, we took a look at how to demonstrate and understand VLAN uses and limitations and simple configuration of routing between VLANs

# Goals 
* Demonstrate the need and impact of  VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports

# What We Did
We had to create 3 sets of floors in order to create our VLAN module. floor one being ENG, floor two being MKT, and floor three ACT. We then had to add the VLAN numbers for the Access Port configuration per interface. Then configure the Trunk port that will be used to connect the switch to the 2nd Floor Switch. Then we had to connect the devices by assigning their appropriate IPs to the PCs. Finally, we had to ping the PCs after connecting the cables to the proper systems and devices. 

#Screenshots and Answers 
* Screenshot of ENG-PC1 pinging ENG-PC2 (2 Points)
* Screenshot of MKT-PC2 pinging MKT-PC3 (2 Points)
* Screenshot of ACT-PC1 pinging ACT-PC3 (2 Points)
![PINGVLAN](https://user-images.githubusercontent.com/113706426/231207992-1ac6e2b1-e6f8-4905-9ac0-f539c6fdaed6.PNG)
* Answer to question: Why can't PC's on different VLANs ping one another? (3 Points). Switches are a layer 2 device but in order to ping across different VLAN you need a layer 3 device to connect the networks like a router. 





  
