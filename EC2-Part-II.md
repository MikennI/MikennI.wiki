## EC2 Part II

### Placement Groups

A placement group is the way AWS optimizes how instance data is placed to meet the users needs. 

Based on the goal, there are 3 varieties of placement strategies:

* Cluster - Instances are packed tightly in an availability zone. This allows for quicker node to node communication and is suited for high intensity workloads.

* Partition - Similar to Hadoop, partition spreads data across multiple blocks and computers and breaks down each node to be analyzed and stored. 

* Spread - Distinctly places instances across different types of hardware to minimize group failures.