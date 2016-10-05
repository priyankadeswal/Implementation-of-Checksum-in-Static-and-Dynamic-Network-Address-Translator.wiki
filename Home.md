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