

### Internet Nuts and Bolts

End systems are connected together by network of **communication links** and **packet** 
**switches**. 

### Communication Links

There are many types of communication links which are made up of different types of physical media, including coaxial cable, copper wire, optical fiber, radio spectrum. 

Different links can transmit data at different rates, with the transmission rate of link is measured in bits/second. 

When one end system has data to send to another end system, the sending system segments the data and add header bytes to each segment. The resulting packages of information, known as packets, are then sent through the network to the destination end system, where they are reassembled into the original data. 

### Packet Switches

A packet switch takes a packet arriving on one of its incoming communication links and forwards that packet on one of its outgoing communication links. 

Packet switches come in many shapes and flavours, but the the most prominent types in today's internet are routers and link-layer switches. Both types of switches forward packets towards their ultimate destinations. 


Link Layer switches are typically used in access Networks and while routers are typically used in network core. 

### Routers and Link Layer switches

**Link Layer switches** connect local devices together. 
They operate at layer 2 (Data Link Layer). They are frames based on mac addresses. They are fast and efficient for local communications. eg could be people connect to wifi router (working as link layer switch for router to users or users to routers)

Whereas **network core**  is backbone of internet, the part that connects different cities, different countries, different networks. 


#### Home routers

A typical home device like TP-Link Archer AX50 is actually 
	1. Router (Layer 3)
		connects your home network to isp
		routes packets using ip addresses
		has a WAN (internet) port
	2. A Switch (Layer 2)
		 The ethernet port on the back act like a switch
		 connect wired local devices
		 Uses mac addresses internally
	3. Wireless Access point
		 Lets phone/laptops connect via WIFI
		 Still part of same local network
	 4. Modem
		 Communicates with your ISP's network
		 via Fiber Internet (Optical Fiber) or DSL (Phone line, copper telephone lines)  or Cable Internet (Coaxial Cable)


### ISPs

End systems access the internet through **Internet Service Providers (ISPs)**, including residential ISPs such as local cable, or telephone companies; corporate ISPs, university ISPs etc.

Each ISP is in itself a network of packet switches and communication links. 

ISPs provide a variety of types of network access to the end systems. 

The Internet is all about connecting end systems to each other, so the ISPs that provide access to end systems must also be interconnected. These lower-tier ISPs are interconnected through national and international upper-tier ISPs such as Level 3 Communications, AT&T, Sprint, and NTT. An upper-tier ISP consists of high-speed routers interconnected with high-speed fiber-optic links. Each ISP network, whether upper-tier or lower-tier, is 21 managed independently, runs the IP protocol (see below), and conforms to certain naming and address conventions.

### Protocals

End systems, packet switches and other pieces of the internet run protocols that control sending and receiving of information within the internet. 
**The Transmission control protocl (TCP)** and the **Internet Protocol (IP)** are two of the most important protocols in the internet. The IP protocol specifies the format of the packets that are sent and received among routers and end systems. The internet's principal protocols are collectively known as **TCP/IP**. 


### Standards

Given the importance of protocols to the Internet, it’s important that everyone agree on what each and every protocol does, so that people can create systems and products that interoperate. This is where standards come into play. Internet standards are developed by the Internet Engineering Task Force (IETF) [IETF 2016]. The IETF standards documents are called requests for comments (RFCs). RFCs started out as general requests for comments (hence the name) to resolve network and protocol design problems that faced the precursor to the Internet [Allman 2011]. RFCs tend to be quite technical and detailed. They define protocols such as TCP, IP, HTTP (for the Web), and SMTP (for e-mail). There are currently more than 7,000 RFCs. Other bodies also specify standards for network components, most notably for network links. The IEEE 802 LAN/MAN Standards Committee [IEEE 802 2016], for example, specifies the Ethernet and wireless WiFi standards






