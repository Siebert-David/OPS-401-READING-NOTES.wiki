David Siebert 

31JUL2023


# Readings: Cloud Identity and Access Management (IAM) with AWS
Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.


## Reading
[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

### What were the three commands used for the attack?


• Get Credentials - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)


• List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets) 


• Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials


### What misconfiguration of AWS components allowed the attacker to access sensitive data?

- A misconfiguration of AWS Web Application Firewall. Excessive permissions to an IAM role allowing access to private S3 buckets. An related EC2 instance was in operation/deployed to exploit, allowing for shell access. Sync command/permissions for S3 bucket. 

### What are two of the AWS Governance practices that could have prevented such attack?

- Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles across unrelated applications.

- Don't allow EC2 instances to have IAM roles that allow attaching or replacing role policies in any production environment.