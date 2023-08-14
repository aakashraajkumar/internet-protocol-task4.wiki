### **1. Open the pcap file “tcp” in Wireshark to answer the following questions.**

a. What is the IP address and TCP port number used by the client computer (source) that is 
transferring the file to gaia.cs.umass.edu?

![ip3_1](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/29742337-281f-4895-b6b6-05cf9382fa78)

b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and 
receiving TCP segments for this connection?

![ip3_2](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/3fc45966-fb1b-4cc4-bb27-481c12ef7560)

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP 
connection between the client computer and gaia.cs.umass.edu? What is it in the segment 
that identifies the segment as a SYN segment? 

![ip3_3](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/24ea392a-2458-40b0-bf41-08c4695c4146)

d.What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the 
client computer in reply to the SYN? What is the value of the Acknowledgement field in the 
SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the 
segment that identifies the segment as a SYNACK segment? 

![ip3_4](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/78e4bbf4-31e8-4345-b313-6916543c5f4f)

e.What is the sequence number of the TCP segment containing the HTTP POST command? 
Note that in order to find the POST command, you’ll need to dig into the packet content 
field at the bottom of the Wireshark window, looking for a segment with a “POST” within its 
DATA field.

![ip3_e](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/f6b113eb-d51e-4fae-b971-66272c8afbb6)

f.Plot the RTT graph using Wireshark.


![ip3_6](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/0ee7f3e4-801a-4f60-a189-e99b73c4ddc7)


g.What is the length of each of the first six TCP segments (HTTP POST)? 


![ip3_g](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/8e121096-54b7-4abd-8fd5-e56284fe2175)

![ip3_g1](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/1e8a10d1-b436-49b2-8981-605025f84434)

![ip3_g2](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/c2ae6887-e7eb-472e-9e32-89aa135bdb26)

![ip3_g3](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/6e3d8d04-b870-4b49-9c22-e49c3c49555d)

![ip3_g4](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/69057847-7f64-48b3-b850-c2d079d7648f)

![ip3_g5](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/87f728be-c40e-40a1-b9cc-25575d7fe6a7)

h.Are there any retransmitted segments in the trace file? What did you check for (in the trace) 
in order to answer this question?

There is no re-transmitted packet in the file as no packets were displayed where "tcp.analysis.retransmission" and "tcp.analysis.fast_retransmission" filter was used.

![ip3_h](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/8553c341-3c24-44e5-af0a-0b0147ac54c4)

![ip3_hScreenshot_1](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/708383e9-28d9-490c-bd6e-d9e62ac52613)

There is no retransmission of packets. This can be concluded by observing the graph which is increasing monotonically.

![retransmission](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/fb48cabc-b918-431b-8d9b-b712543d4ac2)


i.What is the throughput (bytes transferred per unit time) for the TCP connection? Explain 
how you calculated this value. 

Throughput is the Calculation of successful data transferred from source to destination within the time period. Higher Throughput means reliable fast data transfer, to calculate the Throughput in wireshark, Take the First ACK Packet (1 Byte No.4 Segment) and Last ACK Packet (164091 Bytes No.203 Segment), Find Difference Between Them Total Data = 164091 - 1 = 164090. Total Transmission time can be calculated by the Difference of Time in First ACK Segment (0.026477 seconds in No.4 Segment) and the Time in Last ACK Segment (5.455830 seconds in No.203 Segment), Therefore Total time is 5.455830 - 0.026477 = 5.4294. Therefore, Throughput of this TCP Connection = Total Data Transmitted / Total Time.  

                           Throughput = 164090 / 5.4294 = 30222 Bytes/Sec



# UDP

j.Select one UDP packet from your trace. From this packet, determine how many fields the 
are in the UDP header. Name these fields.

![ip3_j](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/baa2b355-52f9-477c-ba56-a6acc8e2135d)

k.By consulting the displayed information in Wireshark’s packet content field for this packet, 
determine the length (in bytes) of each of the UDP header fields. 

![ip3_k](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/6ab3f8c2-bbe3-43b4-8935-9a9e95eb8d54)

l. The value in the Length field is the length of what? Verify your claim with your captured UDP 
packet.

![ip3_l](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/5cbce385-ed54-4526-b943-9c08c89db85c)

m.What is the protocol number for UDP? Give your answer in both hexadecimal and decimal 
notation.

![ip3_m](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/bf3babbf-6585-4031-8a65-d965a7174a4d)

n.Examine a pair of UDP packets in which your host sends the first UDP packet and the second 
UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in 
response to a first packet, the sender of the first packet should be the destination of the 
second packet). Describe the relationship between the port numbers in the two packets.?

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and conversely the destination port of the UDP packet sent by the host is the same as the source port of the reply packet.

![ip3_n1](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/95c8f5b2-6f53-415d-a7d6-632bf458322b)

![ip3_n](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/ade70495-075b-4fb1-8d1f-f048910146d5)





