# Introduction 
In today's lab, we got a look into observing an ARP in Packet Tracer. The goal for this lab is to become familiar with Cisco's network emulator tool - Packet Tracer. Its also to gain some more exposure to Address Resolution Protocol and Ethernet and develop a deeper understanding of the relationship between these two protocols.

# Overview 
In this lab, you will use Packet Tracer to simulate a small network consisting of 4 computers and a switch. You will examine the address table of the switch and the ARP tables of the computers. Then you will initiate some communication between the machines and watch the frames.  Analysis of the frame contents will help understand how ARP and Ethernet work

# Screenshots of the lab 

What is the MAC address of the ethernet adapter on PC0?

![4-1 SS](https://user-images.githubusercontent.com/113706426/222555342-5bfae791-302b-47dc-8b81-4568509675d0.png)

The MAC Address of the Ethernet Adapter  is 0001 .C7E0.058E 

Is there an IP address? 
There is no IP address 

Click on PC0 - Desktop Tab
Open the Command Prompt 
Type arp  –a to  see the arp table and review to see if there are any entries

There are no entries 

Screenshot showing successful ping between PC0 and PC3

![ping 03](https://user-images.githubusercontent.com/113706426/222556566-3d536a1a-1312-4885-8962-ad84a84517a7.png)

Verify that all of the PCs can ping one another.  If not, troubleshoot and fix it! 

All of them can ping

Screenshot showing that all the PC systems can ping 

![ping between](https://user-images.githubusercontent.com/113706426/222556806-8214ae02-8f58-47c3-866b-4bab0a038eae.png)

Screenshot of the completed table 

![completed table](https://user-images.githubusercontent.com/113706426/222557150-92653e1f-2fa0-490e-a0e2-ff688e3a9ee2.png)

Screenshot of Packet Tracer showing all 4 PC's connected to switch 

![pc connected to switch](https://user-images.githubusercontent.com/113706426/222557494-fa3bbd1e-0345-43ff-90c3-96989cfa9b27.png)















