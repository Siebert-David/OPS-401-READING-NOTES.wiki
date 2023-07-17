David Siebert 
17JUL2023

# Readings: Data file encryption

## Reading
[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

MD5, SHA-1, and SHA-256 are cryptographic hash functions used to generate fixed-length hash values from input data. These hash values, commonly represented as hexadecimal strings, act as unique fingerprints for the original data. MD5 and SHA-1 are older and less secure, while SHA-256 is more robust and widely used today. To check data integrity using these hashes, you calculate the hash value of the original data and compare it with the received or stored hash value. If they match, it indicates the data has not been altered or corrupted during transmission or storage. However, due to vulnerabilities found in MD5 and SHA-1, it is recommended to use SHA-256 or other stronger hashing algorithms for critical security applications.





You have been made responsible for the company’s file server:
- ### How would you preserve the three elements of the CIA triad?

To preserve the three elements of the CIA triad for the company's file server, you would implement access controls and authentication mechanisms 

(Confidentiality), use encryption for data in transit and at rest (Integrity), and implement regular backups and disaster recovery plans (Availability).

- ### Explain how hashing verifies data integrity using non-technical terms.

Hashing verifies data integrity by creating a unique "fingerprint" (hash value) of the data. If the data is altered in any way, even a minor change, the hash value will be completely different, alerting us to potential tampering.

- ### How is hashing and encryption different?

Hashing and encryption are different in their purposes and operations. Hashing is a one-way process that creates a fixed-length unique representation of data, primarily used for data integrity verification. Encryption, on the other hand, is a reversible process that transforms data into a ciphertext, using a key, to protect confidentiality during transmission or storage.