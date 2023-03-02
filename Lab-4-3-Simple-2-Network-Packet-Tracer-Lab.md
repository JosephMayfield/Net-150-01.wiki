## Introduction 
This week in Net-150-01 I learned how to observe the role of the router and how to identify the impact of each network as its own Broadcast Domain 

# Info 
We set this lab up to get the laptop, servers, switches, and router. We had to set up the IPs and Default Gateways for the Foster and Skiff Network addresses. We then had to assign the IPs on the CNCS Router to the Foster Network Interface, and Skiff Network Interface. Then we had to configure the IPs Subnet Mask and Default Gateway to the Laptop and Server. Then `ping` the server from the laptop. After that, we had to do Traffic Analyze in Packet Tracer. We did this by using the simulation mode and how you use it is to go to the bottom right corner of your screen next to the little stopwatch and select the Simulation button. What the simulation does is show you what is happening with the lab and everything you have just set up. We then had to practice saving a router config. In order to do so we had to go back to the Real-Time (clock) and go to the router: config tab: and hit Save NVRAM. after doing that we had to check to see if the IPs are still there. 

# Steps 

Traffic Analysis in Packet Tracer

1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)

2. From Laptop - open up "Web Browser" on Laptop Desktop

3. Enter the IP address of server and hit "go"

4. Use Capture/Forward to send to packets hop-by-hop

5. Continue until you see HTTP Packets in the Simulation Panel

6. Review Packet Details of a HTTP Packet in the Simulation Panel



Practice Saving Router config

1. Go back to Real-Time mode (clock)

2. From Router: Config Tab: Save NVRAM

3. From Router: Got to "Physical Tab" and use power button to turn off router. 

4. Power back on by clicking the button again

5. Use Fast Forward button to get links back

6. Check router to make sure Interface IP's are still there

# Screenshots 

Ping server from laptop 

![Ping server Laptop](https://user-images.githubusercontent.com/113706426/222550781-0070c248-7a43-42e9-98a1-1d3810932787.png)

Screenshot of Details (Inbound or Outbound PDU) of a HTTP packet that includes the Source/Destination MAC, Source/Destination IP Address 

![NCS](https://user-images.githubusercontent.com/113706426/222555987-d4fd77f7-b97e-4070-8302-b721a4bcdf2a.png)


Screenshot of CNCS Router showing IP address on an Interface 

![inbound outbound](https://user-images.githubusercontent.com/113706426/222551099-6652dab8-0414-435f-a4c2-6ed42d19813f.png)

# Tips/Tricks 
When needing to repeat a step like `ping` or `arp` in the command prompt just hit he (UP) arrow key it saves time. 






