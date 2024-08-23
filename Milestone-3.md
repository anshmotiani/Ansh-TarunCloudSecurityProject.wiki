# Setting up VPC

Used CIDR block of 10.0.1.1/24, giving us 256 usable IP addresses from 10.0.0.1 to 10.0.0.254

Have one public subnet connected to the outside internet to host web-facing server and content

Have a private subnet to store database, private stuff, etc. 

Only using one availability zone because don’t care too much about uptime with our test server.

Since we don’t need internet access for the private server to go out, we don’t need to create a NAT gateway

We enabled an S3 gateway from our private subnet to ensure we can store any objects we need in the cloud

Network ACL is a firewall that controls traffic in and out of a subnet
* Rules for allow and deny
* Rules include IP addresses only

Security Groups
* Firewall that controls traffic in and out of an EC2 Instance  
* Rules only for allow

![Screenshot 2024-08-21 at 4 22 35 PM](https://github.com/user-attachments/assets/ef05773e-e233-438c-abf9-77c68bb3efc3)

![Screenshot 2024-08-21 at 4 23 39 PM](https://github.com/user-attachments/assets/37224ed5-6d1a-4aca-b8f8-d4c9bb2d04ab)

A public route table enabling internet access is created by default, as is a private route table ensuring our private subnet truly remains private and accessible from the private network

![Screenshot 2024-08-21 at 4 35 30 PM](https://github.com/user-attachments/assets/8d70e67a-7b05-42f2-9982-552211886021)

![Screenshot 2024-08-21 at 4 35 48 PM](https://github.com/user-attachments/assets/92c84481-1a35-44cf-84d8-74b0f2e34043)

# Load Balancer Setup

A load balancer architecture helps distribute incoming network traffic across multiple servers. This could help in the case of a DDoS attack whose main aim is to overload a server, and provide more time to react.

We are creating an Application Load Balancer. We assign it to the public subnet in our CyberSecurity VPC

![Screenshot 2024-08-21 at 4 42 58 PM](https://github.com/user-attachments/assets/7e6b6582-c744-49d8-bb96-fddf4d408225)￼

To finish setting up this load balancer, we need to create a target group that all of our instances will fall under, and that this load balancer will serve. Since we expect HTTP traffic, we will create this load balancer and target group on Port 80.

![Screenshot 2024-08-21 at 4 48 36 PM](https://github.com/user-attachments/assets/88252eb5-75fd-488d-a1b0-1545acdbe696)

We will later register our EC2 instances with this target group.

# Creating Ubuntu EC2 instance of Damn Vulnerable Web Application (DVWA)

![Screenshot 2024-08-21 at 5 39 07 PM](https://github.com/user-attachments/assets/ab307ff3-d46c-4658-9a35-6b34be5fe718)

We create a security group that allows SSH, HTTP, and HTTPS connection from anywhere. We also enable Auto-assign public IP so we can access our instance (it isn’t enabled in the screenshot, but we did it before launching). We must create a new key pair to allow SSH access.
￼
![Screenshot 2024-08-21 at 6 01 38 PM](https://github.com/user-attachments/assets/4b2e019d-955e-44d4-98e6-778af1d4ac18)

![Screenshot 2024-08-21 at 5 40 04 PM](https://github.com/user-attachments/assets/e6dea077-21ff-44b4-9614-b27d4f7ff74b)

We register this instance with our previously created target group.

![Screenshot 2024-08-22 at 2 56 37 PM](https://github.com/user-attachments/assets/27f2f569-076b-4a55-a810-368c583b0fa2)

Here, we SSH into our server. 

![software;](https://github.com/user-attachments/assets/fc080a30-92a1-43ff-a6fa-763876728c04)

Now, we Download the Damn Vulnerable Web Server
￼
![Screenshot 2024-08-21 at 6 13 29 PM](https://github.com/user-attachments/assets/7dc13822-4601-4e9b-8c5d-a3715be80c1c)

DVWA is up and running. 

We now set up a database.

![mysql CREATE DATABASE dvwa;](https://github.com/user-attachments/assets/e8068f66-2b14-4222-b904-38fda32f1f1f)

We successfully navigate to our IP address using an HTTP connection and see the DVWS home screen. We set the security level to low for our testing.

![Screenshot 2024-08-21 at 9 14 24 PM](https://github.com/user-attachments/assets/392ecda5-d353-4b0b-b664-fa8acff4ebe6)

![DVWA](https://github.com/user-attachments/assets/14cbecd0-c9a2-45cf-a233-7f7555b4074b)

# Creating Ubuntu EC2 Instance for Pen Testing outside of VPC

We select the default AWS VPC for this instance. A simulated attack from this instance represents outside network traffic.

![Screenshot 2024-08-21 at 9 51 39 PM](https://github.com/user-attachments/assets/f5542385-1bae-479a-8c36-7a306bcf4d23)

# Creating Ubuntu EC2 Instances for Pen Testing within VPC
￼
We select our created VPC for this instance. An simulated attack from this instance represents a compromised subnet.

![Screenshot 2024-08-21 at 9 50 47 PM](https://github.com/user-attachments/assets/368e8059-5253-472b-bffb-ac2a8785e452)

# Creating an S3 Bucket to store snapshots of our server

We block public access and disable ACLs

![Create bucket](https://github.com/user-attachments/assets/45f27226-5532-4323-b2bd-d17959b0e22c)

# Creating an EBS snapshot

We create a snapshot to help with data recovery in case our data is lost or compromised.

![Create snapshot -](https://github.com/user-attachments/assets/a0aec242-9a7d-4900-9959-c47e0bcf9d36)

# Testing

**DVWS:** We ensured our web server was up and running. We first SSHd into our instance to ensure access. We then performed the necessary downloads and successfully navigated to the site using HTTP protocol.

**Network Access:** We ensured that our VPC, subnets, and routetables were all performing as required. We tested communication between subnets on our VPC and we ensured they were connected to the required services like S3.

**Backup Validation:** We utilized ESB to take snapshots of our progress and were able to see the snapshot in our directory. This confirmed that our progress was saved and we can backup in case an error occurs.