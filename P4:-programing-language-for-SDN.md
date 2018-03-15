## What is P4?

P4 is a programing language for network data plane, it was first introduced by the paper "Programming Protocol Independent Packet Processors [1]", meaning it is a programing language that can process data packets and are independent of protocols. P4 is used to write a program to give instructions to data forwarding devices (such as switches, NICs, firewalls, filters). It is considered as a way to change the design of the conventional network devices.

P4 is considered as a real way to SDN, it can not only define how data is forward as OpenFlow, but also able to software define how to process the data on devices such as switches.

## P4 designs

The propose of P4 is to solve the problems that OpenFlow is not able to address. OpenFlow was envolved from 1.0 to 1.5, but still, lack the flexibility on programmability, it does not support dynamically change match fields. Switches need to be reprogrammed when we need to add a new match field.

P4 has following three advantages:

1)Flexibility on defined processing flow of forwarding devices. This is a real way to SDN compare to OpenFlow.
2)Protocol independent, forwarding devices do not need to care about any semantics of the protocols. It defines the header formats in the program for the target protocols, so it can support any protocols.
3)Target device independent, meaning it can be compiled against different types of device architectures, like CPU, FPGA, ASICs...

## P4 components:
P4 consists of Header、Parser、Table、Action and Control Programs. Each packet has a head definetion for different protocols, so P4 need to define the corresponding head in the program to support. Parser is used to extracts headers by walks an incoming byte-stream. Tables are used to describe Match+Action relationships, to map the actions to match fields. P4 defines a set of instruments for actions, such as setfield, addheader, checksum... Control Flow allows P4 for conditional execution and relative sequence of actions.

## Reference
1. Bosshart P, Daly D, Gibb G, et al. P4: Programming protocol-independent packet processors[J]. ACM SIGCOMM Computer Communication Review, 2014, 44(3): 87-95.
2. www.p4.org.
3. https://en.wikipedia.org/wiki/P4_(programming_language)

