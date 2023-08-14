David Siebert 

15AUG2023

# Readings: Persistence

## Reading
[PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.


- What is one of the major advantages of PowerShell Empire?

One of the major advantages of PowerShell Empire is its ability to use encrypted communication with the command and control server, making it difficult to detect its traffic, especially in large networks. This feature enhances its stealth and persistence in compromised systems.

- What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?

Several APT groups, including APT29 (Cozy Bear), APT32 (OceanLotus), APT33 (Elfin), and APT34 (OilRig), have been known to use PowerShell Empire. The use of PowerShell Empire generally falls within the "Execution" step of the Cyber Kill Chain, where the attackers execute malicious code on the target system.

- What are the four main components needed to pull off an attack using PS Empire?

a. Listener: Establishes a communication channel between the attacker's system and the compromised target.

b. Stager: A lightweight payload that initiates the connection to the attacker's system and sets up the communication channel.

c. Profile: Contains the configuration settings and options for specific post-exploitation tasks the attacker wants to perform on the compromised system.

d. Module: Modules are PowerShell scripts that perform various post-exploitation actions, such as lateral movement, data exfiltration, privilege escalation, and more.


- Bookmark and Review
[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)