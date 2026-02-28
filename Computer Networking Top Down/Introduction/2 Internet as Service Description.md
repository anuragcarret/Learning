
We can also describe the internet from an entirely different angle-namely, as an infrastructure that provides services to applications. 

The applications are said to be distributed applications, since they involve multiple end systems that exchange data with each other. 

Importantly, internet applications run on end systems- they do not run in the packet switches in the network core.

Although packet switches facilitate the exchange of data among end systems, they are not concerned with the application that is the source or sink of data. 

**How does one program running on one end system instruct the Internet to deliver data to another program running on another end system?**

End systems attached to the internet provide a socket interface that specifies how a program running on one end system asks the internet infrastructure to deliver data to a specific destination program running on another end system.

This Internet socket interface is a set of rules that the sending program must follow so that the Internet can deliver the data to the destination program.


the postal service has its own “postal service interface,” or set of rules, that Alice must follow to have the postal service deliver her letter to Bob. In a similar manner, the Internet has a socket interface that the program sending data must follow to have the Internet deliver the data to the program that will receive the data.

We have just given two descriptions of the Internet; one in terms of its hardware and software components, the other in terms of an infrastructure for providing services to distributed applications.
