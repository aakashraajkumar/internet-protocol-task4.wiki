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

![ip3_3](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/c3a0347a-761f-4bf3-946e-82dc05b17ca0)

d.What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the 
client computer in reply to the SYN? What is the value of the Acknowledgement field in the 
SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the 
segment that identifies the segment as a SYNACK segment? 

![ip3_4](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/78e4bbf4-31e8-4345-b313-6916543c5f4f)

e.What is the sequence number of the TCP segment containing the HTTP POST command? 
Note that in order to find the POST command, you’ll need to dig into the packet content 
field at the bottom of the Wireshark window, looking for a segment with a “POST” within its 
DATA field.

![ip3_5](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/3481366b-9ac2-4c1c-8d9a-1a7271e5b6b3)

f.Plot the RTT graph using Wireshark.

![ip3_6](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/0ee7f3e4-801a-4f60-a189-e99b73c4ddc7)

g.What is the length of each of the first six TCP segments (HTTP POST)? 
![ip3_g](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/8e121096-54b7-4abd-8fd5-e56284fe2175)

![ip3_g1](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/1e8a10d1-b436-49b2-8981-605025f84434)

![ip3_g2](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/c2ae6887-e7eb-472e-9e32-89aa135bdb26)

![ip3_g3](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/6e3d8d04-b870-4b49-9c22-e49c3c49555d)

![ip3_g4](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/69057847-7f64-48b3-b850-c2d079d7648f)

![ip3_g5](https://github.com/aakashraajkumar/internet-protocol-task4/assets/73184652/87f728be-c40e-40a1-b9cc-25575d7fe6a7)

