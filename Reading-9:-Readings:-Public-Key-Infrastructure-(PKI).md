David Siebert 
20JUL2023

# Readings: Public Key Infrastructure (PKI)

## Reading
[What is Public Key Infrastructure (PKI)](https://www.ssh.com/pki/)

### Name the three main components which make up PKI.

- 1 Certificate Authority (CA): Issues and verifies digital certificates, which include the public key and identity information of users or entities.
- 2 Registration Authority (RA): Assists the CA in verifying the identity of certificate applicants.
- 3 Certificate Store: A repository that stores issued certificates and their respective public keys.

### How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

- PKI ensures the security and privacy of data transmitted between your browser and a web server. Imagine it as the digital version of a lock and key. The web server has a public key (the lock) that encrypts the data sent from your browser. This encrypted data can only be decrypted by the web server's private key (the key). The web server can use the browser's public key to encrypt data it sends back to you, and your browser can decrypt it with your private key. This system ensures that even if someone intercepts the data, they won't be able to read it without the correct keys.

### What is the main weakness of the PKI architecture?

- The main weakness of the PKI architecture is the Certificate Authorities (CAs). CAs act as trusted third parties that issue digital certificates to verify the identity of users and entities. Fraudulent certificates for unauthorized parties can lead to leading to man-in-the-middle attacks etc. The compromise of a single CA at the top of operations could compromise the security of the entire system.

Videos
[Prof Messer Security+ PKI Components](https://www.youtube.com/watch?v=3yuad7_bszE)