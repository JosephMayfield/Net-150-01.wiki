## Introduction 
In this lab, I went and worked on part 2 of working with VLANs and connecting a router as the default gateway so that way all the PCs can ping one another even on different VLANs without having the ping fail.

## Goal
* Configure inter-vlan routing on a multi-layer switch
* Research what is a router on a stick
* How to implement router on a stick in Packet Tracer

## What I Did
I had to configure the router by using the concept router on a stick. I had to create sub-interfaces on a router for my VLANs. These are virtual interfaces and for each sub-interface, I had to configure an IP address.

## Screenshots and Answers.
* On 3rd Floor Switch Only:
Go to Config Tab GigabitEthernet0/1 and change to Trunk
![unnamed](https://user-images.githubusercontent.com/113706426/232073990-b16a560a-5752-4b6a-b133-b75eebc0edbb.png)

* Connect Router interface FastEthernet0/0 to GigabitEthernet0/1 on 3rd Floor Switch using a straight-through cable
![Straight Through](https://user-images.githubusercontent.com/113706426/232074230-04545155-189e-494a-ad16-fbcb17aa6473.PNG)

* To fix this, go to the CLI in packet tracer and type exit until you see Router#. If you see Router> you have typed one too many exits and you need to type enable to get back to privilege mode. 
![mdmdm](https://user-images.githubusercontent.com/113706426/232074425-313cb40a-a094-4873-b36c-97c193929aad.png)

* Submit: Screenshot of ENG-PC1 pinging ACT-PC3
![dadaa](https://user-images.githubusercontent.com/113706426/232075115-c799f778-a545-4436-a22e-17976d054566.png)
