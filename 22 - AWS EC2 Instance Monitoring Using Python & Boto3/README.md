# AWS EC2 Instance Monitoring Using Python & Boto3 python automation 

## 1. Project Overview

In this project, I automated AWS EC2 instance monitoring using **Python and Boto3**.

As a DevOps Engineer, monitoring cloud infrastructure is an important responsibility. Instead of manually checking EC2 instances through the AWS Management Console, I created a Python script that automatically retrieves EC2 instance information, identifies their current states, and generates a monitoring report.

The main objective of this project is to understand how Python can be used for AWS automation and reduce manual infrastructure monitoring tasks.

## 2. Project Objectives

- Connect to AWS EC2 using Python and Boto3.
- Retrieve EC2 instance information using AWS APIs.
- Identify running and stopped instances.
- Count instances based on their current state.
- Generate an automated EC2 monitoring report.
- Understand how Python helps automate cloud infrastructure.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Automation and scripting |
| AWS EC2 | Cloud computing infrastructure |
| Boto3 | AWS SDK for Python |
| AWS IAM | Identity and access management |
| AWS CLI | Configure AWS credentials |
| Linux | Execute Python scripts |

## 4. Architecture / Workflow

The project follows this workflow:

```text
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
```

## 5. Project Structure

```text
AWS-EC2-Monitoring/
│
├── ec2_monitor.py
│
└── README.md
```

## 6. Prerequisites

Before starting this project, I made sure the following requirements were available:

1. An AWS account.
2. Python 3 installed.
3. Boto3 Python library.
4. AWS CLI configured.
5. An IAM identity with permission to describe EC2 instances.

## 7. Implementation

### Step 1: Install Boto3

First, I installed the Boto3 library using pip.

```bash
pip install boto3
```

To verify the installation:

```bash
python3 -c "import boto3; print(boto3.__version__)"
```

Boto3 is the AWS SDK for Python. It allows Python applications to communicate with AWS services and automate cloud operations.

### Step 2: Configure AWS Credentials

I configured AWS credentials using the AWS CLI.

```bash
aws configure
```

I provided the following details:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format

For this project, I used the AWS Mumbai region:

```text
ap-south-1
```

**Important:** When running automation scripts on an EC2 instance, I recommend attaching an IAM role instead of storing access keys on the instance.

### Step 3: Configure IAM Permissions

I created or selected an IAM identity with the required EC2 read-only permission.

The following IAM policy allows the script to retrieve EC2 instance information.

```json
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
```

This permission allows the script to describe EC2 instances without providing permissions to start, stop, or terminate them.

### Step 4: Create the Python Script

I created a Python file named `ec2_monitor.py`.

```bash
nano ec2_monitor.py
```

I added the following Python code:

```python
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

# Generate EC2 monitoring report
print("\n----- EC2 MONITORING REPORT -----")

print("Total Instances:", total)
print("Running Instances:", running)
print("Stopped Instances:", stopped)

print("---------------------------------")
```

### Step 5: Understanding the Code

**1. Import Boto3**

```python
import boto3
```

I imported Boto3 to communicate with AWS services using Python.

**2. Connect to EC2**

```python
ec2 = boto3.client(
    'ec2',
    region_name='ap-south-1'
)
```

I created an EC2 client to interact with the AWS EC2 service in the Mumbai region.

**3. Retrieve EC2 Information**

```python
paginator = ec2.get_paginator('describe_instances')
```

I used the `describe_instances` operation to retrieve EC2 instance information.

The paginator helps retrieve all available results, even when AWS divides the response into multiple pages.

**4. Initialize Counters**

```python
running = 0
stopped = 0
total = 0
```

I initialized three variables to count running, stopped, and total EC2 instances.

**5. Process Instance Information**

```python
for page in paginator.paginate():

    for reservation in page['Reservations']:

        for instance in reservation['Instances']:
```

I used nested for loops to process the paginated AWS response and access individual EC2 instances.

**6. Check Instance State**

```python
if state == 'running':
    running += 1

elif state == 'stopped':
    stopped += 1
```

I used conditional statements to identify the current state of each EC2 instance and update the respective counters.

**7. Generate Monitoring Report**

```python
print("Total Instances:", total)
print("Running Instances:", running)
print("Stopped Instances:", stopped)
```

Finally, I generated a summary report displaying the total number of instances and their current states.

## 8. Execute the Project

After completing the script, I executed it using Python.

```bash
python3 ec2_monitor.py
```

### Expected Output

The following is an example output. Actual results depend on the EC2 instances available in the selected AWS region.

```text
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
```

## 9. Python Concepts Used

Through this project, I practiced important Python concepts used in DevOps automation.

| Python Concept | Where I Used It | Purpose |
|---|---|---|
| Boto3 Library | `import boto3` | Communicate with AWS |
| Variables | `running`, `stopped`, `total` | Store information |
| For Loops | Instance iteration | Process multiple instances |
| If-Else | State checking | Identify instance status |
| Counters | `running += 1` | Count instances |
| Dictionaries | `instance['InstanceId']` | Access AWS response data |
| Functions / SDK Methods | `get_paginator()` | Retrieve paginated results |
| Automation | Complete script | Reduce manual work |

## 10. How Does the Project Work?

The project works through the following steps:

1. **Connect to AWS:** Boto3 establishes a connection with the EC2 service using configured AWS credentials.
2. **Retrieve Instance Information:** The `DescribeInstances` API retrieves EC2 instance details.
3. **Process Information:** Python loops through the AWS response and accesses individual instances.
4. **Check Instance Status:** Conditional statements identify whether an instance is running or stopped.
5. **Generate Report:** Python counts the instances and displays a summary report.

## 11. Real-World DevOps Use Case

In production environments, DevOps engineers may manage hundreds of EC2 instances across multiple AWS accounts and regions.

Manually checking every instance through the AWS Console can become time-consuming.

This automation provides a simple way to:

- Quickly identify running and stopped instances.
- Retrieve infrastructure information.
- Reduce repetitive manual monitoring tasks.
- Generate infrastructure status reports.
- Build a foundation for more advanced cloud monitoring automation.

The script can also be extended to send notifications, generate reports, and execute periodically.

## 12. What I Learned

Through this project, I learned:

- How to use Python for AWS automation.
- How to connect to AWS using Boto3.
- How to retrieve EC2 information using AWS APIs.
- How IAM permissions control AWS resource access.
- How Python loops and conditional statements work with real AWS data.
- How pagination helps retrieve large sets of AWS resources.
- How to automate basic cloud infrastructure monitoring.

## 13. Future Improvements

I plan to extend this project with additional automation features:

- Generate EC2 monitoring reports in CSV format.
- Send email notifications for instance status changes.
- Schedule automated monitoring using Linux cron jobs.
- Extend monitoring across multiple AWS regions.
- Integrate the script with AWS Lambda.
- Add CloudWatch metrics for CPU and memory monitoring.

## 14. Important Notes

- This project only retrieves EC2 instance information.
- It does not create, start, stop, or terminate instances.
- The script requires `ec2:DescribeInstances` permission.
- The monitoring results are limited to the configured AWS region.
- The `DescribeInstances` API does not incur EC2 compute charges. However, applicable API usage or other AWS service charges should always be checked against current AWS pricing.

## 15. Conclusion

This project helped me understand how Python and Boto3 can be used together to automate AWS infrastructure monitoring.

Instead of manually checking EC2 instances through the AWS Console, I built a Python script that retrieves instance information, checks their states, and generates an automated report.

This is a small but practical step towards learning real-world Cloud and DevOps automation.

---

**Author:** Yuvraj R

**Focus:** Cloud Computing | AWS | Python | DevOps Automation
