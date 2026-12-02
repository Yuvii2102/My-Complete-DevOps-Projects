# AWS Cloud Cost Optimization Using Lambda and Python

## 1. Introduction

Cloud cost optimization is an important part of managing AWS resources.

When we work with AWS, we create different resources for development and testing. Sometimes, after completing our work, we forget to delete resources that are no longer needed.

These unused resources can continue to generate AWS costs.

One example is **Amazon EBS Snapshots**.

An EBS snapshot is a backup of an EBS volume. Even if we delete the original EC2 instance or EBS volume, its snapshot can still remain in our AWS account.

To understand how we can manage this problem, I built this project using **AWS Lambda, Python and Boto3**.

In this project, I created a Lambda function that checks EBS snapshots and identifies snapshots that meet my cleanup conditions.

I also used EventBridge Scheduler to configure automatic execution and CloudWatch to monitor the Lambda function.

### What I wanted to achieve

- Retrieve EC2 instances, EBS volumes and snapshots using Python.
- Check whether snapshots are still associated with existing volumes.
- Identify snapshots that meet my cleanup conditions.
- Test the cleanup process without deleting anything using dry-run mode.
- Use an allowlist to control which snapshots can be deleted.
- Schedule Lambda execution using EventBridge.
- Monitor execution using CloudWatch.

---

## 2. Understanding the Problem

Let's understand the problem with a simple example.

Suppose I create an EC2 instance for testing an application.

I perform the following steps:

1. Create an EC2 instance.
2. Attach an EBS volume to it.
3. Create a snapshot of that volume.
4. Complete my testing work.
5. Delete the EC2 instance and its EBS volume.

But I forget to delete the snapshot.

The snapshot still exists in my AWS account and can continue to generate storage costs.

If this happens with multiple resources, unnecessary cloud expenses can increase.

### My Solution

I built an automated solution using AWS Lambda and Python.

My Lambda function:

1. Retrieves all EBS snapshots.
2. Retrieves running EC2 instances.
3. Retrieves existing EBS volumes.
4. Checks the relationship between these resources.
5. Identifies snapshots that meet the cleanup conditions.
6. Deletes only approved snapshots.
7. Sends execution logs to CloudWatch.

---

## 3. Understanding EBS Volumes and Snapshots

Before starting the practicals, I first understood two important AWS concepts.

### 3.1 Amazon EBS Volume

Amazon Elastic Block Store (EBS) provides storage that we can attach to EC2 instances.

We can think of an EBS volume as a hard disk attached to a computer.

It stores things like:

- Operating system files
- Application files
- Configuration files
- Other application data

**Simple example:**

- EC2 Instance = Computer
- EBS Volume = Hard Disk

### 3.2 Amazon EBS Snapshot

An EBS snapshot is a backup of an EBS volume.

We create snapshots to save the data stored in a volume. If required, we can use a snapshot to create another EBS volume.

**Remember:**

- EBS Volume = Storage
- EBS Snapshot = Backup of that storage

### 3.3 Relationship Between EC2, EBS and Snapshots

The relationship is simple:

1. An EC2 instance uses an EBS volume.
2. The EBS volume stores data.
3. We create a snapshot to back up that data.
4. We can use the snapshot to restore the data later.

**Important:** Deleting an EC2 instance or its EBS volume does not automatically delete its snapshots.

This is the main problem I wanted to understand and solve through this project.

---

## 4. Understanding the Cleanup Conditions

Before writing the code, I understood the different situations my Lambda function needed to check.

### Scenario 1: Snapshot Without an Existing Volume

A snapshot exists, but its original EBS volume has been deleted.

My function identifies this condition and considers the snapshot for cleanup.

### Scenario 2: Snapshot Belongs to an Unattached Volume

The EBS volume exists, but it is not attached to a running EC2 instance.

My function identifies this snapshot as eligible for cleanup.

### Scenario 3: Snapshot Belongs to a Running EC2 Instance

The snapshot belongs to a volume that is attached to a running EC2 instance.

My function keeps this snapshot.

### Example

Suppose my AWS account contains the following resources:

| Resource | Status |
|---|---|
| EC2 Instance A | Running |
| Volume A | Attached to Instance A |
| Volume B | Unattached |
| Snapshot A | Belongs to Volume A |
| Snapshot B | Belongs to Volume B |
| Snapshot C | Original volume deleted |

The expected decisions are:

| Snapshot | Action | Reason |
|---|---|---|
| Snapshot A | Keep | Volume is attached to a running instance |
| Snapshot B | Consider for cleanup | Volume is not attached to a running instance |
| Snapshot C | Consider for cleanup | Original volume no longer exists |

**Important:** An unattached volume or an old snapshot is not always useless. In real environments, we must check backup requirements and retention policies before deleting anything.

---

## 5. AWS Services and Technologies Used

I used the following AWS services and technologies in this project.

| Service / Technology | How I Used It |
|---|---|
| AWS EC2 | Created a test EC2 instance |
| Amazon EBS | Created and managed storage volumes |
| EBS Snapshots | Created and tested backups |
| AWS Lambda | Ran my Python automation |
| Python | Wrote the cleanup logic |
| Boto3 | Connected Python with AWS services |
| AWS IAM | Provided permissions to Lambda |
| Amazon EventBridge Scheduler | Configured daily execution |
| Amazon CloudWatch | Monitored execution logs and metrics |

### 5.1 AWS Lambda

AWS Lambda allows us to run code without managing servers.

I used Lambda to execute my Python code and check EBS snapshots.

### 5.2 Python

Python is the programming language I used to write the automation logic.

I used Python to check snapshot information and decide which snapshots could be considered for cleanup.

### 5.3 Boto3

Boto3 is the AWS SDK for Python.

It helps us connect Python applications with AWS services.

I used Boto3 to retrieve EC2 instances, EBS volumes and snapshots and to delete an approved snapshot.

Important Boto3 operations:

| Operation | Purpose |
|---|---|
| `describe_instances()` | Retrieves EC2 instance information |
| `describe_volumes()` | Retrieves EBS volume information |
| `describe_snapshots()` | Retrieves EBS snapshot information |
| `delete_snapshot()` | Deletes an EBS snapshot |

### 5.4 AWS IAM

IAM stands for Identity and Access Management.

It helps us control which AWS services and resources can be accessed.

I created an IAM policy and attached it to my Lambda execution role to provide the required permissions.

### 5.5 Amazon EventBridge Scheduler

EventBridge Scheduler allows us to run AWS services automatically based on a schedule.

I used it to configure my Lambda function to run once every day.

### 5.6 Amazon CloudWatch

CloudWatch is an AWS monitoring and logging service.

I used it to check Lambda execution logs, execution time and errors.

---

# 6. Project Architecture

![AWS Cloud Cost Optimization Architecture](architecture/architecture-diagram.png)

### How My Project Works

1. EventBridge Scheduler invokes my Lambda function based on the configured schedule.
2. Lambda executes my Python code.
3. Boto3 retrieves EBS snapshots, running EC2 instances and EBS volumes.
4. Python checks the snapshot age and associated volume.
5. The function checks whether the volume is attached to a running EC2 instance.
6. The allowlist checks whether the snapshot is approved for deletion.
7. Dry-run mode identifies eligible snapshots without deleting them.
8. When dry-run is disabled, the approved snapshot can be deleted.
9. CloudWatch stores the execution logs.

**IAM execution role:** Provides the permissions required by Lambda to perform these operations.

---

# 7. Practical Implementation

## Practical 1 – Creating an EC2 Instance and EBS Snapshot

### Objective

First, I created an EC2 instance and an EBS snapshot. I needed these resources to understand how EC2, EBS volumes and snapshots are connected.

### Step 1: Open Amazon EC2

1. Logged in to the AWS Management Console.
2. Searched for EC2.
3. Opened the EC2 Dashboard.
4. Selected Instances.
5. Clicked Launch instances.

### Step 2: Configure the EC2 Instance

I used the following configuration:

| Setting | Value |
|---|---|
| Instance name | `cost-optimization-test-ec2` |
| AMI | Ubuntu |
| Instance type | Selected an available low-cost instance type |
| Storage | Default EBS volume |
| Region | US East (N. Virginia) – `us-east-1` |

After checking the configuration, I launched the instance.

### Step 3: Create an EBS Snapshot

1. Opened EC2.
2. Navigated to Elastic Block Store → Volumes.
3. Found the volume attached to my test EC2 instance.
4. Selected the volume.
5. Clicked Actions → Create snapshot.
6. Entered the snapshot name:

```text
cost-optimization-test-snapshot
```

7. Clicked Create snapshot.

### Result

I successfully created an EC2 instance with an attached EBS volume and created a snapshot of that volume.

### What I Learned

- How to launch an EC2 instance.
- How EBS volumes are attached to EC2.
- How to create an EBS snapshot.
- Why snapshots are useful for backups.

---

## Practical 2 – Creating an AWS Lambda Function

### Objective

I created a Lambda function where I would write and execute my Python automation code.

### Step 1: Open AWS Lambda

1. Searched for AWS Lambda.
2. Opened Lambda.
3. Clicked Create function.
4. Selected Author from scratch.

### Step 2: Configure the Function

I used the following settings:

| Setting | Value |
|---|---|
| Function name | `cost-optimization-ebs-snapshot` |
| Runtime | Python 3.15 |
| Architecture | Default |
| Execution role | Create a new role with basic Lambda permissions |

### Step 3: Configure Function Settings

After creating the function:

1. Opened the Lambda function.
2. Navigated to Configuration.
3. Opened General configuration.
4. Clicked Edit.

I configured:

- Memory: 128 MB
- Timeout: 30 seconds

Then I saved the settings.

### Result

I successfully created my Lambda function.

### What I Learned

- What AWS Lambda is.
- How to create a Lambda function.
- How to select a Python runtime.
- How to configure memory and timeout.

---

## Practical 3 – Configuring IAM Permissions

### Objective

My Lambda function needs permission to retrieve EC2 and EBS information and delete approved snapshots.

For this, I created a custom IAM policy and attached it to the Lambda execution role.

### Step 1: Open IAM

1. Searched for IAM.
2. Opened IAM.
3. Navigated to Policies.
4. Clicked Create policy.
5. Selected the JSON editor.

### Step 2: Create a Custom IAM Policy

I named my policy:

```text
CostOptimization-EBSSnapshot-Policy
```

I added the following JSON:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances",
                "ec2:DescribeVolumes",
                "ec2:DescribeSnapshots",
                "ec2:DeleteSnapshot"
            ],
            "Resource": "*"
        }
    ]
}
```

After reviewing it, I created the policy.

### Step 3: Attach the Policy to the Lambda Role

1. Opened IAM.
2. Navigated to Roles.
3. Searched for my Lambda execution role:

```text
cost-optimization-ebs-snapshot-role-4st3dvr7
```

4. Opened the role.
5. Clicked Add permissions.
6. Selected Attach policies.
7. Searched for `CostOptimization-EBSSnapshot-Policy`.
8. Selected and attached the policy.

My Lambda execution role also had:

```text
AWSLambdaBasicExecutionRole
```

This policy allows Lambda to write logs to CloudWatch.

### Understanding the IAM Permissions

| Permission | Purpose |
|---|---|
| `ec2:DescribeInstances` | Retrieves EC2 instance information |
| `ec2:DescribeVolumes` | Retrieves EBS volume information |
| `ec2:DescribeSnapshots` | Retrieves snapshot information |
| `ec2:DeleteSnapshot` | Deletes approved snapshots |

### Result

I successfully created my custom IAM policy and attached it to the Lambda execution role.

### What I Learned

- What IAM is.
- What an IAM policy is.
- What an IAM role is.
- Why Lambda needs permissions to access AWS resources.

---

## Practical 4 – Writing Python Code Using Boto3

### Objective

I started writing the Python code that would communicate with AWS and retrieve the required resource information.

### Step 1: Open the Lambda Function

1. Opened AWS Lambda.
2. Selected `cost-optimization-ebs-snapshot`.
3. Opened the Code section.
4. Selected the Python file.

### Step 2: Understand Boto3

Boto3 is the AWS SDK for Python.

It helps us connect Python code with AWS services.

Example:

```python
import boto3

ec2 = boto3.client("ec2")
```

Here:

- `import boto3` imports the AWS SDK.
- `boto3.client("ec2")` creates an EC2 client.
- We can use this client to retrieve and manage EC2 and EBS resources.

### Python Concepts I Used

| Concept | How I Used It |
|---|---|
| Variables | Stored configuration values |
| Sets | Stored running EC2 instance IDs |
| Dictionaries | Stored EBS volume information |
| For loops | Checked multiple AWS resources |
| If conditions | Checked cleanup conditions |
| Functions | Organized the Lambda code |
| Try-except | Handled errors |
| Boto3 | Communicated with AWS |

### Result

I understood how Python and Boto3 work together to automate AWS tasks.

---

## Practical 5 – Testing the Lambda Function

### Objective

I tested my Lambda function to check whether it could execute and retrieve AWS resource information.

### Step 1: Create a Test Event

1. Opened my Lambda function.
2. Clicked Test.
3. Selected Create new event.
4. Entered the event name:

```text
hello-world
```

5. Added the following JSON:

```json
{}
```

6. Saved the test event.

### Step 2: Execute the Function

I clicked Test to execute the function.

### Expected Output

```text
Total snapshots found: 1
Running EC2 instances: 1
Snapshot is newer than the minimum age.
EBS Snapshot Cost Optimization completed.
```

The exact output depends on the snapshots available in the AWS account.

### Result

My Lambda function executed successfully.

I verified that the function could communicate with AWS and retrieve the required information.

---

## Practical 6 – Creating an Unattached EBS Volume and Snapshot

### Objective

I created another EBS volume and snapshot to test what happens when the original volume is deleted but its snapshot remains.

### Step 1: Create an EBS Volume

1. Opened EC2.
2. Navigated to Elastic Block Store → Volumes.
3. Clicked Create volume.

I used these settings:

| Setting | Value |
|---|---|
| Volume type | General Purpose SSD (gp3) |
| Size | 1 GiB |
| Availability Zone | Same Availability Zone as the test EC2 instance |
| Region | `us-east-1` |

Then I created the volume.

### Step 2: Create a Snapshot

1. Selected the newly created volume.
2. Clicked Actions → Create snapshot.
3. Entered the name:

```text
cost-optimization-test-unattached-snapshot
```

4. Created the snapshot.

### Step 3: Delete the Test Volume

After confirming that the snapshot was created:

1. Returned to the Volumes section.
2. Selected the separate 1 GiB test volume.
3. Clicked Actions → Delete volume.
4. Confirmed deletion.

I kept the snapshot.

### Why I Did This

I wanted to create a situation where the snapshot existed but its original EBS volume was no longer available.

This helped me test whether my Python code could identify the missing-volume condition.

### Result

I successfully created the test snapshot and deleted its original EBS volume.

---

## Practical 7 – Implementing Dry-Run Mode

### Objective

I implemented dry-run mode to identify snapshots that could be cleaned up without actually deleting them.

### Step 1: Configure the Variables

I added these variables near the beginning of my Lambda code:

```python
DRY_RUN = True

MIN_AGE_DAYS = 0
```

### Understanding These Variables

**DRY_RUN**

- `True` – Shows which snapshots are eligible for deletion without deleting them.
- `False` – Allows the deletion code to run for approved snapshots.

**MIN_AGE_DAYS**

This sets the minimum age required for a snapshot to be considered.

For my testing, I used `0` so I could check the logic immediately.

### Step 2: Deploy and Test

1. Updated the Lambda code.
2. Kept `DRY_RUN = True`.
3. Set `MIN_AGE_DAYS = 0`.
4. Clicked Deploy.
5. Clicked Test.

### Output I Received

```text
Total snapshots found: 2
Running EC2 instances: 1

Snapshot snap-0916dd170bc1e3486:
Volume is not attached to a running EC2 instance.

[DRY RUN] Snapshot eligible for deletion:
snap-0916dd170bc1e3486

EBS Snapshot Cost Optimization completed.
```

### Result

My Lambda function identified the test snapshot without deleting it.

### What I Learned

- What dry-run mode is.
- How to test deletion logic safely.
- Why we should verify resources before deleting them.

---

## Practical 8 – Testing Snapshots with Deleted Volumes

### Objective

I tested whether my Lambda function could identify snapshots whose original EBS volumes no longer existed.

### Step 1: Understand the Scenario

In the previous practical, I:

1. Created a separate EBS volume.
2. Created a snapshot of that volume.
3. Deleted the original volume.
4. Kept the snapshot.

Now the snapshot still existed, but its original volume was missing.

### Step 2: Run the Lambda Function

I kept the following configuration:

```python
DRY_RUN = True
MIN_AGE_DAYS = 0
```

Then I deployed and tested the function.

### Output I Received

```text
Total snapshots found: 2
Running EC2 instances: 1

Snapshot snap-0916dd170bc1e3486:
Associated volume not found.

[DRY RUN] Snapshot eligible for deletion:
snap-0916dd170bc1e3486

EBS Snapshot Cost Optimization completed.
```

### What Happened?

My Lambda function:

1. Retrieved all snapshots.
2. Retrieved all existing EBS volumes.
3. Checked whether the original volume of each snapshot existed.
4. Identified the test snapshot whose original volume had been deleted.
5. Marked it as eligible for cleanup.

Since dry-run mode was enabled, the snapshot was not deleted.

### Result

I successfully tested the missing-volume scenario.

---

## Practical 9 – Performing Actual EBS Snapshot Deletion

### Objective

After testing the cleanup logic, I implemented an allowlist and deleted only my approved test snapshot.

### Step 1: Understand the Allowlist

An allowlist contains resource IDs that are approved for a particular operation.

I used an allowlist to make sure that only my test snapshot could proceed to the deletion logic.

I added:

```python
ALLOWED_SNAPSHOT_IDS = {
    "snap-0916dd170bc1e3486"
}
```

### Step 2: Add the Allowlist Check

I added this condition:

```python
if snapshot_id not in ALLOWED_SNAPSHOT_IDS:

    print(
        f"Skipping {snapshot_id}: "
        "Not in the deletion allowlist."
    )

    continue
```

If a snapshot ID was not in the allowlist, my function skipped it.

### Step 3: Add the Deletion Logic

I added the following code:

```python
if DRY_RUN:

    print(
        f"[DRY RUN] Approved for deletion: {snapshot_id}"
    )

else:

    try:

        ec2.delete_snapshot(
            SnapshotId=snapshot_id
        )

        print(
            f"Deleted EBS snapshot: {snapshot_id}"
        )

    except ClientError as e:

        print(
            f"Error deleting snapshot {snapshot_id}: {e}"
        )
```

### Step 4: Test the Allowlist

Before deleting anything, I kept:

```python
DRY_RUN = True
```

I deployed the code and tested it again.

### Output I Received

```text
Keeping snap-0ae2045482fcb8812:
Volume is attached to a running EC2 instance.

Snapshot snap-0916dd170bc1e3486:
Associated volume not found.

[DRY RUN] Approved for deletion:
snap-0916dd170bc1e3486
```

This confirmed that:

- My original EC2 snapshot was protected.
- My test snapshot was approved.
- The allowlist was working.
- The function was still running in dry-run mode.

### Step 5: Enable Actual Deletion

After checking the output, I changed:

```python
DRY_RUN = True
```

to:

```python
DRY_RUN = False
```

I kept the allowlist unchanged.

Then I clicked Deploy and executed the Lambda function.

### Output I Received

```text
Deleted EBS snapshot:
snap-0916dd170bc1e3486

EBS Snapshot Cost Optimization completed.
```

### Step 6: Verify the Deletion

1. Opened EC2.
2. Navigated to Elastic Block Store → Snapshots.
3. Refreshed the page.
4. Checked that my approved test snapshot was no longer listed.
5. Confirmed that my original snapshot was still present.

### Result

I successfully deleted my approved test snapshot using AWS Lambda and Boto3.

### What I Learned

- How to delete EBS snapshots using Python.
- How an allowlist works.
- How to control which resources can be deleted.
- How to verify deletion from the AWS Console.

---

## Practical 10 – Automating Lambda Using EventBridge Scheduler

### Objective

Until this practical, I was running my Lambda function manually using the Test button.

I wanted to understand how I could run the function automatically without manually triggering it every time.

For this, I used Amazon EventBridge Scheduler.

### Step 1: Prepare the Lambda Function

Before creating the schedule, I kept my Lambda function in dry-run mode:

```python
DRY_RUN = True
```

This allowed scheduled executions to identify eligible snapshots without deleting them.

### Step 2: Open Amazon EventBridge

1. Searched for Amazon EventBridge.
2. Opened EventBridge.
3. Navigated to Scheduler.
4. Selected Schedules.
5. Clicked Create schedule.

### Step 3: Configure the Schedule

I used the following configuration:

| Setting | Value |
|---|---|
| Schedule name | `daily-ebs-snapshot-cleanup` |
| Description | Automatically checks EBS snapshots for cleanup |
| Schedule group | `default` |
| Schedule type | Recurring schedule |
| Schedule pattern | Rate-based schedule |
| Value | 1 |
| Unit | Days |
| Flexible time window | Off |
| Timezone | Asia/Calcutta |

The rate expression was:

```text
rate(1 day)
```

This configures the schedule to run once every day.

### Step 4: Select the Target

Under Target details:

1. Selected Templated targets.
2. Selected AWS Lambda – Invoke.
3. Chose my Lambda function:

```text
cost-optimization-ebs-snapshot
```

4. Added the payload:

```json
{}
```

5. Kept the default Lambda version selection.

### Step 5: Configure Permissions

Under Permissions, I selected:

```text
Create new role for this schedule
```

I kept the automatically generated role name.

This created a separate IAM role that allows EventBridge Scheduler to invoke my Lambda function.

### Step 6: Create the Schedule

I reviewed the configuration and created the schedule.

### Step 7: Verify the Schedule

My schedule was named:

```text
daily-ebs-snapshot-cleanup
```

I checked that:

| Setting | Result |
|---|---|
| Schedule status | Enabled |
| Target | AWS Lambda |
| Lambda function | `cost-optimization-ebs-snapshot` |
| Schedule group | default |
| Timezone | Asia/Calcutta |

### Step 8: Disable the Schedule After Testing

After completing the practical:

1. Opened EventBridge Scheduler.
2. Selected `daily-ebs-snapshot-cleanup`.
3. Clicked Disable.

I disabled it after testing to prevent unnecessary scheduled Lambda executions.

### Result

I successfully configured daily Lambda execution using Amazon EventBridge Scheduler and disabled the schedule after completing the practical.

### What I Learned

- What EventBridge Scheduler is.
- How rate-based scheduling works.
- How to create a daily schedule.
- How EventBridge invokes Lambda.
- Why Scheduler needs permission to invoke Lambda.

---

## Practical 11 – Monitoring Lambda Using CloudWatch

### Objective

After completing the Lambda automation, I wanted to understand how to monitor its execution.

For this, I used Amazon CloudWatch.

### Step 1: Open the Lambda Function

1. Opened AWS Lambda.
2. Selected `cost-optimization-ebs-snapshot`.
3. Opened the Monitor tab.

### Step 2: Understand CloudWatch Metrics

Lambda automatically sends execution metrics to CloudWatch.

I explored the following metrics:

| Metric | What It Shows |
|---|---|
| Invocations | How many times Lambda was executed |
| Duration | How much time Lambda took to execute |
| Error count | How many executions failed |
| Success rate | Percentage of successful executions |
| Throttles | Number of requests rejected because of concurrency limits |
| Concurrent executions | Number of executions running at the same time |

During my monitoring practical, I observed successful Lambda executions and zero errors at the displayed data points.

### Step 3: Open CloudWatch Logs

1. Opened the Lambda function.
2. Selected the Monitor tab.
3. Clicked View CloudWatch logs.
4. Opened the latest log stream.

### Step 4: Understand the Log Group

My Lambda function automatically created this log group:

```text
/aws/lambda/cost-optimization-ebs-snapshot
```

A log group contains log streams. Each log stream contains the logs generated by Lambda executions.

### CloudWatch Logging Structure

```text
Amazon CloudWatch
       |
       v
    Log Group
       |
       v
   Log Streams
       |
       v
    Log Events
```

### Step 5: Understand the Execution Logs

I observed logs similar to these:

```text
START RequestId

Starting EBS Snapshot Cost Optimization...

Total snapshots found: 1

Running EC2 instances: 1

Keeping snap-0ae2045482fcb8812:
Volume is attached to a running EC2 instance.

EBS Snapshot Cost Optimization completed.

END RequestId

REPORT RequestId
Duration: 993.87 ms
Memory Size: 128 MB
```

### Understanding the Log Messages

| Log Message | Meaning |
|---|---|
| START | Lambda execution started |
| Starting... | My Python code started running |
| Total snapshots found | Number of snapshots retrieved |
| Running EC2 instances | Number of running instances retrieved |
| Keeping snapshot | Snapshot was not selected for cleanup |
| Completed | My function finished its main execution |
| END | Lambda execution ended |
| REPORT | Shows execution time and memory information |

### Result

I successfully monitored my Lambda function using CloudWatch metrics and logs.

### What I Learned

- What CloudWatch is.
- How Lambda sends logs to CloudWatch.
- What log groups and log streams are.
- How to read Lambda execution logs.
- How to check execution time and errors.

---

# 8. Complete Python Code

This is the complete Python code I used in my Lambda function.

It includes:

- Retrieving EBS snapshots.
- Retrieving running EC2 instances.
- Retrieving EBS volumes.
- Checking snapshot age.
- Checking volume attachment.
- Checking the allowlist.
- Dry-run mode.
- Actual snapshot deletion.
- Exception handling.

```python
import boto3
from datetime import datetime, timezone, timedelta
from botocore.exceptions import ClientError

# --------------------------------------------------
# CONFIGURATION
# --------------------------------------------------

DRY_RUN = True

# Set to 0 for our practical testing.
# For real usage, change this to 30 or your retention policy.
MIN_AGE_DAYS = 0

# Only approved snapshots are allowed to be deleted.
ALLOWED_SNAPSHOT_IDS = {
    "snap-0916dd170bc1e3486"
}

# --------------------------------------------------
# AWS CLIENT
# --------------------------------------------------

ec2 = boto3.client("ec2")

# --------------------------------------------------
# MAIN FUNCTION
# --------------------------------------------------

def lambda_handler(event, context):

    print("Starting EBS Snapshot Cost Optimization...")

    try:

        # Get all EBS snapshots owned by this account
        snapshots = []

        paginator = ec2.get_paginator("describe_snapshots")

        for page in paginator.paginate(OwnerIds=["self"]):
            snapshots.extend(page["Snapshots"])

        print(f"Total snapshots found: {len(snapshots)}")

        # Get all running EC2 instances
        active_instance_ids = set()

        paginator = ec2.get_paginator("describe_instances")

        for page in paginator.paginate(
            Filters=[
                {
                    "Name": "instance-state-name",
                    "Values": ["running"]
                }
            ]
        ):
            for reservation in page["Reservations"]:
                for instance in reservation["Instances"]:
                    active_instance_ids.add(instance["InstanceId"])

        print(f"Running EC2 instances: {len(active_instance_ids)}")

        # Get all EBS volumes
        volumes = {}

        paginator = ec2.get_paginator("describe_volumes")

        for page in paginator.paginate():
            for volume in page["Volumes"]:
                volumes[volume["VolumeId"]] = volume

        # Calculate snapshot age threshold
        cutoff_date = datetime.now(timezone.utc) - timedelta(
            days=MIN_AGE_DAYS
        )

        # --------------------------------------------------
        # CHECK EACH SNAPSHOT
        # --------------------------------------------------

        for snapshot in snapshots:

            snapshot_id = snapshot["SnapshotId"]
            volume_id = snapshot.get("VolumeId")
            start_time = snapshot["StartTime"]

            # Check snapshot age
            if start_time > cutoff_date:
                print(
                    f"Keeping {snapshot_id}: "
                    "Snapshot is newer than the minimum age."
                )
                continue

            # Check whether the original volume exists
            volume = volumes.get(volume_id)

            if volume is None:

                print(
                    f"Snapshot {snapshot_id}: "
                    "Associated volume not found."
                )

                stale_snapshot = True

            else:

                attachments = volume.get("Attachments", [])

                # Check whether volume is attached to a running instance
                attached_to_running_instance = any(
                    attachment["InstanceId"] in active_instance_ids
                    for attachment in attachments
                )

                if attached_to_running_instance:

                    print(
                        f"Keeping {snapshot_id}: "
                        "Volume is attached to a running EC2 instance."
                    )

                    continue

                else:

                    print(
                        f"Snapshot {snapshot_id}: "
                        "Volume is not attached to a running EC2 instance."
                    )

                    stale_snapshot = True

            # --------------------------------------------------
            # SAFETY ALLOWLIST
            # --------------------------------------------------

            if stale_snapshot:

                if snapshot_id not in ALLOWED_SNAPSHOT_IDS:

                    print(
                        f"Skipping {snapshot_id}: "
                        "Not in the deletion allowlist."
                    )

                    continue

                # --------------------------------------------------
                # DRY RUN OR ACTUAL DELETION
                # --------------------------------------------------

                if DRY_RUN:

                    print(
                        f"[DRY RUN] Approved for deletion: {snapshot_id}"
                    )

                else:

                    try:

                        ec2.delete_snapshot(
                            SnapshotId=snapshot_id
                        )

                        print(
                            f"Deleted EBS snapshot: {snapshot_id}"
                        )

                    except ClientError as e:

                        print(
                            f"Error deleting snapshot {snapshot_id}: {e}"
                        )

        print("EBS Snapshot Cost Optimization completed.")

    except ClientError as e:

        print(f"AWS API Error: {e}")
        raise

    except Exception as e:

        print(f"Unexpected Error: {e}")
        raise
```

---

# 9. Challenges I Faced

During this project, I learned how to handle different AWS configuration and permission issues.

| Challenge | How I Solved It |
|---|---|
| Lambda execution timeout | Increased the Lambda timeout |
| Missing snapshot permissions | Added `ec2:DescribeSnapshots` |
| Missing EC2 permissions | Added `ec2:DescribeInstances` |
| Missing volume permissions | Added `ec2:DescribeVolumes` |
| Snapshot deletion permission error | Added `ec2:DeleteSnapshot` |
| Identifying snapshots with deleted volumes | Compared snapshot VolumeIds with the existing EBS volumes |
| Avoiding accidental deletion | Implemented dry-run mode and an allowlist |

These practicals helped me understand how AWS permissions, Python code and AWS services work together.

---

# 10. Important Things to Improve Before Production

This project helped me understand the basic automation process. Before using the same approach in a real production environment, I would improve a few things.

### 1. Protect Volumes Attached to Stopped Instances

My current code checks whether a volume is attached to a running EC2 instance.

A volume attached to a stopped EC2 instance could be incorrectly considered eligible for cleanup.

I would improve the logic to protect volumes attached to instances in all relevant states.

### 2. Add a Retention Policy

Some snapshots may still be needed for backups or recovery.

I would define a retention policy before deleting snapshots.

### 3. Use Resource Tags

I could use tags to identify snapshots approved for cleanup.

Example:

```text
Environment = Testing
CleanupApproved = True
```

### 4. Follow Least-Privilege IAM

My learning policy uses `Resource: "*"`.

For production, I would review the permissions and restrict access wherever supported.

### 5. Keep Dry-Run Testing

I would always test the cleanup logic before allowing actual deletion.

### 6. Configure Monitoring Alerts

I could configure CloudWatch alarms and notifications to identify failed executions.

---

# 11. Project Outcome

Through this project, I successfully built an AWS EBS Snapshot Cost Optimization automation using AWS Lambda, Python and Boto3.

I completed the following:

- Created an EC2 instance and EBS snapshots.
- Created a Lambda function using Python.
- Configured IAM permissions.
- Retrieved EC2 instances, EBS volumes and snapshots using Boto3.
- Checked snapshot age and volume information.
- Identified snapshots whose associated volumes were missing or not attached to running instances.
- Implemented dry-run mode.
- Implemented an allowlist.
- Successfully deleted the approved test snapshot.
- Configured daily Lambda execution using EventBridge Scheduler.
- Monitored Lambda execution using CloudWatch.

I also disabled the EventBridge schedule after completing the practicals and left Lambda in dry-run mode.

The original snapshot associated with my running EC2 instance was preserved.

---

# 12. Interview Questions and Answers

### 1. What is the main purpose of your project?

The main purpose of my project is to identify potentially unused EBS snapshots and automate their cleanup using AWS Lambda and Python.

### 2. Why did you use AWS Lambda?

I used AWS Lambda because it allows me to run my Python code without managing a server.

### 3. What is Boto3?

Boto3 is the AWS SDK for Python. I used it to communicate with AWS services and retrieve or manage resources.

### 4. Why did you use EventBridge Scheduler?

I used EventBridge Scheduler to configure automatic execution of my Lambda function based on a daily schedule.

### 5. Why did you use IAM?

I used IAM to provide my Lambda function with the permissions required to retrieve EC2 and EBS information and delete approved snapshots.

### 6. Why did you implement dry-run mode?

I implemented dry-run mode to check which snapshots were eligible for cleanup without actually deleting them.

### 7. What is the purpose of the allowlist?

I used an allowlist to make sure only the approved snapshot ID could proceed to the deletion logic.

### 8. How did you monitor Lambda execution?

I used Amazon CloudWatch to view execution logs and monitor metrics such as invocations, duration and errors.

### 9. What happens when an EC2 instance and its EBS volume are deleted?

The associated EBS snapshot can still remain in the AWS account because deleting an EC2 instance or volume does not automatically delete its snapshots.

### 10. Is your project production-ready?

My project demonstrates the basic automation workflow. Before production use, I would add stronger safety checks, retention policies, protection for stopped-instance volumes, resource tags and least-privilege IAM permissions.

---

# 13. Conclusion

This project gave me practical experience with AWS Lambda, Python, Boto3, IAM, EC2, EBS, EventBridge Scheduler and CloudWatch.

I learned how to retrieve AWS resources using Python, check their relationships, identify snapshots for cleanup and automate the process using Lambda.

I also understood why IAM permissions, dry-run testing and CloudWatch monitoring are important when working with AWS automation.

Overall, this project helped me understand how I can use AWS services and Python to automate repetitive cloud management tasks and reduce unnecessary resource costs.

---

**Project Title:** AWS Cloud Cost Optimization Using Lambda and Python

**Technologies Used:** AWS Lambda | Python | Boto3 | AWS IAM | Amazon EC2 | Amazon EBS | Amazon EventBridge Scheduler | Amazon CloudWatch
