#  Lectures/Notes

*Net Protocols: the idea that it defines and rules down the communication between network devices*

* Identifying how to reach the receiver to its destination 
* Formats the rules of how data is sent (sents of messages being sent across the OSI Models )
* Rules on how those data “packages” are sent and received.
   

*Protocol suite:*    Sets of protocols used in order to work  together

 A. Layering models-abstraction that separates protocol based on function rather than implementation 
  > An organized structure used for systems complexity for protocol designs and implementations 

  > Helps focus on aspects and communication one step at a time 

***

Networking Models types 

1. Protocols Models 
> Closely matches structures for the particular suite 

> TCP/IP models (protocol models), since they describe the "Functions" of each layer protocol within the TCP/IP Suite

2. Reference Models  
> This model would **describe**  the consistency of each particular layer on how it needs to be done at particular layers " however won't tell you how it was accomplished. (Give layouts without much text context help)

***


    **Benefits of Layering Models (+) **

1. Protocols design Assistant - Help operate models with specific layering defined info for it to be acted upon. As well it helps define interfaces (layers #1-#7 )
2. There is collaboration taking place 
3. Prevents potential changes to affect each other on the layers 
4. It's a Common Language - describe net functions and capabilities 
***

## Layered Models

1. In protocol implementations, data flows from one protocol layer to the next as per the layering model.
2. **General Procedure** The Application receives the data packets, The packet gets passed through each layer protocol 
3. When it reaches the receiving computer, the packet moves up through the protocol layers.


Application > Transport > Internet > Net Interface <=>  Net Interface > Intenet > Transport > Application
![image](https://github.com/lorena-castillo/NET_215/assets/90153977/5658309e-29c0-4e4f-bdc9-1d6b0b2c257d)


## OSI Seven-Layer Reference Model 
--> A visual description of what is going on with a particular networking system


-->Narrow down problems  [easy to know where the problem could be located]


--> Specify programming tasks


--> Facilitate communication customers understand which layer their products work with, or whether it works “across the stack”

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/0bd081b7-2da2-4dc5-99ca-5483dd0bf4e0)

Layer 01  Physical  
>1's & 0's are physically sent between nodes (cable types, layout pins, voltages) and receive bits 
>Radio frequency link (802.11 wireless systems)
> Detail the specifics of the transmission medium and hardware infrastructure.

Network Interface Layer (TCP/IP 01)
> Provide specifics regarding the communication between upper protocol layers (software-based) and the underlying network infrastructure (hardware-based).

Layer 02 Data Link
> Provides node-to-node data transfer [ex. A Network Adapter using MAC address to send packets to another Network Adapter]
>**Media Access** How systems understand 1's and - 0's across shared media 

Layer 03 Network
> Rules how to communicate across the Internet (across multiple interconnected networks )
> Made up of *Logical Address * [IP address v4/v6]

>Packets forward --> routing 

Layer 04 Transport 
>The communication between one application program on a device(smart device/computer) get send to another 
>Includes the specific *Maximum data rates* that get accepted 
  > Avoid network traffic
  > To ensure that the data is received in the proper sequence.

Layer 05 Session 
>Function used in order to set, and coordinate the response duration time (how long a system should wait to respond) as we as a termination between the application of the end session

Layer 06 Presentation
> Would showcase the Application / Network 
> Ex. Would show the data Encryption & Decryption proving a "secure transmission"

Layer 07 Application
>The Closest to the end user 
>The protocols that get to interact with the users directly
>ex : [Email exchange , Web browsing , telephone services , video meeting ]






***


## TCP/IP
![image](https://github.com/lorena-castillo/NET_215/assets/90153977/ca2a0c38-0a0d-436d-9ba5-e86924df87f7)



***
**Headers** 
> 
![image](https://github.com/lorena-castillo/NET_215/assets/90153977/c71e7f16-2f65-4af4-8f85-4dd575aa07b0)

a. Each layer ensures the message/s arrives as expected 


b. If the protocol software is found in two machines then it exchanges info
[each layer would add extra info into the packet]


c. Header: Any additional info added by the protocol, Usually the **transport layer ** prepends a header, and then "Internet" prepends a header, etc.


d.  Data gets passed down through the different layers, it gets encapsulated (wrapped) with headers that contain the metadata needed for that layer
* In the "NETWORK LAYER the header will be added in the beginning and not at the end like the rest 





#  Class Labs/Activities
1. Lab 2.1 [OSI observation capture](https://champlain.instructure.com/courses/2088096/modules/items/100526829)
2. Lab 2.2 [Packet Header](https://champlain.instructure.com/courses/2088096/modules/items/100526831)







#  Homeworks/Assignments
a. Assignment 2.1 OSI model 
b. Reading Week#3 Preview