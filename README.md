
# SRv6 on SRLinux

This lab shows the simple exercise of shift and forward behavior of SRv6 on SRLinux. With SRv6 uSIDs, packets can be steered easily. when a node that sees its own uSID as active removes it from the IPv6 destination address and shifts the remaining uSID left. Rest it forwards the packet on a normal IPv6 route.

Author: [Mohammad Zaman](www.linkedin.com/in/mohammad-f-zaman)

![](topology.png)

**Follow uSID path**

| Node                    | Action          | Outer IPv6 destination   |
|-------------------------|-----------------|--------------------------|
| source-host00           | Sends           | `fc00:0:20:10:21:d001::` |
| p0-leaf00 (uSID `20`)   | Shift + forward | `fc00:0:10:21:d001::`    |
| p0-spine00 (uSID `10`)  | Shift + forward | `fc00:0:21:d001::`       |
| p0-leaf01 (uSID `21`)   | Shift + forward | `fc00:0:d001::`          |
| dest-host01 (`d001`)    | Decapsulates    | Outer header removed     |


**Getting Started**

Deploy the lab using containerlab using the below command, associated node configs are already provided and will be loaded to nodes.

```
containerlab deploy -t srl-srv6-topology.clab.yml
```

**Source Host**

The below snippet generates 5 UDP packets over an SRv6 network using micro-SIDs (uSID) with the following details:

1. Source Address: 2001:db8:cccc::2
2. Destination Address: fc00:0:20:10:21:d001::
3. Source UDP port: 5000
4. Destination UDP port: 4791
5. Inner IPv6: 2001:db8:cccc::2 to 2001:db8:cccc:1::2


**Source Host**

Login to the source host and generate the packets using the snippet below. You will observe the shift in the outer IPv6 header at every hop. Observe the Destination IP Address field keep changing.

*Note:* While generating packets, observe the outer IPv6 header shift at each hop so open multiple terminals for leafs, spine with `traffic-monitor` command-utility and dest-node with `tcpdump` to see the changes. Sample commands given below in respective sections.


```
ping -6 -c1 2001:db8:cccc::1             # this will resolve leaf00's MAC
python3 - <<'EOF'
from scapy.all import *
import subprocess, re
out = subprocess.check_output(["ip","-6","neigh","show","2001:db8:cccc::1","dev","eth1"], text=True)
mac = re.search(r"lladdr (\S+)", out).group(1)
p = (Ether(dst=mac)
     / IPv6(src="2001:db8:cccc::2", dst="fc00:0:20:10:21:d001::", hlim=64)     
     / IPv6(src="2001:db8:cccc::2", dst="2001:db8:cccc:1::2")
     / UDP(sport=5000, dport=4791) / Raw(b"x"*64))
sendp(p, iface="eth1", count=5)
EOF
```


**Leaf00 (First Hop Leaf)**

**Config uSID at Leaf00**

```
A:admin@p0-leaf00# info system srv6
    micro-segment {
        block-length 32
        sid-length 16
        block blk-p0 {
            prefix {
                ip-prefix fc00::/32
            }
        }
    }
    locator loc {
        micro-segment {
            block blk-p0
            un {
                srh-mode psp-usp-usd
                value 32
            }
        }
    }
```

The 32 is the uSID value configured at Leaf00.

```
A:admin@p0-leaf00# show system srv6 micro-segment-locator local-sids
============================================================================================================================================================================================================================================================
SRv6 un SIDS
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+---------------------------------------------------------------------------+
| Locator Name                       Function     SID                       |
|                                    Value                                  |
+===========================================================================+
| loc                                32           fc00:0:20::               |
+---------------------------------------------------------------------------+
No. of un sids: 1
```

Check the Outer IPv6 uSID Header, These captures are taken at the ingress.

```
A:admin@p0-leaf00# tools system traffic-monitor destination-address fc00:0::/32
Capturing on 'monit'
1	0.000000000	ethernet-1/2.0	00:00:00:00:00:00	1a:69:00:ff:00:02	2001:db8:cccc::2	2001:db8:cccc:1::2	RRoCE	214	Unknown OpCode QP=0x787878
2	0.000935351	ethernet-1/2.0	00:00:00:00:00:00	1a:69:00:ff:00:02	2001:db8:cccc::2	2001:db8:cccc:1::2	RRoCE	214	Unknown OpCode QP=0x787878
3	0.002870709	ethernet-1/2.0	00:00:00:00:00:00	1a:69:00:ff:00:02	2001:db8:cccc::2	2001:db8:cccc:1::2	RRoCE	214	Unknown OpCode QP=0x787878
4	0.003901856	ethernet-1/2.0	00:00:00:00:00:00	1a:69:00:ff:00:02	2001:db8:cccc::2	2001:db8:cccc:1::2	RRoCE	214	Unknown OpCode QP=0x787878
5	0.004876098	ethernet-1/2.0	00:00:00:00:00:00	1a:69:00:ff:00:02	2001:db8:cccc::2	2001:db8:cccc:1::2	RRoCE	214	Unknown OpCode QP=0x787878
```

**Detailed view at SRLinux Leaf**

Nokia SRLinux has built-in traffic monitoring tools.

```
A:admin@p0-leaf00# tools system traffic-monitor verbose destination-address fc00:0::/32

Capturing on 'monit'
Frame 1: 214 bytes on wire (1712 bits), 214 bytes captured (1712 bits) on interface monit, id 0
    Section number: 1
    Interface id: 0 (monit)
        Interface name: monit
    Encapsulation type: Ethernet (1)
    Arrival Time: Dec 26, 2026 19:43:31.147172058 UTC
    UTC Arrival Time: Dec 26, 2026 19:43:31.147172058 UTC
    Epoch Arrival Time: 1798314211.147172058
    [Time shift for this packet: 0.000000000 seconds]
    [Time delta from previous captured frame: 0.000000000 seconds]
    [Time delta from previous displayed frame: 0.000000000 seconds]
    [Time since reference or first frame: 0.000000000 seconds]
    Frame Number: 1
    Frame Length: 214 bytes (1712 bits)
    Capture Length: 214 bytes (1712 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    [Protocols in frame: eth:srlinux:eth:ethertype:ipv6:ipv6:udp:infiniband]
Srlinux Packet
    Ingress Port: ethernet-1/2.0
    Padding: 000000
Ethernet II, Src: aa:c1:ab:e4:a4:d3, Dst: 1a:a7:01:ff:00:02
    Destination: 1a:a7:01:ff:00:02
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: aa:c1:ab:e4:a4:d3
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv6 (0x86dd)
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: fc00:0:20:10:21:d001::
    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 112
    Next Header: IPv6 (41)
    Hop Limit: 64
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: fc00:0:20:10:21:d001::
        [Address Space: Unique Local Unicast]
        [Special-Purpose Allocation: Unique-Local]
            [Source: True]
            [Destination: True]
            [Forwardable: True]
            [Reserved-by-Protocol: False]
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: 2001:db8:cccc:1::2
    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 72
    Next Header: UDP (17)
    Hop Limit: 64
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: 2001:db8:cccc:1::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    [Stream index: 1]
User Datagram Protocol, Src Port: 5000, Dst Port: 4791
    Source Port: 5000
    Destination Port: 4791
    Length: 72
    Checksum: 0xd4ff [unverified]
    [Checksum Status: Unverified]
    [Stream index: 0]
    [Stream Packet Number: 1]
    [Timestamps]
        [Time since first frame: 0.000000000 seconds]
        [Time since previous frame: 0.000000000 seconds]
    UDP payload (64 bytes)
InfiniBand
    Base Transport Header
        Opcode: Unknown (120)
        0... .... = Solicited Event: False
        .1.. .... = MigReq: True
        ..11 .... = Pad Count: 3
        .... 1000 = Header Version: 8
        Partition Key: 30840
        Reserved: 78
        Destination Queue Pair: 0x787878
        0... .... = Acknowledge Request: False
        .111 1000 = Reserved (7 bits): 120
        Packet Sequence Number: 7895160
    Vendor Specific or Unknown Header Sequence
        Unknown/Vendor Specific Data: 78787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878
```


**Spine00**

The previous leaf00 has shifted its own matching SID and forwaded the packet to spine, so we will not see uSID-20 in the carrier. Spine's own SID `10` will be the upper most which will be forarded to next node.

```
A:admin@p0-spine00# show system srv6 micro-segment-locator local-sids
============================================================================================================================================================================================================================================================
SRv6 un SIDS
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+---------------------------------------------------------------------------+
| Locator Name                       Function     SID                       |
|                                    Value                                  |
+===========================================================================+
| loc                                16           fc00:0:10::               |
+---------------------------------------------------------------------------+
```


**Detailed**

```
Frame 1: 214 bytes on wire (1712 bits), 214 bytes captured (1712 bits) on interface monit, id 0
    Section number: 1
    Interface id: 0 (monit)
        Interface name: monit
    Encapsulation type: Ethernet (1)
    Arrival Time: Dec  2, 2026 03:43:04.310128932 UTC
    UTC Arrival Time: Dec  2, 2026 03:43:04.310128932 UTC
    Epoch Arrival Time: 1796182984.310128932
    [Time shift for this packet: 0.000000000 seconds]
    [Time delta from previous captured frame: 0.000000000 seconds]
    [Time delta from previous displayed frame: 0.000000000 seconds]
    [Time since reference or first frame: 0.000000000 seconds]
    Frame Number: 1
    Frame Length: 214 bytes (1712 bits)
    Capture Length: 214 bytes (1712 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    [Protocols in frame: eth:srlinux:eth:ethertype:ipv6:ipv6:udp:infiniband]
Srlinux Packet
    Ingress Port: ethernet-1/1.0
    Padding: 000000
Ethernet II, Src: 1a:69:00:ff:00:01, Dst: 1a:b8:02:ff:00:01
    Destination: 1a:b8:02:ff:00:01
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: 1a:69:00:ff:00:01
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv6 (0x86dd)
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: **fc00:0:10:21:d001::**
    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 112
    Next Header: IPv6 (41)
    Hop Limit: 63
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: **fc00:0:10:21:d001::**
        [Address Space: Unique Local Unicast]
        [Special-Purpose Allocation: Unique-Local]
            [Source: True]
            [Destination: True]
            [Forwardable: True]
            [Reserved-by-Protocol: False]
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: 2001:db8:cccc:1::2
    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 72
    Next Header: UDP (17)
    Hop Limit: 64
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: 2001:db8:cccc:1::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    [Stream index: 1]
User Datagram Protocol, Src Port: 5000, Dst Port: 4791
    Source Port: 5000
    Destination Port: 4791
    Length: 72
    Checksum: 0xd4ff [unverified]
    [Checksum Status: Unverified]
    [Stream index: 0]
    [Stream Packet Number: 1]
    [Timestamps]
        [Time since first frame: 0.000000000 seconds]
        [Time since previous frame: 0.000000000 seconds]
    UDP payload (64 bytes)
InfiniBand
    Base Transport Header
        Opcode: Unknown (120)
        0... .... = Solicited Event: False
        .1.. .... = MigReq: True
        ..11 .... = Pad Count: 3
        .... 1000 = Header Version: 8
        Partition Key: 30840
        Reserved: 78
        Destination Queue Pair: 0x787878
        0... .... = Acknowledge Request: False
        .111 1000 = Reserved (7 bits): 120
        Packet Sequence Number: 7895160
    Vendor Specific or Unknown Header Sequence
        Unknown/Vendor Specific Data: 78787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878
```


**Leaf-RX**

The spine before forwarded the packet to Rx-Leaf, it has shifted its own uSID `10`. The Rx-Leaf does the same when it forwards to packet to end-host for END.DT6 functions which will be done by linux end host in this example. You can also poerform DT6 at SRlinux also.

```
A:admin@p0-leaf01# show system srv6 micro-segment-locator local-sids table
============================================================================================================================================================================================================================================================
SRv6 un SIDS
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+---------------------------------------------------------------------------+
| Locator Name                       Function     SID                       |
|                                    Value                                  |
+===========================================================================+
| loc                                33           fc00:0:21::               |
+---------------------------------------------------------------------------+
```


```
Frame 1: 214 bytes on wire (1712 bits), 214 bytes captured (1712 bits) on interface monit, id 0
    Section number: 1
    Interface id: 0 (monit)
        Interface name: monit
    Encapsulation type: Ethernet (1)
    Arrival Time: Dec  2, 2026 03:43:04.310113537 UTC
    UTC Arrival Time: Dec  2, 2026 03:43:04.310113537 UTC
    Epoch Arrival Time: 1796182984.310113537
    [Time shift for this packet: 0.000000000 seconds]
    [Time delta from previous captured frame: 0.000000000 seconds]
    [Time delta from previous displayed frame: 0.000000000 seconds]
    [Time since reference or first frame: 0.000000000 seconds]
    Frame Number: 1
    Frame Length: 214 bytes (1712 bits)
    Capture Length: 214 bytes (1712 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    [Protocols in frame: eth:srlinux:eth:ethertype:ipv6:ipv6:udp:infiniband]
Srlinux Packet
    Ingress Port: ethernet-1/1.0
    Padding: 000000
Ethernet II, Src: 1a:b8:02:ff:00:02, Dst: 1a:34:01:ff:00:01
    Destination: 1a:34:01:ff:00:01
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: 1a:b8:02:ff:00:02
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv6 (0x86dd)
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: **fc00:0:21:d001::
**    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 112
    Next Header: IPv6 (41)
    Hop Limit: 62
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: **fc00:0:21:d001::
**        [Address Space: Unique Local Unicast]
        [Special-Purpose Allocation: Unique-Local]
            [Source: True]
            [Destination: True]
            [Forwardable: True]
            [Reserved-by-Protocol: False]
    [Stream index: 0]
Internet Protocol Version 6, Src: 2001:db8:cccc::2, Dst: 2001:db8:cccc:1::2
    0110 .... = Version: 6
    .... 0000 0000 .... .... .... .... .... = Traffic Class: 0x00 (DSCP: CS0, ECN: Not-ECT)
        .... 0000 00.. .... .... .... .... .... = Differentiated Services Codepoint: Default (0)
        .... .... ..00 .... .... .... .... .... = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    .... 0000 0000 0000 0000 0000 = Flow Label: 0x00000
    Payload Length: 72
    Next Header: UDP (17)
    Hop Limit: 64
    Source Address: 2001:db8:cccc::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    Destination Address: 2001:db8:cccc:1::2
        [Address Space: Global Unicast]
        [Special-Purpose Allocation: Documentation]
            [Source: False]
            [Destination: False]
            [Forwardable: False]
            [Globally Reachable: False]
            [Reserved-by-Protocol: False]
    [Stream index: 1]
User Datagram Protocol, Src Port: 5000, Dst Port: 4791
    Source Port: 5000
    Destination Port: 4791
    Length: 72
    Checksum: 0xd4ff [unverified]
    [Checksum Status: Unverified]
    [Stream index: 0]
    [Stream Packet Number: 1]
    [Timestamps]
        [Time since first frame: 0.000000000 seconds]
        [Time since previous frame: 0.000000000 seconds]
    UDP payload (64 bytes)
InfiniBand
    Base Transport Header
        Opcode: Unknown (120)
        0... .... = Solicited Event: False
        .1.. .... = MigReq: True
        ..11 .... = Pad Count: 3
        .... 1000 = Header Version: 8
        Partition Key: 30840
        Reserved: 78
        Destination Queue Pair: 0x787878
        0... .... = Acknowledge Request: False
        .111 1000 = Reserved (7 bits): 120
        Packet Sequence Number: 7895160
    Vendor Specific or Unknown Header Sequence
        Unknown/Vendor Specific Data: 78787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878787878
```

**Receiver Host**

Check the all the uSID have been moved form the outer IPvR header `fc00:0:d001:::`. The d001 will be removed by the end-host because of our configuration.

Since we have captured this at the ingress before the linux kernal, you are able to see this.

```
/tmp/srv6_mrc_build # tcpdump -i eth1 -nn -e -vv -XX 'ip6 proto 41'


tcpdump: listening on eth1, link-type EN10MB (Ethernet), snapshot length 262144 bytes
19:35:18.494426 1a:c8:02:ff:00:02 > aa:c1:ab:af:86:f5, ethertype IPv6 (0x86dd), length 166: (hlim 61, next-header IPv6 (41) payload length: 112) 2001:db8:cccc::2 > fc00:0:d001::: (hlim 64, next-header UDP (17) payload length: 72) 2001:db8:cccc::2.5000 > 2001:db8:cccc:1::2.4791: [udp sum ok] UDP, length 64
        0x0000:  aac1 abaf 86f5 1ac8 02ff 0002 86dd 6000  ..............`.
        0x0010:  0000 0070 293d 2001 0db8 cccc 0000 0000  ...p)=..........
        0x0020:  0000 0000 0002 fc00 0000 d001 0000 0000  ................
        0x0030:  0000 0000 0000 6000 0000 0048 1140 2001  ......`....H.@..
        0x0040:  0db8 cccc 0000 0000 0000 0000 0002 2001  ................
        0x0050:  0db8 cccc 0001 0000 0000 0000 0002 1388  ................
        0x0060:  12b7 0048 d4ff 7878 7878 7878 7878 7878  ...H..xxxxxxxxxx
        0x0070:  7878 7878 7878 7878 7878 7878 7878 7878  xxxxxxxxxxxxxxxx
        0x0080:  7878 7878 7878 7878 7878 7878 7878 7878  xxxxxxxxxxxxxxxx
        0x0090:  7878 7878 7878 7878 7878 7878 7878 7878  xxxxxxxxxxxxxxxx
        0x00a0:  7878 7878 7878                           xxxxxx
```

The end host's linux kernal will decapsulate the `d001` as per out configuration using END.DT6 function

```
/tmp/Rx_host # ip -6 route show table all | grep -E 'seg6|d001'
fc00:0:d001::/48  encap seg6local action End.DT6 table unspec dev eth1 metric 1024 pref medium
```

More details:

1. [Nokia Validated Designs](https://www.nokia.com/ip-networks/validated-designs/)
2. [SRv6 uSID documentation on SRLinux](https://documentation.nokia.com/srlinux/26-10/books/segment-routing/segment_routing_with_ipv6_data_plane_srv6.html#_7220_ixr_with_srv6_at_ai_backend_0)
