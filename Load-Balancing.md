A load balancer balances the load of incoming server requests by sending them to different instances based on it's health level.

The 3 kinds of load balancers are 

* Application Load Balancer - used for standard applications. U**ses HTTP, HTTPS, and Websocket protocol.**
* Network Load Balancer- for high performance load applications that receive millions of requests. Has **1 fixed static** IP for AZ. **Uses TCP, TLS, and UDP protocols.**
* Gateway Load Balancer - used more for analyzing incoming data, security oriented. Think of a firewall. **Uses "Geneva" protocol.**

**Health checks for load balancing are only supported under for TCP, HTTP, and HTTPS protocols.**