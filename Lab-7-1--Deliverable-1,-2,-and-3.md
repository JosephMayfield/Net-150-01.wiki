## Introduction 

In this lab, we looked at VLSM using Classful Subnetting without regard to the number of hosts in each subnet, leading to inefficient IP allocation.  We are going to appropriately allocate subnets using VLSM.

## Background 
PPC uses the private class B space of 172.16.0.0/16.  Currently, all hosts are on the same network, causing hate and discontent due to network performance impacts (hence, the sacking of Henry).  Here is some information that may help you in designing your subnet scheme.

## Mumbai Divisions
* Manufacturing will need 612 hosts
* Engineering will need 31 hosts

## North American Divisions
* Sales are the largest division with a host requirement of 1200
* HR needs 10 hosts  
* Accounting will need space for 24 hosts (note gateways are part of this number too)

## Problems I Had
I had a good set of problems when working on this lab. One of them is stuck wondering how to get the IPs to work, but I learned that they all can't have the same corresponding numbers within the IP, or else it'll overlap and mess everything up. I also had trouble with the pinging because I didn't put in the write Ip from my table. I learned that when pinging systems and servers, the ARP may be slow, making the pings fail and then succeed after pinging again. 

## Screenshots
PDU Tests:
* Accounting First to Sales First
* Sales Last to Manufacturing Last
* HR First to Engineering First
* Engineering Last to Sales Last 
* HR Last to Accounting Last
 
![unnamed](https://user-images.githubusercontent.com/113706426/232587916-b31941bb-8d68-4528-a09d-a69865ce95d6.png)

Table For Lab:

![Screenshot 2023-04-17 151908](https://user-images.githubusercontent.com/113706426/232589218-c890d9f4-f0b8-4bc9-95f4-400c33effd10.png)




