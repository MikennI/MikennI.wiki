## Level 3 

In level 3 I installed an RDS instance in various subnets. My reason for doing this was to migrate the database layer to RDS as it scales better and is more available than ec2. I first started this by creating an RDS subnet group. This will allow me to select where I want the RDS instances to be provisioned. 

![image](https://github.com/MikennI/MikennI/assets/136499741/95c3968e-37eb-461e-a394-db317ac761ae)

I added RDS to subnets "db-A", "db-B", and "db-C".

Afterwards I created an RDS instance by creating a new data base with MySQL version 8.0.32. Afterwards I populated authentication fields with information from SSM, selected an instance size/class, configured the VPC security group and more. When I was finished I created my database and waited for it to be provisioned. 

Afterwards I migrated the Wordpress data from MariaDB into RDS by using session manager. Afterwards I populated the environment variables from session manager with the following code:

![image](https://github.com/MikennI/MikennI/assets/136499741/7e034b96-c8cb-43b7-922a-085a98db3bd9)

Next I took a backup of the local database and restored that backup into RDS, stopped the MariaDB instance, updated the launch template to use RDS instead of EC2, and tested the instance to see if Wordpress works. 

![image](https://github.com/MikennI/MikennI/assets/136499741/ea347868-5219-4da9-a723-72cd2f099abd)

Success!

## Level 4

Now I am going to implement EFS for the files and images that the cat blog uses. The purpose of this is for scalability and availability purposes. Having files and images stored in EFS instead of EC2 is more efficient.


