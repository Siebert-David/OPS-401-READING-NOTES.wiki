David Siebert 

16AUG2023


# Readings: Log Clearing


## Reading
[Log Tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)

### Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.

- Imagine you have a diary where you write down everything you do every day. Now, let's say you did something you weren't supposed to, and you don't want anyone to know about it. If you tear out or erase the page from your diary where you wrote about that thing, no one will be able to find out what you did. In a similar way, when someone tries to break into a computer or a system, they might do things that they shouldn't. These things get recorded in log files, just like your diary. If a hacker wants to hide what they did and not get caught, they might try to delete or erase those log files, so no one can see their actions. It's like tearing out the page from their diary where they wrote down the things they did.

### What are three methods by which you can clear logs in a Windows system?

- Event Viewer GUI: In Windows, you can open the Event Viewer application, find the specific log you want to clear, right-click on it, and click _-Clear Log-_. This will delete the entries in that log.

- PowerShell Command: You can use PowerShell, a command-line scripting language in Windows, to clear logs. The command to clear a specific log, such as the security log, would be: _Clear-EventLog -LogName Security_
(https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/clear-eventlog?view=powershell-5.1)

- A Scheduled Task: A malicious actor could create a scheduled task that runs a script or command to clear logs regularly. This way, the logs are automatically cleared at specific intervals, making it harder to trace their actions.

### What are the four steps in the process of covering your tracks.

- The process of covering tracks by tampering with logs involves these four steps:

- Disable Auditing: Hackers start by turning off the recording of activities in the logs. This makes it difficult for anyone to know what they did, as there will be no records of their actions.

- Clearing Logs: Once the logging is disabled, hackers might proceed to delete or erase the existing logs. By doing this, they remove any evidence of their unauthorized activities that might have been recorded.

- Modifying Logs: If they can't completely erase logs, hackers might try to change the information in the logs. This way, even if someone checks the logs, the information won't accurately reflect what the hacker did.

- Erasing Command History: Just like how your computer keeps a history of the commands you input, a malicious actor's activities can be traced by looking at the commands they entered. Hackers might try to delete this history so that no one can see the commands they used to manipulate the system.


Bookmark and Review
[NIST SP800-154 Guide to Data-Centric Threat Modeling](https://csrc.nist.gov/publications/detail/sp/800-154/draft#pubs-abstract-header)