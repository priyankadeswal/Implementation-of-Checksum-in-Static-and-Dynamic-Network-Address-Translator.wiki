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

###Week 3 (September 6 - October 12, 2016)

- Read about various hooks available in Netfilter. 
  - Those are NF_IP_PRE_ROUTING, NF_IP_FORWARD, NF_IP_POST_ROUTING, NF_IP_LOCAL_IN, NF_IP_LOCAL_OUT.
- We will be implementing checksum in NF_IP_PRE_ROUTING and NF_IP_POST_ROUTING.
  - In NF_IP_PRE_ROUTING the destination public IP is been replaced by destination private IP.
  - In NF_IP_POST_ROUTING the source private IP is been replaced by source public IP.
- Tried understanding the examples ipv4-nat.cc and ipv4-l3-protocol.cc
  - Read the functions DoNatPreRouting and DoNatPostRouting.  