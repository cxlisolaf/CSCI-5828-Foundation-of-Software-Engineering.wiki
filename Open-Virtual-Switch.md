# Introduce to Open Virtual Switch

Xiaolan Cai

## introduction
The virtual environment plays a critical role in the success cloud computing and data centers. Clients can port their applications on the servers flexibly by dynamically adjusting the number of VMs(Virtual Machines) according to the demand. Although the Linux bridge can be used as traffic connections between VMs inside the hosts and outside world, it is not adapted to the multi-server VMs deployment. 

Open vSwitch is a software Defined based method to virtualize network layer on hypervisors, thus provides the network connection for VMs on one/multiple hosters. From the "/www.openvswitch.org": "Open vSwitch is a production quality, multilayer virtual switch licensed under the open source Apache 2.0 license. It is designed to enable massive network automation through programmatic extension, while still supporting standard management interfaces and protocols (e.g. NetFlow, sFlow, SPAN, RSPAN, CLI, LACP, 802.1ag).”

![](https://p4.org/assets/ovs-plus-p4.png)

## power the edge
congestion control of Datacenter network through the edge
the traditional TCP stack is not suitable for the DataCenter network, and it would be tedious to modify the VM's TCP implantation. OVS provides the power to manipulate the TCP stack to adapt DataCenter network.
//load balance?

## Characters:
Under cloud virtual environment, VMs come and goes dynamically and the network configuration dynamically changes as well. Open vSwitch can monitoring and adapt to the network environment change with remote control by OVSDB and OpenFlow. OVSDB is used to flow-based program and OVSDB is used for switch configuration.

![](https://en.wikipedia.org/wiki/File:Distributed_Open_vSwitch_instance.svg)

OVS enables the power on the edge through software


distributed ： add a vCenter server to make the configuration more centralized.

## reference
1. http://www.openvswitch.org/
2. https://github.com/openvswitch/ovs