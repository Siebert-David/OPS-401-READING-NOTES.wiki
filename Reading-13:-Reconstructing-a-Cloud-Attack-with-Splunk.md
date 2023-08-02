David Siebert
 
26JUL2023 

# Readings: Reconstructing a Cloud Attack with Splunk

## Reading
[What is a reverse proxy?](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)


1. What are the benefits of a forward proxy?
   - Caching: It can store frequently accessed resources, reducing the need to fetch them from the internet repeatedly.
   - Anonymity: It masks the client's IP address, providing a degree of privacy while accessing web services.
   - Content filtering: It can block access to certain websites or content based on predefined rules, enhancing security and compliance.

2. Explain the differences between a forward and a reverse proxy.
   - Direction: A forward proxy sits between client devices and the internet, forwarding client requests to external servers. A reverse proxy, on the other hand, stands between external servers and internal resources, handling incoming client requests on behalf of the servers.
   - Functionality: Forward proxies primarily serve client-side requests, offering anonymity, caching, and content filtering. Reverse proxies are focused on server-side tasks such as load balancing, SSL termination, and protecting servers from direct exposure to the internet.
   - Deployment: Forward proxies are deployed within a private network to control internet access for clients. Reverse proxies are placed in front of web servers, acting as a gateway for external clients to access server resources securely.

3. Explain to your manager why your organization might benefit from implementing a reverse proxy?
   - Enhanced Security: The reverse proxy acts as a shield, isolating internal servers from direct internet access and potential threats. It can kill various attacks like DDoS and application-level attacks, supporting overall security.
   - Load Balancing: By distributing client requests, a reverse proxy ensures better resource utilization and improved performance, reducing downtime and latency.
   - SSL Termination: The reverse proxy can handle SSL encryption and decryption, relieving the backend servers and simplifying certificate management.
   - Centralized Access Control: It enables us to implement access controls, authentication and content filtering.
   - Web Acceleration: With caching and compression, the reverse proxy can optimize content delivery.




### Bookmark and Review
[A Conversation About REST API](https://gist.github.com/brookr/5977550)

[Operationalize Ransomware Detections Quickly and Easily with Splunk](https://www.splunk.com/en_us/blog/industries/operationalize-ransomware-detections-quickly-and-easily-with-splunk.html)


