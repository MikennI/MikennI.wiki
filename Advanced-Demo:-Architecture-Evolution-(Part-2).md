## Level 3 

In level 3 I installed an RDS instance in various subnets. My reason for doing this was to migrate the database layer to RDS as it scales better and is more available than ec2. I first started this by creating an RDS subnet group. This will allow me to select where I want the RDS instances to be provisioned. 

![image](https://github.com/MikennI/MikennI/assets/136499741/95c3968e-37eb-461e-a394-db317ac761ae)

I add RDS to subnets "db-A", "db-B", and "db-C".

Afterwards I created an RDS instance by creating a new data base with MySQL version 8.0.32. Afterwards I populated authentication fields with information from SSM, selected an instance size/class, configured the VPC security group and more. When I was finished I created my database and waited for it to be provisioned. 

Afterwards I migrated the Wordpress data from MariaDB into RDS by using session manager. Afterwards I populated the environment variables from session manager with the following code:

![image](https://github.com/MikennI/MikennI/assets/136499741/7e034b96-c8cb-43b7-922a-085a98db3bd9)
