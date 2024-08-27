# Project Summary

### Issues that we are addressing:
* Protecting web applications from DDOS attacks and common exploits

### Solution: 
* Using a Lambda Function to block DDOS attacks 

### Functionality/Features: 
* Using AWS WAF and link it to a function that automatically blocks the attacking IP address 
* Detect and block IP addresses generating an abnormal number of requests using Siege flood.
* CloudWatch Logs that monitor unusual traffic patterns, such as a high request rate from a specific IP.
* The Lambda function will add the offending IP addresses to an AWS WAF IP Set to block them.

### Demo/Results:

1. Simulate a DDoS attack onto our DVWA server by flooding it with HTTP requests:

![image](https://github.com/user-attachments/assets/3ef6ee45-ea87-4049-b30b-41f6da3fae3e)

2. Cloudwatch is in alarm and triggers the Lambda script to be run:

![image](https://github.com/user-attachments/assets/b8510d99-0e08-48bf-bc84-bf10a25f69f2)

3. Lambda Script is running:

![image](https://github.com/user-attachments/assets/4ad7280b-cfc9-4d60-9c52-ebc76324caba)

4. IP address is added to list of blocked IPs:

![image](https://github.com/user-attachments/assets/362a23a3-44ef-4e36-ae51-d6ae8d5e0916)

5. Further seen in this image -> IP addresses are blocked by Lambda Script

![image](https://github.com/user-attachments/assets/8c5cebe1-68d2-42dd-90d3-0c04d22b7d2a)

6. When attempting to HTTP flood again, attack is halted due to blocked IP address:

![image](https://github.com/user-attachments/assets/60c6d1c0-45ac-4a91-ad85-f0b1840b3742)





