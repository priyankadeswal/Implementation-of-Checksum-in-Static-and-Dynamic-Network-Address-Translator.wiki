#This is a wiki for Assignment #FP5 in CS822

##Weekly Progress

###Week 1 (September 15 - 21, 2016)

- Created github account and learnt to set up github repository.
- Consulted the course instructor to get started with the project.
- Collected the code implemented by our seniors.
- Installed, initialised and configured git in the local machines.
- Updated the local repository with ns-3 source code.
- Synchronised the remote github repository with the local repository.

###Week 2 (September 22 - 28, 2016)

- Manually ported the code implemented by seniors in ns-3.24.1.
- Ran the NAT examples created by the seniors.
- Started reading the codes of the examples first.cc and second.cc.

###Week 3 (September 29 - October 5, 2016)

- Completed understanding first.cc and second.cc following the nsnam tutorial.
- Read the wiki page on GSOC NAT.
- Understood the code of examples for Static NAT and Dynamic NAT.
- Demonstration of Static NAT in the example: 
  - One of the nodes is configured as NAT node using Ipv4NatHelperClass and the NAT interfaces are defined.
  - Rules are added to the NAT table for mapping the private IP address to the public IP address of the node in the private realm.
  - NAT is configured to drop all the packets which do not match the rules configured in the table.
- Demonstration of Dynamic NAT in the example:
  - Once a node is configured as NAT node using Ipv4NatHelperClass and the NAT interfaces are defined, a pool of IP addresses and port range are defined.
  - Dynamic rules are added which specify the private IP addresses to be mapped to the pool of public IP addresses and ports. 

### Week 4 (October 6 - 12, 2016)

- Read about various hooks available in Netfilter. 
  - Those are NF_IP_PRE_ROUTING, NF_IP_FORWARD, NF_IP_POST_ROUTING, NF_IP_LOCAL_IN, NF_IP_LOCAL_OUT.
- We will be implementing checksum in NF_IP_PRE_ROUTING and NF_IP_POST_ROUTING.
  - In NF_IP_PRE_ROUTING the destination public IP is been replaced by destination private IP.
  - In NF_IP_POST_ROUTING the source private IP is been replaced by source public IP.
- Tried understanding the examples ipv4-nat.cc and ipv4-l3-protocol.cc
  - Read the functions DoNatPreRouting and DoNatPostRouting.  

### Week 5 (October 13 - 19, 2016)

- In ipv4-header.cc the attribute m_checksum is calculated using the CalculateIpChecksum() in buffer.cc.This calculates the checksum as the one's compliment of the sum of 16-bit blocks of the header.
- m_goodChecksum indicates whether the checksum is correct and it is set in the Deserealize() method of ipv4-header, which is called whenever header is removed. 
- When the nat node modifies the header with the changed source/destination address, it calls the packet's AddHeader() method. This calls the Serialize() method of the header which would calculate the checksum if checksum is enabled. We tried to enable the checksum and see whether it is calculated correctly.
- Installed wireshark to check the fields of the header.
- Enabled checksum in static-nat example and generated .pcap file.
  - After running static-nat example we noticed that packets were getting dropped due to BAD_CHECKSUM.
  - We enabled logging and could see that packets were getting dropped before the address was modified in the header.
  - We are currently trying to figure out the reason behind packets getting dropped before modification itself.

### Week 6 (October 20 - 26, 2016)

- Resolved the issue of packets getting dropped before the header modification.
- Enabled checksum for IpHeader and UdpHeader whenever they were modified in DoNatPreRouting() and DoNatPostRouting().
- Verified using wireshark that the checksum is modified and was calculated correctly by running the examples and generating pcap files.
- Pushed the code to the github repository for review.

### Week 7 (October 27 - November 2, 2016)

- Implemented TCP example for NAT.
- Enabled checksum for TCP Header but identified that the SYN packets are getting dropped.
- Observed that the packet dropping is in the receive method of ipv4-l3-protocol.cc due to bad IP checksum.
- Trying to identify the methods which are called before this, which may be resetting the header while adding and removing the header.


### Week 8 (October 3 - November 9, 2016)

- Identified the methods which were involved in removing and adding header from the file ipv4-netfilter.cc.
- Enabled checksum while calling the RemoveHeader() and AddHeader() and we found that packets were reaching the destination correctly.
- Verified using wireshark that the checksums were changing after the application of NAT and were correct.

### Week 9 (October 10 - November 16, 2016)

- Optimized the code by removing redundant code.
- Pushed the code in github.
- Successfully completed our project.

## Summary

Successfully completed the implementation of checksum in Static and Dynamic NAT in ns-3.

### List of files modified:

- `src/internet/model/ipv4.h`
- `src/internet/helper/internet-stack-helper.cc`
- `src/internet/model/ipv4-l3-protocol.h`
- `src/internet/model/ipv4-l3-protocol.cc`
- `src/internet/wscript`

### List of files newly added:

- `src/internet/model/icmpv4-conntrack-l4-protocol.cc`
- `src/internet/model/icmpv4-conntrack-l4-protocol.h`
- `src/internet/model/ip-conntrack-info.cc`
- `src/internet/model/ip-conntrack-info.h`
- `src/internet/model/ipv4-conntrack-l3-protocol.cc`
- `src/internet/model/ipv4-conntrack-l3-protocol.h`
- `src/internet/model/ipv4-netfilter.cc`
- `src/internet/model/ipv4-netfilter.h`
- `src/internet/model/ipv4-netfilter-hook.cc`
- `src/internet/model/ipv4-netfilter-hook.h`
- `src/internet/model/netfilter-callback-chain.cc`
- `src/internet/model/netfilter-callback-chain.h`
- `src/internet/model/netfilter-conntrack-l3-ipv4.h`
- `src/internet/model/netfilter-conntrack-l3-protocol.h`
- `src/internet/model/netfilter-conntrack-l4-protocol.h`
- `src/internet/model/netfilter-conntrack-tuple.cc`
- `src/internet/model/netfilter-conntrack-tuple.h`
- `src/internet/model/netfilter-tuple-hash.h`
- `src/internet/model/tcp-conntrack-l4-protocol.cc`
- `src/internet/model/tcp-conntrack-l4-protocol.h`
- `src/internet/model/udp-conntrack-l4-protocol.cc`
- `src/internet/model/udp-conntrack-l4-protocol.h`
- `src/internet/model/ipv4-nat.h`
- `src/internet/model/ipv4-nat.cc`
- `src/internet/helper/ipv4-nat-helper.h`
- `src/internet/helper/ipv4-nat-helper.cc`
- `src/internet/model/sgi-hashmap.h`