David Siebert 

07SEP2023


# Reading
[What is a Sniffing Attack in System Hacking?](https://www.geeksforgeeks.org/what-is-sniffing-attack-in-system-hacking/)

## Explain a Sniffing attack using non-technical terms.

- A sniffing attack is like someone eavesdropping on a private conversation. Imagine you're having a conversation with a friend on the phone, and there's a sneaky person listening in to gather information without your knowledge or permission. In the digital realm, this sneaky person uses special software to listen to the conversations happening on a computer network, where information is exchanged between devices. They do this to steal sensitive information or disrupt the network's normal operation.

## What are the two types of sniffing attacks and what are some pros and cons of each approach?

- Passive Sniffing:


Pros:
Stealthy: The attacker quietly listens to network traffic without actively sending any harmful data.
Useful for analysis: It can be used to study network patterns without causing harm.


Cons:
Limited access: Can only capture information that's not encrypted, so it may miss crucial data.
May go unnoticed: Because it's passive, it's harder to detect compared to active sniffing.


- Active Sniffing (ARP Spoofing):


Pros:
Can capture more data: The attacker can intercept and modify network traffic, potentially gaining access to encrypted data.
Can disrupt the network: Can be used to cause network congestion and disrupt services.


Cons:
Riskier: It's a more aggressive form of attack, making it easier to detect and trace back to the attacker.
May require more technical expertise: Active sniffing involves manipulating network protocols, which requires more skill.


## How does encryption protect traffic against sniffing attacks?

- Encryption protects against sniffing attacks by transforming data into an unreadable form while it's in transit. This ensures that even if a sniffer intercepts the data packets, they cannot understand the information without the encryption key. It effectively renders the intercepted data useless to anyone without the proper decryption key, providing a strong shield against unauthorized eavesdropping and data theft.