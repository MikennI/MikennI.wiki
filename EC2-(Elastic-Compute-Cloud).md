![image](https://github.com/MikennI/MikennI/assets/136499741/380da4f5-7fd4-490b-bd2d-9571c32e9616)

## EC2

EC2 is an IAAS (Infrastructure as a Service) module offered by AWS. 
It is also a private services that uses VPC networking and is AZ resilient. AZ resilient meaning that if an instance of EC2 fails in on AZ, it will be available in other AZ's.

EC2 has **2 **types of EC2 storage. Local on Host storage or Elastic Block store.
EC2 has an instance lifecycle where it can either be running - stopped - or terminated. In an instance of EC2, it is composed of four components namely: cpu, storage, disk, and networking.

When an instance is running, you are charged for all 4 compositions.
When an instance is stopped, you are only charged for **storage**.
The only way to not incur a charge is to **terminate **the instance.


***

Spot Instances

**Spot Instances** is a way that a user can reduce they're EC2 on demand cost. Spot instances are leftover spaces from excess demand that Amazon offers at a heavily discounted price to offset idle infrastructure loss.

When to use:

* Stateful applications such as email and banking apps. A stateful application is one that saves your last data point before exit. 
* Big Data programs 
* Machine Learning

Caveats:

* AWS can **pull the plug **on spot instances if on demand users require that space. AWS offers a 2 minute warning which many not be sufficient time for users to make proper adjustments.
* If a spot instance is launched as a group in an AZ and these constraints can't be accommodated - the whole instance is terminated as a group. 

Spot instance pricing can be checked via the Spot instances tab
![image](https://github.com/MikennI/MikennI/assets/136499741/b0a1bf12-d331-4dd7-b1a3-24a089c54fce)
