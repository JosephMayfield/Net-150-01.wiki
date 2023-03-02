## Introduction 
In this lab, we got to take a look at what is like to work with routing Routers. The objectives that we had to work through and get to today were configuring and observing a simple routed network. 

# Goals for the lab 
The goals for the lab were to Configure a network, observe the Layer 2 header changes as a packet crosses a router, and recognize the role of the default gateway. 

#Info 
We first got started by building the lab using 5 PCs, a Router, and a Switch. We then had to configure the IPs on the router interfaces. which we needed 3 different networks/IPs. then we had to set the appropriate IP's to your workstations. Workstation IP should be in the same network as the default gateway. We do this by going into each PC and going into the config tab and going down to the Fast Ethernet under the interface and then looking for text that says IP address under IP configuration. Once all of the interfaces are configured, try pinging from HELLO! laptop to Ping Me laptop. We then had to use a sniffer which inspects packets when pinging the PCs. 

#Screenshots 

Screen Capture of the networks used in the lab

![Networks build](https://user-images.githubusercontent.com/113706426/222561477-b5b8bc8b-4ae0-4fa6-8867-ef34f06cfe1f.png)

Screen capture of router IP settings

![1](https://user-images.githubusercontent.com/113706426/222561770-927830da-5663-4fa6-8963-6937987eb6db.png)

![2](https://user-images.githubusercontent.com/113706426/222561773-bf6d11e6-1075-4bbb-a97b-b0b01731eebe.png)

![3](https://user-images.githubusercontent.com/113706426/222561776-98322c5d-f865-4680-b653-46bd3248fb44.png)

Screen capture of HELLO! pinging Ping Me

![ping me](https://user-images.githubusercontent.com/113706426/222562259-abc9aea0-6943-4443-af63-34b22affae2a.png)

Screen capture of sniffer GUI info

![gui](https://user-images.githubusercontent.com/113706426/222562533-3257d870-a391-42b6-8f8d-36dae0afa954.png)

What was different about the sniffer information when it was connected to a hub?

Before there were no STP packets and I saw the ARPs and the ICMPs and Packets. With a hub, you can see all of the traffic that's happening.

![random](https://user-images.githubusercontent.com/113706426/222562719-76885f86-7425-4759-875d-0455dbeb36e8.png)




