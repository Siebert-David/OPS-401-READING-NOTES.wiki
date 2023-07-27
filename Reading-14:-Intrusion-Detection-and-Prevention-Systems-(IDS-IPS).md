David Siebert
 
27JUL2023

# Readings: Intrusion Detection and Prevention Systems (IDS/IPS)

## Reading
[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

List 2 differences between firewalls and an IDS?

- Firewalls primarily focus on controlling access and traffic flow between networks, while IDS monitors and analyzes network traffic for potential security threats.

- Firewalls work at the network layer (Layer 3 or 4) of the OSI model, whereas IDS operates at the application layer (Layer 7) to inspect packet contents.

Under what circumstances would you choose a network-based IDS over a host-based IDS?

- When you want to monitor and protect multiple hosts within a network simultaneously.

- In high-traffic environments where centralized monitoring and analysis are more efficient.

Name 3 major drawbacks of a NIDS (Network-based IDS):

- It may suffer from high false-positive rates, leading to unnecessary alerts and administrative overhead.

- Encrypted traffic can be challenging to inspect and analyze, limiting its effectiveness in such scenarios.

- Network-based IDS can introduce latency in data transmission due to the need for real-time traffic analysis.?



Videos
[Network Intrusion Detection and Prevention - CompTIA Security+ SY0-501 - 2.1](https://www.youtube.com/watch?v=hEgWPWIuq_s&ab_channel=ProfessorMesser)