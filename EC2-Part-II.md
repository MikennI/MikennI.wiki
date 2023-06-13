## EC2 Part II

### Placement Groups

A placement group is the way AWS optimizes how instance data is placed to meet the users needs. 

Based on the goal, there are 3 varieties of placement strategies:

* Cluster - Instances are packed tightly in an availability zone. This allows for quicker node to node communication and is suited for high intensity workloads.

* Partition - Similar to Hadoop, partition spreads data across multiple blocks and computers and breaks down each node to be analyzed and stored. 

* Spread - Distinctly places instances across different types of hardware to minimize group failures.

### ENI

An ENI is a virtual network card that is attached to an EC2 instance. By default eth0 is by default attached to all new EC2 instances. However more ENI's can be attached to an instance as long as it is in the same availability zone. 

ENI's can have the following characteristics:

*     A primary private IPv4 address
*     One or more secondary private IPv4 addresses
*     One Elastic IP Address (IPv4) per private IPV4 address
*     One public IPv4 address
*     One or more IPv6 addresses
*     One or more security groups
*     A MAC address
*     A source/destination check flag

*You can not detach the default ENI from an instance of EC2.*