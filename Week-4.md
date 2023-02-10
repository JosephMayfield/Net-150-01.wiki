# Introduction 
This week in class we got started on learning about ARP Observation. Our objective for this LAB is to Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.

# What We Did 
In this lab we had to scan for our default gateway using ` arp -d `. This was so that we could analyze and capture for ARP packets. 

# Screenshots and Deliverables 
**Deliverable 1**: Find the ARP broadcast that your computer used to find the gateway's MAC address. Provide a screenshot that shows the source and destination MAC address of this broadcast.

![first imnage](https://user-images.githubusercontent.com/113706426/218126071-87495c85-909a-44c8-a01e-146c012f116e.png)

**Deliverable 2**: Find the ARP reply from the gateway back to your computer. Provide a screenshot that shows the ARP reply packet indicating the MAC address for your gateway.

![Capture](https://user-images.githubusercontent.com/113706426/218126283-218b9cb9-24ed-4d4d-91c9-5d69c9a9b6cd.PNG)
In this image the IP request (See Highlighted Text) 

**Deliverable 3**: What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?
The ARP request is asking us for our MAC address and the ARP reply is giving us the MAC address of my system. 

**Deliverable 4**.  Figure out how to create a display filter for ARP traffic only and provide a screenshot showing any ARP traffic related to your neighbor's system.

![DennisIP](https://user-images.githubusercontent.com/113706426/218126676-0919832e-1c9d-4c94-bba0-e18049002863.PNG)

**Deliverable 5**.  Using a piece of paper and a pencil/pen or even a whiteboard.  Draw out the sequence of ARP request and Response to and from your neighbor.  Take a picture of this with a mobile device and include it as part of your deliverable.

![HEHEH](https://user-images.githubusercontent.com/113706426/218126902-a0a87f4e-be11-422d-8684-a9c134a6bdf3.jpg)

Repeat the capture and ping- but this time ping Google's Public DNS server - 8.8.8.8

**Deliverable 6**.  This is important.  What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?

We cannot get the MAC address of google because its not on our local area network of our VMs



