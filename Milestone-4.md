Sources:

* https://www.youtube.com/watch?v=jJbMkqUezpI&t=69s&pp=ygUNRFZXQSBEb3dubG9hZA%3D%3D
* https://www.youtube.com/watch?v=sO2Rt70S7WI&pp=ygUcTGFtYmRhIEZ1bmN0aW9uIHRvIEJsb2NrIElQcw%3D%3D
* https://www.youtube.com/watch?v=aDW2NDUBAOw&t=167s&pp=ygUGV2ViQUNM
* https://www.youtube.com/watch?v=udug43AWeJw&t=2s&pp=ygUGV2ViQUNM
* https://www.youtube.com/watch?v=ZR6Pr9Kvv3E&pp=ygUNTWV0cmljIGZpbHRlcg%3D%3D

# Our Objective is to Use a Lambda Function to Block DDoS Attacks

We will use AWS WAF and link it to a function that automatically blocks the attacking IP address.
* Objective: Detect and block IP addresses generating an abnormal number of requests using Siege flood.
* Trigger: CloudWatch Logs that monitor unusual traffic patterns, such as a high request rate from a specific IP.
* Action: The Lambda function will add the offending IP addresses to an AWS WAF IP Set to block them.

 # Setting up our WebACL and rules

![Web ACL details](https://github.com/user-attachments/assets/baffcbb3-dd51-4c47-aca1-bda6b7d6c2dc)

At this moment, we don’t add any rules. We associate it with our previously created load balancer for our specific VPC. We’ll come back later after creating our Lambda function. Below, you can see the created WebACL.

![DVWA-WebACL](https://github.com/user-attachments/assets/cd4dc587-b159-4349-a67f-a72f4f13b007)

Now, we will create IP sets in our WAF & Shield console. These are the IPs that will be blocked in case a DDoS attack is registered. We will not be adding any IP addresses at this moment. Our Lambda function will handle this later.

![Screenshot 2024-08-22 at 3 02 20 PM](https://github.com/user-attachments/assets/9355d89b-1cf9-498e-b636-e68f3d473afd)

We go back to our previously created DVWA-WebACL and add a rule. This rule will block any IPs from the IP set we just created.

![Screenshot 2024-08-22 at 3 04 31 PM](https://github.com/user-attachments/assets/793b2a8c-e492-44e1-8f0f-ef490e4b3a43)

# Setting up CloudWatch to monitor network traffic

First, we download and install the CloudWatch agent on our DVWA instance with the following code:  

`wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb`

`sudo dpkg -i -E ./amazon-cloudwatch-agent.deb`

We create a config file that tells the agent which logs to send to CloudWatch. We call this cwagent-config.json.

![Screenshot 2024-08-22 at 3 22 34 PM](https://github.com/user-attachments/assets/c1953d64-c12c-449d-ab72-51b75c0dd603)

We use the following command to start the CloudWatch agent

`sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch agent/bin/cwagent-config.json -s`

We modify the IAM role to use the LabRole that is given by Vocareum.

![Screenshot 2024-08-22 at 3 31 55 PM](https://github.com/user-attachments/assets/79e694ff-869c-4b7f-b517-92b167961ab6)

Now our CloudWatch Agent logs from our DVWA server show up under our CloudWatch LogGroups.
￼
![Screenshot 2024-08-22 at 3 32 56 PM](https://github.com/user-attachments/assets/83ba08ac-ca3e-4bd8-b2a5-b0f279c8d900)

We will now create a metric filter in our CloudWatch log group that will count requests from each IP address. We use the following format for our filter: `[ip, identity, user_id, timestamp, request, status_code, size]`. We set the metric value to 1 so each time a request from an IP is read, the metric will increase by 1.
￼
![Screenshot 2024-08-22 at 3 41 09 PM](https://github.com/user-attachments/assets/16bfd07a-3d7a-4475-8e34-596bb393cded)

We navigate to AWS Lambda to create a script that will activate when our metric results in an alarm. We use Python to create our function. We select our existing LabRole for our execution. 
￼
![Screenshot 2024-08-22 at 3 55 38 PM](https://github.com/user-attachments/assets/bac07037-a9dd-4f50-917e-9eece10cb048)

Here is the code:

![Screenshot 2024-08-22 at 4 16 30 PM](https://github.com/user-attachments/assets/aecc629a-2103-4426-9024-17decc2f6628)

A more detailed view:

```
import boto3
import json
import base64
import gzip
import os

waf = boto3.client('wafv2')

def lambda_handler(event, context):
    # Set the IP set ID and Name
    ip_set_id = 'a6860734-ad29-44f5-8a79-01f4638eddc1'
    ip_set_name = 'DVWA-BlockedIPs'
    scope = 'REGIONAL'
    
    # Extract the IP address from the CloudWatch Logs event
    ip_address = extract_ip_from_event(event)
    
    if ip_address:
        # Fetch the current IP set
        response = waf.get_ip_set(Name=ip_set_name, Scope=scope, Id=ip_set_id)
        addresses = response['IPSet']['Addresses']
        
        # Check if the IP address is already blocked
        if ip_address + "/32" not in addresses:
            # Add the IP address to the list
            addresses.append(f"{ip_address}/32")
            
            # Update the IP set with the new list of blocked addresses
            waf.update_ip_set(
                Name=ip_set_name,
                Scope=scope,
                Id=ip_set_id,
                LockToken=response['LockToken'],
                Addresses=addresses
            )
            
            print(f"Blocked IP address: {ip_address}")
        else:
            print(f"IP address {ip_address} is already blocked")
    else:
        print("No valid IP address found in the event")

    return {
        'statusCode': 200,
        'body': json.dumps('IP blocking completed')
    }

def extract_ip_from_event(event):
    # Decode the CloudWatch Logs data
    cw_data = event['awslogs']['data']
    compressed_payload = base64.b64decode(cw_data)
    uncompressed_payload = gzip.decompress(compressed_payload)
    log_events = json.loads(uncompressed_payload)['logEvents']
    
    for log_event in log_events:
        message = log_event['message']
        # Extract the IP from the log message based on the filter format
        # Filter format is [ip, identity, user_id, timestamp, request, status_code, size] 
        log_parts = message.split()
        ip_address = log_parts[0]  # The IP address is the first part of the log
        return ip_address
    
    return None  # Return None if no IP is found
```


Now, we will set up a CloudWatch Alarm that will monitor the metric and trigger a Lambda function when certain conditions are met. We trigger this alarm if there are more than 100 requests from one IP in one minute. 

![Specify metric and conditions](https://github.com/user-attachments/assets/863b2cb9-74aa-43e6-8f60-fde7278256bb)
￼
![Alarm state trigger](https://github.com/user-attachments/assets/8e95100d-1a5b-4073-97d3-9501855cd572)

# Testing

We now ssh into our external pen-testing Ubuntu instance and install siege with the command sudo apt-get install siege -y

Now, we will simulate a DDoS attack onto our DVWA server by flooding it with HTTP requests and see how our cyber security solution responds.

![availability;](https://github.com/user-attachments/assets/328436b0-841b-4939-adc6-48c4dc649e5d)

We go to the log group and see the log flooded with HTTP requests from our pen-testing IP address.

![Screenshot 2024-08-22 at 5 56 25 PM](https://github.com/user-attachments/assets/b586c319-5645-4e5b-8196-91eb3e4598f1)

We see that our CloudWatch is in Alarm now, triggering the Lambda script.

![Clear selection](https://github.com/user-attachments/assets/727969d8-4638-40b3-998f-222e6c1a38a0)

Our requests from a specific IP address exceed our limit. You can see the abrupt cut off as the IP address is quickly blocked by our Lambda script. 

![Screenshot 2024-08-22 at 6 25 10 PM](https://github.com/user-attachments/assets/5342febe-e678-4393-98ab-552678f4f133)

We navigate to our IPSet and see that the IP address of our server has been added to our list of blocked IPs.
￼
![DVWA-BlockediPs](https://github.com/user-attachments/assets/e7a93697-6f2d-4a38-9ad8-41bb11fe8588)

When we try to use siege again to send an HTTP flood, we see that the connection times out because the IP address is now blocked.

![Connection tined out](https://github.com/user-attachments/assets/795795ac-0b17-4026-82ca-c3f38c2323c6)

We successfully halt the DDoS attack.
