[!]**To run this example, you need to prepare 3 Raspberry Pis**
===============================================================


# Introduction

In this exercise, you will develop a P4 program that implements basic forwarding for IPv4. With IPv4 forwarding, the switch must perform the following actions for every packet: 
1. Update the source and destination MAC addresses.
2. Decrement the time-to-live (TTL) in the IP header.
3. Forward the packet out the appropriate port.

Your switch will have a single table, which the control plane will populate with static rules. Each rule will map an IP address to the MAC address and output port for the next hop. The repository contains a skeleton P4 program, basic.p4, which initially drops all packets. It also contains key pieces of logic replaced by TODO comments. Your assignment is to extend this skeleton program to properly forward IPv4 packets, replacing each TODO with logic implementing the missing piece. We have already defined the control plane rules, so you only need to implement the data plane logic of your P4 program. TheP4 program will be written for the v1model architecture implemented on P4.org’s Bmv2 software switch.

## Setup
[!]**The evaluation of this project requires 3 Raspberry Pis.**. Please work in groups to test this assignment if you do not have enough Pis.

The roles of the devices:
* Raspberry Pi #0 –host 1
* Raspberry Pi #1 –switch
* Raspberry Pi #2 –host 2

## Implementation
Implement the switch based on the skeleton program l2switch.p4.Replace all TODO comments with your code. Make sure to implement parser, deparser, match-action control logic etc.Make sure to implement the following functionalities:
1. Update the source and destination MAC addresses.
2. Decrement the TTLin the IP header.
3. Set the appropriate output port.

The following figure shows the configuration using 3 connected Raspberry Pis:


The following is an example of an expected configuration. MAC addresses will be different. IP addresses may be different. Importantly, each subnet needs to use the same sub-domain (e.g., 169.254.21.0/16):

ETH0: IP address: 169.254.21.222, MAC address e.g.e4:5f:01:8c:7e:52

ETH2: IP address: 169.254.18.165, MAC address e.g.e4:5f:01:8d:d2:a6

USB1A: IP address: 169.254.21.220, MAC address e.g.0c:37:96:5f:8a:20

USB1B: IP address: 169.254.18.164, MAC address e.g.0c:37:96:5f:8a:0e