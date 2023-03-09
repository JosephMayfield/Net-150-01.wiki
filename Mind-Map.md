# 4 Main Lan Topologies 
Star, Ring, Bus, and Mesh 

* Star: Each network component is physically connected to a central node, such as a router, hub, or switch, in a star topology.

The center hub functions as a server and the connected nodes as clients in a star topology. The central node can forward packets to other nodes in the network when it receives them from link nodes. A star network is another name for a star topology.

* Ring: In a ring topology, device connections form a circular data channel in the network setup. Every networked device is linked to two other ones by two points on a circle. A ring network is all the connected devices in a ring topology.

Data packets move from one device to the next in a ring network until they arrive at their final destination. A unidirectional ring network, which characterizes the majority of ring topologies, allows packets to move only in one direction. Others, known as bidirectional, allow data to flow in either direction.

* Bus: Bus topology, also known as line topology, is a network configuration in which every computer and network device is connected to a single cable or backbone. A coaxial cable or an RJ-45 network cable is used to connect different types of computer network cards to one another.

* Mesh: A network configuration known as a mesh topology has devices such as computers and routers connected to one another. Most transmissions can be spread with this architecture even if one of the connections fails. It is a topology that wireless networks frequently employ. Here is a picture of a straightforward computer configuration on a mesh network.

# Physical Address (aka MAC Address)

* A device is identified by its physical address, also known as its media access control, or MAC, address, to other devices connected to the same local network. The gadget is uniquely identified internationally by its internet address or IP address. Both addresses are required for a network packet to reach its destination.

How to find the Physical Address: 

Click Start > Control Panel > Network and Internet > Network and Sharing Center.

Click the network you would like to view the MAC address for.

Click Details.

The MAC address is listed under the Physical Address heading.

# Command to view IP configuration in Windows

First, click on your Start Menu and type cmd in the search box and press enter. A black and white window will open where you will type `ipconfig /all` and press enter. There is a space between the command ipconfig and the switch of /all. Your IP address will be the IPv4 address. 

# OSI Model layers 

What is OSI Model Layers 

* The seven levels that computer systems employ to interact over a network are described by the Open Systems Interconnection (OSI) model. Early in the 1980s, all significant computer and telecommunications businesses accepted it as the first industry standard for network communications.

The simplified TCP/IP model, rather than OSI, is the foundation of the modern Internet. The OSI 7-layer model is still extensively used, nevertheless, as it aids in both isolating and troubleshooting networking issues as well as helping to depict and convey how networks function.

OSI was first presented in 1983 by executives from the biggest computer and telecom firms, and it was accepted as an international standard in 1984 by ISO. 

7. Application Layer

The application layer is used by end-user software such as web browsers and email clients. It provides protocols that allow the software to send and receive information and present meaningful data to users. 

6. Presentation Layer

The presentation layer prepares data for the application layer. It defines how two devices should encode, encrypt, and compress data so it is received correctly on the other end. The presentation layer takes any data transmitted by the application layer and prepares it for transmission over the session layer.

5. Session Layer

The session layer creates communication channels, called sessions, between devices. It is responsible for opening sessions, ensuring they remain open and functional while data is being transferred, and closing them when communication ends. The session layer can also set checkpoints during a data transfer—if the session is interrupted, devices can resume data transfer from the last checkpoint.

4. Transport Layer

The transport layer takes data transferred in the session layer and breaks it into “segments” on the transmitting end. It is responsible for reassembling the segments on the receiving end, turning it back into data that can be used by the session layer. The transport layer carries out flow control, sending data at a rate that matches the connection speed of the receiving device, and error control, checking if data was received incorrectly and if not, requesting it again.

3. Network Layer

The network layer has two main functions. One is breaking up segments into network packets, and reassembling the packets on the receiving end. The other is routing packets by discovering the best path across a physical network. The network layer uses network addresses (typically Internet Protocol addresses) to route packets to a destination node.

2. Data Link Layer

The data link layer establishes and terminates a connection between two physically-connected nodes on a network. It breaks up packets into frames and sends them from source to destination. This layer is composed of two parts—Logical Link Control (LLC), which identifies network protocols, performs error checking and synchronizes frames, and Media Access Control (MAC) which uses MAC addresses to connect devices and define permissions to transmit and receive data.

1. Physical Layer

The physical layer is responsible for the physical cable or wireless connection between network nodes. It defines the connector, the electrical cable, or wireless technology connecting the devices, and is responsible for the transmission of the raw data, which is simply a series of 0s and 1s while taking care of bit rate control.

# Role of a "router"

One or more packet-switched networks or subnetworks can be connected using a router. By sending data packets to their intended IP addresses, it manages traffic between different networks and permits several devices to share an Internet connection.

*  Network Hub: Every computer or Ethernet-based device linked to a network hub receives data that is broadcast to all of those devices. A switch, which can isolate data transfers to particular devices, is more advanced than a hub.

Local area networks (LAN) that are modest and straightforward are the optimum environments for network hubs. Hubs are unable to offer complex network functions like routing. Network hubs are frequently called "dumb switches" because they operate by indiscriminately forwarding packets across all ports.

Network hubs only have one competitive advantage over switches despite their constrained capabilities and poor scalability: reduced pricing. Hubs started to lose favor in the early to mid-2000s as switch prices decreased. Hub deployment is much less typical today. But there is a market for network hubs. 

* Network Switch: In a network (typically a local area network, or LAN*), a network switch links the devices and forwards data packets to and from those devices. A switch, unlike a router, does not transfer data to networks of numerous devices; instead, it only sends data to the one device it is designed for (which might be another switch, a router, or a user's PC). 

* Broadcast Domain:  A computer network's logical division known as a "broadcast domain" is one in which all nodes inside it can communicate with one another via broadcast at the data link layer.


Consider that a Layer 2 switch is connected to a number of your machines. The hardware of the device learns and retains the MAC address, also known as the physical address, of a device's network cards, which is why it is referred to as a Layer 2 switch. 

* Default Gateway: A default gateway is a node that establishes a link between networks to permit machine communication on other networks. The term "default" portion refers to the fact that this is frequently the first and default course of action.

Accessing websites is one of the most frequent uses of a default gateway; a request is passed through the gateway before it is forwarded to the internet. Connecting many devices to a single subnet is another use case for default gateways. In that case, the default gateway serves as a middleman.  

# Purpose and function of ARP 

ARP is used to resolve addresses by identifying the MAC address that goes with each IP address. A sending system might be aware of the IP address it wishes to send data to in the end, but it might not be aware of the MAC address. 

# IPV4 Addresses 

The fourth iteration of the standard for directing Internet traffic and other packet-switched networks, known as Internet Protocol version 4 (IPv4), was released in 1982 by the Internet Engineering Task Force (IETF). Despite having a 32-bit address space, IPv4 is the most popular implementation of the protocol. The amount of possible unique addresses, which was a little less than 4.3 billion, suddenly started to run out. The pool of accessible addresses didn't run out until 2011 thanks to some ingenious creativity throughout the years that prolonged the protocol's lifespan.

* Understanding IPv4 addressing

Four eight-bit binary digits are separated by a decimal point to form an IPv4 address. Although any numbering system may be used to represent a distinct 32-bit number, dot-decimal notation is the most frequent way to describe IP addresses. 

# Role of the subnet mask

An IP address is split in half using a subnet mask. The host (computer) is identified by one part, and the network to which it belongs is identified by the other.

# Simple subnetting 

* Selecting the correct subnet mask: How to know the subnet mask of an IP address?
In the Windows search fields, type cmd, to open command prompt.
Press Enter.
Type ipconfig/all and press Enter.
Find your network settings.
Your PC's IP address and your network Subnet Mask and Gateway will be listed.

* Identifying the Network Address (all 0's in Host ID): Open Command Prompt
Type ipconfig/all press Enter.
Find your network settings.
Your systems network Subnet Mask along with IP address and gateway will be listed. 

* Identifying the Broadcast Address (all 1's in the Host ID): The broadcast address is always identified in the final part of the host part of an address (starts in the third or fourth octet): If all host bits are set to the binary value “1”, this is the broadcast address. If all host bits are set to the value “0”, this is the subnet address. 192.128. 

*Identifying useable host ranges in a subnet: You can figure out how many hosts you can have in your subnet by subtracting the number of network bits from the number of total bits: in other words, 32 total bits, minus the number of network bits. Let's use 26 as an example. A subnet with 26 network bits has six bits available for the host IP addresses.

# Reserved "private" IP addresses 

A private IP address is an IP address that's reserved for internal use behind a router or other Network Address Translation (NAT) device, apart from the public. These are in contrast to public IP addresses, which are public and can't be used within a home or business network. 

<img width="412" alt="table-private-ip-addr" src="https://user-images.githubusercontent.com/113706426/224147269-d8fd4198-1e14-4dc6-84ba-7f82b2152361.png">

# Using ping to test connectivity 

How to run a ping network test
* Type “cmd” to bring up the Command Prompt.
* Open the Command Prompt.
* Type “ping” in the black box and hit the space bar.
* Type the IP address you'd like to ping (e.g., 192.XXX.X.X).
* Review the ping results displayed. 

#Parsing a Wireshark Capture to find the MAC Addresses and IP Addresses in a Packet

* Open the Wireshark capture in Wireshark.
* Locate the packet you want to analyze.
* Expand the Ethernet section in the packet details. Here you can find the source and destination MAC addresses.
* Expand the Internet Protocol section to find the source and destination IP addresses. If the capture includes * IPv6 packets, you'll need to expand the IPv6 section instead. 















 






