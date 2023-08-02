David Siebert

02AUG2023

# Readings: Logging and Monitoring

## Reading
[Introduction to AWS CloudWatch](https://www.citrusconsulting.com/introduction-to-aws-cloudwatch/)

### Explain CloudWatch Events to a non-technical friend.

- CloudWatch Events is like a watchful assistant, monitoring cloud activities and alerting you to important events.

### What do CloudWatch Logs helps us achieve?

- CloudWatch Logs provide a secure journal of application and system events, aiding in troubleshooting and understanding performance.

### What capabilities does CloudWatch Anomaly detection have?

- CloudWatch Anomaly Detection automatically ( by employing machine learning ) spots unusual patterns in metrics, alerting you to potential issues before they escalate.

- Anomaly Detection: Uses machine learning algorithms to automatically identify abnormal patterns and deviations in system metrics and performance data. Baseline Creation: Analyzes historical data to establish a baseline of normal behavior for each monitored metric. Continuous Monitoring: Monitors real-time data against the established baseline, enabling proactive detection of anomalies as they occur. Automated Alerts: Triggers alerts and notifications when significant deviations or unusual behaviors are detected, allowing immediate investigation and response. Resource Optimization: Helps optimize resource utilization by identifying potential performance bottlenecks or underutilized resources. Predictive Insights: Enables early detection of potential system failures or irregularities, aiding in preventive measures to avoid service disruptions. Intelligent Guard: Acts as an intelligent guardian, ensuring the stability and reliability of AWS resources and applications. Improved Decision-Making: Provides data-driven insights to make informed decisions and improve the overall performance and efficiency of the cloud environment. Integration with AWS Services: Can be seamlessly integrated with other AWS services like AWS Lambda or Amazon Elasticsearch for advanced log analysis and visualization. Simplified Troubleshooting: Assists in troubleshooting issues by pinpointing the root cause of anomalies, reducing mean time to resolution (MTTR).



references
https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-anomaly-detection.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection_API_Concepts.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_AnomalyDetectorConfiguration.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_DescribeAnomalyDetectors.html