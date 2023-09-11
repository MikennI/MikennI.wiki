I believe that as an AWS Solutions Architect, it is imperative that one knows how to utilize effective architecture to accomplish tasks. In this demo series, I installed WordPress using EC2 and evolved it's architecture to it's final stages of utilizing load balancers, auto scaling groups, health checks, and more. What this demo series seeks to accomplish is to show the various levels of scalability a project can have and the benefits and drawbacks that come along. 

### Level 1

In order to appreciate the full power of AWS, I figured it would be best to start from the ground up and do a manual install of WordPress. First I created an EC2 instance that would run WordPress and selected the appropriate security groups, instance profiles, etc. Afterwards I utilized SSM parameter store to create the database user name, root passwords, and more. SSM Parameter Store scales better than trying to script them out in terminal which is why I used it.

![image](https://github.com/MikennI/MikennI/assets/136499741/fe3d81ad-77c3-40bd-a6a2-3728b8d96a13)

Afterwards I ran various commands in the terminal that would utilize the data in SSM, enable/start MariaDB, and install WordPress. After successfully running all of the commands I copied the EC2 instances IPV4 public address and pasted into my url bar...

![image](https://github.com/MikennI/MikennI/assets/136499741/a13f47a1-0821-4e10-b19f-a2d96ce9ad5f)

Installing WordPress via EC2 was a success! However this method has it's drawbacks. For one it is painstakingly slow and meticulous, also all user connections are to the instance directly. This means no auto scaling, health checks, and load balancing. It's great that this method was a success, but for scalability and efficiency, it wasn't the best. _Now let's see how we can make this process more efficient._


***


### Level 2

Utilizing Launch Templates allows for a more streamlined creation of EC2 instances and allows for more scalability. In this section, I create a launch template that includes the SSM parameter store information from the last step along with database init and WordPress install scripts.

The code I used:

![image](https://github.com/MikennI/MikennI/assets/136499741/0f826684-e6c6-4d27-9150-2c9e7d6144f3)

I pasted code in the user data box, filled out the other required options for the LT, then created it.

![image](https://github.com/MikennI/MikennI/assets/136499741/d1ac34b5-7c9e-4750-bdaf-26d786d2b594)

Afterwards I created an instance from the launch template, waited for it to enter a running state and copied/pasted it's public ipv4 address in my URL.

After creating my blog, I published it and everything worked as intended!

![image](https://github.com/MikennI/MikennI/assets/136499741/10c961c8-61a7-4667-8b6c-5b0700cb9993)

_Now this solution is cool...but still not the most scalable or efficient. For one, the IP address is hard-coded into the database which is terrible for security purposes, and all media and UI are stored to the instance which makes it a nightmare for scaling purposes. How can we get deeper?_ Find out in part 2!
