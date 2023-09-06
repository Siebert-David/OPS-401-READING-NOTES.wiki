David Siebert 

06SEP2023


# Readings: Pass the Hash with Mimikatz


Reading
[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work:

Mimikatz can perform the following credential-gathering techniques:

- Pass-the-Hash: This technique involves extracting and using the NTLM hash of a user's password. Instead of cracking the password, an attacker uses the hash directly to authenticate, gaining access to the system.

- Pass-the-Ticket: In this method, Mimikatz allows an attacker to pass a Kerberos ticket to another computer and authenticate with that user's ticket, similar to pass-the-hash but with Kerberos tickets.

## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz:


Restrict Admin Privileges:

- Limit admin privileges to only those users who require them. By reducing the number of users with elevated privileges, you decrease the potential attack surface for Mimikatz and other malicious tools.
Disable Password Caching:

- Windows caches password hashes that were recently used in its system registry. Disabling password caching or configuring it to store zero recent passwords can prevent Mimikatz from accessing cached credentials. This setting can typically be adjusted through Windows Settings > Local Policy > Security Options > Interactive Logon.
Turn Off Debug Privileges:

- Windows defaults to allowing local administrators to debug the system, which Mimikatz can exploit. Turning off debugging privileges on machines is a best practice to safeguard your system. This helps prevent attackers from using debuggers to manipulate processes and extract credentials.
Configure Additional Local Security Authority (LSA) Protection:

- Upgrading to a more recent version of Windows, such as Windows 10, can help mitigate the types of authentication attacks that Mimikatz enables. However, if upgrading is not immediately possible, Microsoft offers additional LSA configuration options to reduce the attack surface area and enhance security.
