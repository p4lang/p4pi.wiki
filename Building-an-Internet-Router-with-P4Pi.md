# Getting Started

1. To learn more about how to run P4 and P4Runtime please follow the [P4 tutorials](https://github.com/p4lang/tutorials).

2. To install and configure P4Pi please follow the step-by-step instructions on the [Getting Started](https://github.com/p4lang/p4pi/wiki/Getting-Started) page.

3. The [PWOSPF](https://github.com/p4lang/p4pi/wiki/PWOSPF) page contains a detailed description of the routing protocol.

# Overview

Like previous versions of the Build an Internet Router project, the P4Pi-based version is designed as a semester-long project.
Students are required to design the data plane in P4, and the control plane in Python, including support for [PWOSPF](https://github.com/p4lang/p4pi/wiki/PWOSPF). The students' projects must pass interoperability tests, which involves connecting the routers designed by different teams. The students receive starter code with a minimal P4 program for the data plane, and a minimal Python program for the control plane.

<details>
<summary>P4 Stater Code</summary>
<p>

```p4
/* -*- P4_16 -*- */
#include <core.p4>
#include <v1model.p4>

typedef bit<9>  port_t;
typedef bit<48> macAddr_t;
typedef bit<32> ip4Addr_t;
typedef bit<128> ip6Addr_t;
typedef bit<16> mcastGrp_t;

const macAddr_t BROADCAST_ADDR  = 0xffffffffffff;
const mcastGrp_t BROADCAST_MGID = 0x0001;

const ip4Addr_t ALLSPFROUTERS_ADDR = 0xe0000005;

const port_t CPU_PORT           = 0x1;

const bit<16> ARP_OP_REQ        = 0x0001;
const bit<16> ARP_OP_REPLY      = 0x0002;

const bit<16> TYPE_IPV4         = 0x0800;
const bit<16> TYPE_IPV6         = 0x86dd;
const bit<16> TYPE_ARP          = 0x0806;
const bit<16> TYPE_CPU_METADATA = 0x080a;

// standard Ethernet header
header ethernet_t {
    macAddr_t dstAddr;
    macAddr_t srcAddr;
    bit<16>   etherType;
}

//Header for information sent to the CPU
header cpu_metadata_t {
 // TODO: Construct the header with the information to send to the CPU
 // This header should be added to all packets sent to the control plane
}

// TODO: define all other headers required by the router.

struct headers {
    ethernet_t        ethernet;
    cpu_metadata_t    cpu_metadata;
    // TODO: add all other supported headers
}

struct metadata { }

parser MyParser(packet_in packet,
                out headers hdr,
                inout metadata meta,
                inout standard_metadata_t standard_metadata) {
    state start {
        transition parse_ethernet;
    }

    state parse_ethernet {
        packet.extract(hdr.ethernet);
        // TODO: Parse all the headers supported by the project
        transition accept;
        }
    }
}

control MyVerifyChecksum(inout headers hdr, inout metadata meta) {
    apply {
         // TODO: verify checksum 
    }
}

control MyIngress(inout headers hdr,
                  inout metadata meta,
                  inout standard_metadata_t standard_metadata) {

    action set_egr(port_t port) {
        standard_metadata.egress_spec = port;
    }
    
   action drop() {
        mark_to_drop(standard_metadata);
    }

   action send_to_cpu() {
      // TODO: What should you do here?
    }

    // TODO: Add all tables and actions

    apply {
        // TODO: Add your control flow
        // The following is a dummy code that will return the packet "as is" to the source
        standard_metadata.egress_spec = standard_metadata.ingress_port
    }
}

control MyEgress(inout headers hdr,
                 inout metadata meta,
                 inout standard_metadata_t standard_metadata) {
    apply { }
}

control MyComputeChecksum(inout headers  hdr, inout metadata meta) {
    apply {
       // TODO: Update checksum 
    }
}

control MyDeparser(packet_out packet, in headers hdr) {
    apply {
        packet.emit(hdr.ethernet);
       //TODO: Add all other headers
    }
}

V1Switch(MyParser(), MyVerifyChecksum(), MyIngress(), MyEgress(), MyComputeChecksum(), MyDeparser()) main;
```

</p>
</details>

<details>
<summary>Python Starter Code</summary>
<p>

```python
from select import select
from scapy.all import conf, ETH_P_ALL, MTU, plist, Packet, Ether, IP, ARP
from scapy.packet import Packet, bind_layers
from threading import Thread


ARP_OP_REPLY = 0x0002
ARP_OP_REQ = 0x0001
ARP_TIMEOUT = 30
HELLO_TYPE = 0x01
HELLO_TYPE = 0x01
ICMP_ECHO_REPLY_CODE = 0x00
ICMP_ECHO_REPLY_TYPE = 0x00
ICMP_HOST_UNREACHABLE_CODE = 0x01
ICMP_HOST_UNREACHABLE_TYPE = 0x03
ICMP_PROT_NUM = 0x01
LSU_TYPE = 0x04
OSPF_PROT_NUM = 0x59
OSPF_PROT_NUM = 0x59
PWOSPF_HELLO_DEST = '224.0.0.5'
TYPE_CPU_METADATA = 0x080a


def sniff(store=False, prn=None, lfilter=None, stop_event=None, refresh=.1, *args, **kwargs):
    s = conf.L2listen(type=ETH_P_ALL, *args, **kwargs)
    lst = []
    try:
        while True:
            if stop_event and stop_event.is_set():
                break
            sel = select([s], [], [], refresh)
            if s in sel[0]:
                p = s.recv(MTU)
                if p is None:
                    break
                if lfilter and not lfilter(p):
                    continue
                if store:
                    lst.append(p)
                if prn:
                    r = prn(p)
                    if r is not None:
                        print(r)
    except KeyboardInterrupt:
        pass
    finally:
        s.close()
    return plist.PacketList(lst, "Sniffed")


class Interface():
    def __init__(self, addr, mask, helloint, port):
        # TODO: Handle neighbors


class ARPManager(Thread):
    def __init__(self, cntrl):
        super(ARPManager, self).__init__()
        self.cntrl = cntrl

    def run(self):
        # TODO: Handle ARP packets
        pass


class HelloManager(Thread):
    def __init__(self, cntrl, intf):
        super(HelloManager, self).__init__()
        self.cntrl = cntrl
        self.intf = intf

    def run(self):
        # TODO: Handle Hello packets
        pass


class LSUManager(Thread):
    def __init__(self, cntrl, lsuint):
        super(LSUManager, self).__init__()
        self.lsuint = lsuint
        self.cntrl = cntrl

    def run(self):
        # TODO: Handle LSU packets


class RouterController(Thread):
    def __init__(self, sw, routerID, MAC, areaID, intfs, lsuint=2, start_wait=0.3):
        # TODO: Create a PWOSPF Controller
        super(RouterController, self).__init__()
        pass


class CPUMetadata(Packet):
    name = "CPUMetadata"
    fields_desc = [
        # TODO: Create CPUMetadata packet fields
    ]


class PWOSPF(Packet):
    name = "PWOSPF"
    fields_desc = [
        # TODO: Create PWOSPF packet fields
    ]


class Hello(Packet):
    name = "Hello"
    fields_desc = [
        # TODO: Create Hello packet fields
    ]


class LSUad(Packet):
    name = "LSUad"
    fields_desc = [
        # TODO: Create LSUad packet fields
    ]


class LSU(Packet):
    name = "LSU"
    fields_desc = [
        # TODO: Create LSU packet fields
    ]

bind_layers(Ether, CPUMetadata, type=TYPE_CPU_METADATA)
bind_layers(CPUMetadata, IP, origEtherType=0x0800)
bind_layers(CPUMetadata, ARP, origEtherType=0x0806)
bind_layers(IP, PWOSPF, proto=OSPF_PROT_NUM)
bind_layers(PWOSPF, Hello, type=HELLO_TYPE)
bind_layers(PWOSPF, LSU, type=LSU_TYPE)
```

</p>
</details>  



# Interoperability

Students can test their router in two modes: standalone or connected to a group of routers. In standalone mode, the router is connected to one or more laptops. In this mode, it is possible to test that a range of functions are acting correctly, including ARP, ICMP (e.g., using ping), and IPv4/IPv6. In addition, the following method may be used to test a router. First, create virtual Ethernet (veth) interface pairs, moving one end of each pair to another network namespace. Then, attach the interface that is visible in the root namespace to the switch and send traffic to it. Moreover, one can test that entries are added and deleted from the routing table using the P4Runtime Shell. Finally, a basic performance test can be done by running iperf between two laptops with P4Pi in the middle. By comparing the throughput using a direct connection or with P4Pi in the middle, it is possible to assess the limitations of the implementation.

To perform tests with multiple P4Pi devices, one can construct a network topology such as the one illustrated in the figure below using the 1GbE RJ-45 (Ethernet) port and USB-to-Ethernet adaptors. Each Ethernet interface is configured with a static IP address. Note that the same setup can be first developed and tested on Mininet, using the same compiler, target, P4 code, and control plane.

<p align="center">
<img width="600" alt="An example topology used to test the operation of multiple P4Pi Routers" src="https://user-images.githubusercontent.com/9142901/144825316-736f848f-f478-4c30-b28c-2fb5740aefb7.png">
</p>

The content of this page is based on the courses [CPSC 435/535 Building an Internet Router](https://yale-build-a-router.github.io/) at Yale and [CS344 Build an Internet Router](https://cs344-stanford.github.io/) at Stanford.