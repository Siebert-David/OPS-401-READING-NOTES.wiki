David Siebert 

03AUG2023



# Reading
[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

## Videos
[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)

### What are some of the IoCs that GuardDuty can detect?

- IoCs (Indicators of Compromise) Detected by GuardDuty:

Unusual API calls or authentication attempts from unusual locations or IP addresses.
Anomalous network traffic patterns, like communication with known malicious domains or IP addresses.
Unexpected S3 bucket permission changes or unauthorized access to sensitive data.
Instance compromise and exploitation attempts.

### What are some of the data sources which GuardDuty can use?

- VPC Flow Logs: Provides network traffic information.
AWS CloudTrail: Captures API activity and user actions.
DNS logs: Tracks domain name resolution activities.
AWS CloudWatch Events: Monitors changes to AWS resources.
Threat intelligence feeds: Accesses external sources of known malicious entities.

### How does GuardDuty use access behavior to spot potential malicious activity?

- GuardDuty analyzes user access patterns and behaviors to identify deviations that might indicate malicious intent. It does this by establishing baseline behavior for each AWS resource and comparing the current activity against that baseline. For instance, if an access behavior suddenly changes, like a user accessing a resource they have never used before or downloading an unusually large amount of data, GuardDuty flags it as a potential threat. This helps in spotting suspicious activities and potential security breaches in real-time.



References

https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html 


https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_concepts.html


https://docs.aws.amazon.com/guardduty/latest/ug/security.html
