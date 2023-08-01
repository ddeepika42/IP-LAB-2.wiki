# 1) PING
ping is the primary TCP/IP command used to troubleshoot connectivity, reachability, and name resolution. Used without parameters, this command displays Help content. You can also use this command to test both the computer name and the IP address of the computer.
a) b)![WhatsApp Image 2023-07-31 at 2 54 47 PM](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/420a4ea6-b020-4e07-be77-60e8279e95f8)

c) ![PING](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/10448647-3197-40e2-a572-31461c50c266)

# 2) TRACEROUTE USEFULNESS
Running traceroute is helpful for figuring out the routing hops data has to go through, as well as response delays as it travels across nodes, which are what send the data toward its destination. Traceroute also enables you to locate points of failure.
a) ![tracert](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/15cc82f5-9a48-465d-b945-dacb4825561b)
b) ![tracert2](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/1bbb802a-42ba-4620-a96a-58ab7d2363f3)

# 3) NETSTAT 
a) ![netstat -r](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/f90450df-1271-414a-80c9-7c56fb8fe5ba)
![netstat-r](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/a1616ce7-e826-48cd-9a5c-c638ccc6f7ed)
b) ![netstat -e](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/02db62d0-14e2-43b3-b778-5b2801d84583)

# 4) NSLOOKUP
Nslookup is the name of a program that lets users enter a host name and find out the corresponding IP address or domain name system (DNS) record. Users can also enter a command in nslookup to do a reverse DNS lookup and find the host name for a specified IP address.
a) ![nsslookup 1](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/6e785fe0-6e0b-49d5-9be5-142032798ec5)
b) ![nslookup 2](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/36c28e05-fa03-49c4-9533-a06290f5c5de)
c) ![nslookup 3](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/82e2ea91-477a-4f73-b840-0a48d9a3baa6)

# 5) ARP and RARP 
ARP is used in sender's side to map the receiver's MAC address. RARP is used in receiver's side to map the sender's IP
a) ![arp 1](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/838569b5-d939-4c04-984e-89401851ab53)
b) ![arp 2](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/e0bdf6ab-a2f5-4f3d-8a25-e4d42341f4a9)
c) ![arp 3](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/a0f3b21e-a586-41ed-9c33-3eed48d931a4)
d) ![arp 4](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/38f4a893-e0a7-441a-aa6e-b972ea683e02)

# 6) TCPDUMP
a) Using tcpdump, get the information about the general incoming network traffic with domain
names.
![6 a](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/75257339-8766-4c18-a498-f893d3f36ff9)
b)Using tcpdump, get the information about the general incoming network traffic with ip
address on specific interface.
![6 b](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/7e08feb1-145b-4194-8d28-0e078c3c8e6b)

# 7) 1) WIRESHARK
Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network.
![WIRESHARK](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/1ce9b8d4-f586-4024-9a30-731c12e0b7fd)
a)Analyze the traffic file.
 -Find the data transferred
 ![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/d8145752-8ce5-4054-b75a-752f11d2e0fc)

b) Source and Destination address 
*Source 192.168.31.89
*Destination 192.168.31.16
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/7902a85e-dfbc-479a-9a03-4b4a46477942)

c) Data length (Bytes) and verify the checksum status on destination
*Data length : 8
*Checksum Status : good
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/5a8b6f28-9d49-4ef5-b3bc-2d409586de45)

2) a) Find the name and type of file
*Name of the file : http://192.168.31.67/1.jpg
*Type of the file : image/jpeg\r\n

![7 2 a](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/e5307083-c704-4070-abce-52b4cc4dfec9)
![7 2 a(2)](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/43c26097-061f-4c57-b202-40c27b2f683e)

c) b) Export that file from that web traffic, then analyze the file for any secret information.

![7 2 b](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/995314eb-8a5a-4102-beb6-d9cc9cc2c5da)

 3) Sensitive information via call
**CONVERSATION**
Hi customer support team 
I would want to be as ... to clear this level. 
Could you help me with that .
okay, Dont share this password with anyone. sure,
L for Lazor
m for masterbilt
b for battlefield
o for outthrust
Thank you 
Alright thank you

![7 3](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/430a3092-adcb-4214-8068-91e02643f349)

3) b) Find the call-ID when the status of the call is ringing.
![7 3 b](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/db5c51e3-3ceb-44da-9721-bda21453fa97)

4) Bluetooth devices communications
![7 4](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/579824e4-0426-4092-8eef-b9735e4c401c)

a)WPA HANDSHAKE
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/0e1da037-b44f-4ba9-bc4c-daf96f8496d1)
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/3382a5e2-43d1-4686-aa32-886925e6a9fe)

b) GEO LOCATIONS ALL THE ENDPOINT OF WIRELESS DEVICES
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/3cc8c3cb-7e6d-4a65-9f80-bf0225f16f42)
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/43ab13e1-f255-4913-9a37-6eec7e988ffa)

c)PROTOCOL LEVEL INFORMATION TRANSFER
![image](https://github.com/ddeepika42/IP-LAB-2/assets/59677495/133ad9c8-b40f-4609-ae37-6642d536717a)












