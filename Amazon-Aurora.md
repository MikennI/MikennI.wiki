# Amazon Aurora

Amazon Aurora is a relational database on the cloud that is MySQL and PostgreSQL compatible. The biggest difference between Amazon Aurora and RDS is Aurora's increased efficiency, availability, resiliency, and durability. 

Amazon's Aurora consists of some of the following features:

* Replica Auto Scaling
* Custom Endpoints (Allows user to run queries on specific replicas)
![image](https://github.com/MikennI/MikennI/assets/136499741/13b86470-ab08-420a-97d7-74d87ad93dbe)

* Aurora Server less (good for infrequent/unpredictable workloads)
* Aurora Multi Master (Provides continuous write availability nodes for replicas - basically the ability to always update data)
* Global Aurora (provides the ability to have backup replicas spread across different regions such as Virginia, Asia, London etc. ***Typical cross region replicas take less than 1 second***)
*Aurora Machine Learning

