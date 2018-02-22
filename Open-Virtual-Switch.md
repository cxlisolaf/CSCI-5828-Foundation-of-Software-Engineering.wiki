# Introduce to Open Virtual Switch

Xiaolan Cai

## introduction
The virtual environment plays a critical role in the success cloud computing and data centers. Clients can port their applications to the servers flexibly by dynamically adjusting the number of VMs(Virtual Machines) according to the demand. Although the Linux bridge can be used as traffic connections between VMs inside the hosts and outside world, it is not adapted to the multi-server VMs deployment. 

Open vSwitch is a software Defined based method to virtualize network layer on hypervisors, thus provides the network connection for VMs on one/multiple hosters. From the "/www.openvswitch.org": "Open vSwitch is a production quality, multilayer virtual switch licensed under the open source Apache 2.0 license. It is designed to enable massive network automation through programmatic extension, while still supporting standard management interfaces and protocols (e.g. NetFlow, sFlow, SPAN, RSPAN, CLI, LACP, 802.1ag).”

## OpenFlow and OVSDB
Under cloud virtual environment, VMs come and goes dynamically and the network configuration dynamically changes as well. Open vSwitch can monitoring and adapt to the network environment change with remote control by OVSDB and OpenFlow. OVSDB is used to flow-based program and OVSDB is used for switch configuration. 

![](https://www.sdxcentral.com/wp-content/uploads/2014/09/ovsdb-diagram-sdn-openflow.jpg)

OpenFlow can manipulate the traffic packets (changing head field, encapsulate,..) according to field bit matching rules. With OpenFlow SDN (software-defined network) controller instruct the Open vSwitch on forwarding flow-based traffic.

While OVSDB is on the hand, a tool to configure vSwitches, for example, turn on/off ports. It can use simple python script for configuration.

## Others
However, to support the newly released protocol, OVS source has to be modified and redistributed across the network. This kind of work is tedious and needs great effort, so OVS leverage the P4[3] to reconfigure the protocol and fields at runtime without restart/recompile the OVS. Following is the architecture of OVS+P4[4].
![](https://p4.org/assets/ovs-plus-p4.png)

OVS's visibility from layer2-lyaer4  enables the power of the edge through software. For example,
congestion control of Datacenter network through the edge
the traditional TCP stack is not suitable for the DataCenter network, and it would be tedious to modify the VM's TCP implantation. OVS provides the power to manipulate the TCP stack through OVS to adapt DataCenter network.


## reference
1. http://www.openvswitch.org/
2. https://github.com/openvswitch/ovs
3. https://P4.org
4. https://p4.org/p4/p4-and-open-vswitch.html