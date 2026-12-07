AWS EC2 Instance Monitoring Using Python & Boto3

Project Overview

This project demonstrates how to automate AWS EC2 instance monitoring using Python and Boto3.

As a DevOps Engineer, monitoring cloud infrastructure is an important responsibility. Instead of manually checking EC2 instances through the AWS Management Console, this Python script automatically retrieves EC2 instance information, checks instance states, and generates a summary report.

The main objective is to reduce manual work and understand how Python can be used for AWS automation.

Project Objectives

- Connect to AWS EC2 using Python and Boto3.
- Retrieve EC2 instance information.
- Identify running and stopped instances.
- Count instances based on their current state.
- Generate an automated EC2 monitoring report.

Technologies Used

- Python 3
- AWS EC2
- AWS Boto3 SDK
- AWS IAM
- Linux

Architecture / Workflow

       Python Script
             |
             v
         Boto3 SDK
             |
             v
        AWS EC2 API
             |
             v
    Retrieve EC2 Details
             |
             v
     Check Instance State
             |
             v
       Python Logic
       /          \
   Running       Stopped
       \          /
             |
             v
      Generate Report

Project Structure

AWS-EC2-Monitoring/
│
├── ec2_monitor.py
│
└── README.md

Prerequisites

Before running this project, make sure you have:

1. An AWS account.
2. Python 3 installed.
3. Boto3 installed.
4. AWS credentials configured.
5. An IAM identity with permission to describe EC2 instances.

Step 1: Install Boto3

Install the Boto3 Python library:

pip install boto3

Verify the installation:

python3 -c "import boto3; print(boto3.__version__)"

Step 2: Configure AWS Credentials

If you are running the script on your local machine, configure AWS CLI:

aws configure

Provide your AWS Access Key ID, Secret Access Key, default region, and output format.

If you are running the script from an EC2 instance, preferably attach an IAM role with the required permissions.

Required IAM permission:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:DescribeInstances",
            "Resource": "*"
        }
    ]
}

Never hardcode AWS credentials inside your Python script.

Step 3: Create the Python Script

Create a file named:

nano ec2_monitor.py

Add the following code:

import boto3

# Connect to AWS EC2
ec2 = boto3.client(
    'ec2',
    region_name='ap-south-1'
)

# Retrieve EC2 instance information
paginator = ec2.get_paginator('describe_instances')

# Initialize counters
running = 0
stopped = 0
total = 0

# Loop through EC2 instances
for page in paginator.paginate():

    for reservation in page['Reservations']:

        for instance in reservation['Instances']:

            # Retrieve instance state
            state = instance['State']['Name']

            print("Instance ID:", instance['InstanceId'])
            print("Instance Type:", instance['InstanceType'])
            print("Status:", state)

            # Check instance status
            if state == 'running':
                running += 1

            elif state == 'stopped':
                stopped += 1

            total += 1

            print("---------------------------")

# Generate EC2 report
print("\n----- EC2 MONITORING REPORT -----")

print("Total Instances:", total)
print("Running Instances:", running)
print("Stopped Instances:", stopped)

print("---------------------------------")

Note: The paginator ensures that the script retrieves all instances even when AWS returns the results across multiple pages.

Step 4: Execute the Script

Run the Python program:

python3 ec2_monitor.py

Expected Output

Example output:

Instance ID: i-1234567890
Instance Type: t3.micro
Status: running
---------------------------

Instance ID: i-2345678901
Instance Type: t2.micro
Status: stopped
---------------------------

Instance ID: i-3456789012
Instance Type: t3.small
Status: running
---------------------------

----- EC2 MONITORING REPORT -----

Total Instances: 3
Running Instances: 2
Stopped Instances: 1

---------------------------------

The output depends on the EC2 instances available in your AWS account and selected region.

Understanding the Python Concepts Used

This project demonstrates important Python fundamentals used in DevOps automation.

Python Concept| Where It Is Used| Purpose
Boto3 Library| "import boto3"| Communicate with AWS
Variables| "running", "stopped", "total"| Store information
For Loops| "for instance in..."| Process multiple EC2 instances
If-Else| "if state == 'running'"| Check instance status
Counters| "running += 1"| Count instances
Dictionaries| "instance['InstanceId']"| Retrieve EC2 information
Automation| Complete Python script| Reduce manual monitoring

How Does the Project Work?

1. Connect to AWS

Boto3 establishes a connection with the AWS EC2 service using configured AWS credentials.

2. Retrieve EC2 Information

The "describe_instances()" API retrieves information about EC2 instances.

3. Process Instance Information

Python loops through the retrieved instance information.

4. Check Instance Status

If-else conditions identify whether an instance is running or stopped.

5. Generate a Report

Python counts the instances and displays a summary report.

Real-World DevOps Use Case

In a production environment, DevOps engineers may manage multiple EC2 instances across different AWS environments.

Manually checking each instance can take time.

This automation helps engineers quickly identify instance states and understand their infrastructure status.

The script can also be extended to generate reports, send notifications, or run periodically.

What I Learned

Through this project, I learned:

- How to use Python for AWS automation.
- How to connect to AWS using Boto3.
- How to retrieve EC2 instance information using AWS APIs.
- How to use Python loops and conditional statements.
- How to automate infrastructure monitoring.
- How IAM permissions control AWS resource access.

Future Improvements

- Generate EC2 reports in CSV format.
- Send email notifications for instance status changes.
- Schedule automated monitoring using cron.
- Extend monitoring to multiple AWS regions.
- Integrate monitoring with AWS Lambda.

Important Note

This project only retrieves EC2 instance information. It does not create, start, stop, or terminate instances.

The "DescribeInstances" API call does not incur EC2 compute charges.

---

Author: Yuvraj R

Focus: Cloud Computing | AWS | Python | DevOps Automation
