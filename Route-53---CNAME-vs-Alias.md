### Route 53 

Route 53 is a domain service offered by Amazon that can have DNS records updated by the user.

CNAME: A CNAME references a name (ex: youtube.com) An example of a CNAME would be www.youtube.com. 

The problem with CNAME however is that it cannot be the apex/naked domain of a site. This is where Alias comes in.

An **Alias ** maps a domain name to an AWS resource. Another benefit of Alias is that it can be used as the apex/naked domain of a site. An alias must also be the same type as the original NAME. So for example is the NAME record is A then the Alias record type has to also be A.

