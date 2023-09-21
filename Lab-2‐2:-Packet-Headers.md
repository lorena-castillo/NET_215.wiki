Lorena Castillo

Ginter 

Net-215
***


**Objective: In this lab, students will observe the headers added by various layers of the OSI Model.**
>We will be looking at the raw bytes of the packets

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/6ffaece7-2817-45f7-b00f-105f46d74395)






*Answer the following questions (1 point each):*



## Ethernet II

*How many bytes are included in the header?* There are 14 bytes within the Header


![image](https://github.com/lorena-castillo/NET_215/assets/90153977/68a6b6f0-2dff-4dcf-91ed-10648590b92c)


*Which bytes represent the destination MAC? Which bytes represent the source MAC?*

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/3ab557e3-004b-4988-a01e-1e663602ff03)

> These are the destination MAC starting from  (84:17:ef:eb:d1:bb)

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/9e83d1e4-b687-4d9e-a9cc-b49b05cec862)


>These are the source MAC bytes address (28:3a:4d:84:e1:7f)

## Internet Protocol Version 4


Answer the following question: How many bytes are included in this header? (1 point)
![image](https://github.com/lorena-castillo/NET_215/assets/90153977/1a015829-d2b9-4444-8ce6-b6b53762367e)

> There are 20 bytes in this header 
Answer the following question: Why is the packet's Ethernet header the first bytes we see in the packet? (1 point)
Wireshark would contain info needed in order to handle and route network packets, The Packet ethernet header is the first bytes you can easily tell due to Data Link Protocol, when Wireshark captures a packet it starts by first handling raw data frames and sending them to the physical network. The Diestinationn MAC address addresses the Ethernet frames address, The Source MAC would tell it were to be sent to in the Ethernet frame. This will help analyze your local area network.


## Switch ping , pcapng wireshark

1. How many bytes are included in the **Ethernet header of the ARP response packet** (the second one in the capture)? How many are included in the Ethernet footer (i.e. padding)  of this packet?

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/0de05f4c-b5a4-42c3-b298-0d710ad6e0fd)

There are 32 Bytes in the Etherne header however in the ARP type we only have  2 bytes 

![image](https://github.com/lorena-castillo/NET_215/assets/90153977/7bd76ef9-f65c-436c-beb9-e530e7f30438)


1. Why is there a footer/padding included in the response packet? (Hint: Check out the 'ARP Request' section at
>The EtherType value 0x0806 in an ARP packet tells us it's an ARP packet. Both the ARP Request and ARP Response have the same size because they include the same amount of padding to match the Ethernet frame size.