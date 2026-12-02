# AWS Cloud Cost Optimization using Lambda and Python

## 1. Project Overview

### Introduction

In AWS, managing cloud resources and controlling unnecessary costs are important parts of cloud management.

While working with AWS, I learned that resources created for testing and development can sometimes remain unused even after their purpose is completed.

One example is **Amazon EBS Snapshots**.

EBS snapshots are backups of EBS volumes. They help us restore data when required. However, snapshots that are no longer needed can continue to incur storage costs.

To understand how we can automate this process, I built an **AWS Cloud Cost Optimization project using AWS Lambda, Python and Boto3**.

In this project, I created a Lambda function that retrieves EBS snapshots, checks their associated volumes and identifies snapshots that meet my cleanup conditions.

I also implemented dry-run mode and an allowlist to control snapshot deletion. Finally, I configured Amazon EventBridge Scheduler for daily execution and used Amazon CloudWatch to monitor Lambda execution.

### Project Objectives

- Automate EBS snapshot cleanup using AWS Lambda.
- Retrieve EC2 instances, EBS volumes and snapshots using Boto3.
- Check snapshot age and associated volume information.
- Identify snapshots whose associated volumes are missing or not attached to running EC2 instances.
- Implement dry-run mode to test the cleanup process safely.
- Use an allowlist to control which snapshots can be deleted.
- Schedule automatic Lambda execution using EventBridge Scheduler.
- Monitor Lambda execution using CloudWatch.

---

## 2. AWS Services and Technologies Used

| Service / Technology | How I Used It |
|---|---|
| AWS EC2 | Created a test EC2 instance |
| Amazon EBS | Created and managed EBS volumes |
| EBS Snapshots | Created and tested volume backups |
| AWS Lambda | Executed the cleanup automation |
| Python | Wrote the automation logic |
| Boto3 | Interacted with AWS services using Python |
| AWS IAM | Configured permissions for Lambda |
| Amazon EventBridge Scheduler | Configured daily Lambda execution |
| Amazon CloudWatch | Monitored execution logs and metrics |

---

## 3. Project Architecture

The following diagram represents the complete architecture of my project.

![AWS Cloud Cost Optimization Architecture](architecture-diagram.png)

### Architecture Workflow

1. Amazon EventBridge Scheduler invokes my Lambda function according to the configured daily schedule.
2. I can also invoke the Lambda function manually from the AWS Console for testing.
3. AWS Lambda executes my Python code using Boto3.
4. IAM provides the permissions required to retrieve EC2 and EBS information and delete approved snapshots.
5. My Lambda function retrieves EBS snapshots, running EC2 instances and EBS volumes.
6. Python checks snapshot age and associated volume information.
7. The function checks whether the snapshot ID is included in the allowlist.
8. If dry-run mode is enabled, the function logs eligible snapshots without deleting them.
9. If dry-run mode is disabled, an approved snapshot can be deleted.
10. Amazon CloudWatch stores execution logs and monitoring metrics.

---

# 4. Practical Implementation

## Practical 1 – Creating an EC2 Instance and EBS Snapshot

### Objective

I created an EC2 instance with an attached EBS volume and generated a snapshot of that volume.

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
| AWS Region | US East (N. Virginia) – `us-east-1` |

After reviewing the configuration, I launched the instance.

### Step 3: Create an EBS Snapshot

1. Opened EC2.
2. Navigated to Elastic Block Store → Volumes.
3. Located the volume attached to my test EC2 instance.
4. Selected the volume.
5. Clicked Actions → Create snapshot.
6. Entered the snapshot name:

```text
cost-optimization-test-snapshot
```

7. Created the snapshot.

### Result

I successfully created an EC2 instance with an attached EBS volume and generated its snapshot.

**What I Learned**

- How EC2 instances work.
- How EBS volumes are attached to EC2 instances.
- How to create EBS snapshots.
- How snapshots are used for backups.

---

## Practical 2 – Creating an AWS Lambda Function

### Objective

I created an AWS Lambda function that would execute my Python-based snapshot cleanup automation.

### Step 1: Open AWS Lambda

1. Searched for AWS Lambda in the AWS Console.
2. Opened Lambda.
3. Clicked Create function.
4. Selected Author from scratch.

### Step 2: Configure the Function

I used the following configuration:

| Setting | Value |
|---|---|
| Function name | `cost-optimization-ebs-snapshot` |
| Runtime | Python 3.15 |
| Architecture | Default |
| Execution role | Created a new role with basic Lambda permissions |

### Step 3: Configure Function Settings

After creating the function:

1. Opened the Lambda function.
2. Navigated to Configuration.
3. Opened General configuration.
4. Clicked Edit.

I configured:

- Memory: 128 MB
- Timeout: 30 seconds

Then I saved the configuration.

### Result

I successfully created my AWS Lambda function.

**What I Learned**

- What AWS Lambda is.
- How serverless functions work.
- How to create a Lambda function.
- How to configure Lambda memory and timeout.

---

## Practical 3 – Configuring IAM Permissions

### Objective

I configured IAM permissions to allow my Lambda function to retrieve EC2 and EBS information and delete approved snapshots.

### Step 1: Open IAM

1. Searched for IAM.
2. Opened IAM.
3. Navigated to Policies.
4. Clicked Create policy.
5. Selected the JSON editor.

### Step 2: Create a Custom IAM Policy

I created a custom policy named:

```text
CostOptimization-EBSSnapshot-Policy
```

I added the following JSON policy:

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

I reviewed the policy and created it.

### Step 3: Attach the Policy to the Lambda Execution Role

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

This allowed Lambda to write execution logs to CloudWatch.

### IAM Permissions Explanation

| Permission | Purpose |
|---|---|
| `ec2:DescribeInstances` | Retrieves EC2 instance information |
| `ec2:DescribeVolumes` | Retrieves EBS volume information |
| `ec2:DescribeSnapshots` | Retrieves EBS snapshot information |
| `ec2:DeleteSnapshot` | Deletes an approved EBS snapshot |

### Result

I successfully created a custom IAM policy and attached it to my Lambda execution role.

**What I Learned**

- What IAM is.
- What IAM roles and policies are.
- How Lambda uses an execution role.
- How AWS permissions control access to resources.

---

## Practical 4 – Writing Python Code Using Boto3

### Objective

I started implementing the Python logic required to retrieve AWS resources and identify potentially unused EBS snapshots.

### Step 1: Open the Lambda Function

1. Opened AWS Lambda.
2. Selected `cost-optimization-ebs-snapshot`.
3. Opened the Code section.
4. Selected the Python file.

### Step 2: Understand Boto3

Boto3 is the AWS SDK for Python. It allows Python applications to communicate with AWS services programmatically.

For example:

```python
import boto3

ec2 = boto3.client("ec2")
```

Here:

- `boto3` imports the AWS SDK.
- `client("ec2")` creates an EC2 service client.
- The client allows Python to interact with EC2 and EBS APIs.

### Python Concepts Used

| Concept | How I Used It |
|---|---|
| Variables | Stored configuration values |
| Sets | Stored running EC2 instance IDs |
| Dictionaries | Stored EBS volume information |
| Loops | Iterated through AWS resources |
| Conditional statements | Checked cleanup conditions |
| Functions | Organized the Lambda execution |
| Exception handling | Handled AWS API errors |
| Boto3 | Communicated with AWS services |

### Result

I understood the Python concepts required for the project and how Boto3 interacts with AWS services.

---

## Practical 5 – Testing the Lambda Function

### Objective

I tested my Lambda function to verify that it could execute and retrieve AWS resource information.

### Step 1: Create a Test Event

1. Opened the Lambda function.
2. Clicked Test.
3. Selected Create new event.
4. Entered the event name:

```text
hello-world
```

5. Used the following JSON:

```json
{}
```

6. Saved the test event.

### Step 2: Execute the Function

I clicked Test to execute the Lambda function.

### Expected Output

```text
Total snapshots found: 1
Running EC2 instances: 1
Snapshot is newer than the minimum age.
EBS Snapshot Cost Optimization completed.
```

The exact output depends on the AWS resources and snapshot age at execution time.

### Result

My Lambda function executed successfully.

I verified that Boto3 could communicate with EC2 and that the configured IAM permissions were working.

---

## Practical 6 – Creating an Unattached EBS Volume and Snapshot

### Objective

I created a separate EBS volume and snapshot to test what happens when the original volume is deleted but its snapshot still exists.

### Step 1: Create an EBS Volume

1. Opened EC2.
2. Navigated to Elastic Block Store → Volumes.
3. Clicked Create volume.

I used the following configuration:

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
3. Entered the snapshot name:

```text
cost-optimization-test-unattached-snapshot
```

4. Created the snapshot.

### Step 3: Delete the Test Volume

After confirming that the snapshot was created:

1. Returned to the Volumes section.
2. Selected the separate 1 GiB test volume.
3. Clicked Actions → Delete volume.
4. Confirmed the deletion.

I kept the snapshot.

### Why I Did This

I wanted to create a scenario where the EBS snapshot still existed but its original volume was no longer available.

This helped me test whether my Lambda function could identify the missing-volume condition.

### Result

I successfully created the test snapshot and deleted its original EBS volume.

---

## Practical 7 – Implementing Dry-Run Mode

### Objective

I implemented dry-run mode to identify snapshots eligible for cleanup without actually deleting them.

### Step 1: Configure the Variables

I added the following variables near the beginning of my Lambda code:

```python
DRY_RUN = True

MIN_AGE_DAYS = 0
```

### Understanding the Variables

**DRY_RUN**

- `True` – Identifies and logs eligible snapshots without deleting them.
- `False` – Allows the deletion logic to execute for approved snapshots.

**MIN_AGE_DAYS**

Defines the minimum snapshot age required for cleanup.

For this practical, I used `0` to test the logic immediately.

### Step 2: Deploy and Test

1. Updated my Lambda code.
2. Kept `DRY_RUN = True`.
3. Set `MIN_AGE_DAYS = 0`.
4. Clicked Deploy.
5. Clicked Test.

### Expected Output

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

My Lambda function successfully identified the test snapshot without deleting it.

**What I Learned**

- What dry-run mode is.
- Why we should test deletion logic before executing it.
- How to validate cleanup operations safely.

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

Now the snapshot still existed, but its original volume could not be found in the EBS volume list.

### Step 2: Execute the Lambda Function

I kept the following configuration:

```python
DRY_RUN = True
MIN_AGE_DAYS = 0
```

Then I deployed and executed the function.

### Expected Output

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

1. Retrieved all EBS snapshots.
2. Retrieved all existing EBS volumes.
3. Compared the snapshot's VolumeId with the available EBS volumes.
4. Identified the test snapshot whose original volume had been deleted.
5. Logged the snapshot as eligible for cleanup.

Since dry-run mode was enabled, no snapshot was deleted.

### Result

I successfully tested the missing-volume scenario.

---

## Practical 9 – Performing Actual EBS Snapshot Deletion

### Objective

I implemented an allowlist and used the Lambda function to delete only the approved test snapshot.

### Step 1: Understand the Allowlist

An allowlist is a collection of approved resource IDs.

In my project, I used an allowlist to ensure that only a specific test snapshot could proceed to the deletion logic.

I added:

```python
ALLOWED_SNAPSHOT_IDS = {
    "snap-0916dd170bc1e3486"
}
```

### Step 2: Add the Allowlist Check

I added the following condition:

```python
if snapshot_id not in ALLOWED_SNAPSHOT_IDS:

    print(
        f"Skipping {snapshot_id}: "
        "Not in the deletion allowlist."
    )

    continue
```

If a snapshot ID was not present in the allowlist, the function skipped it.

### Step 3: Add the Deletion Logic

I implemented the following logic:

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

### Step 4: Verify the Allowlist Using Dry-Run

Before performing actual deletion, I deployed the updated code and executed another dry-run test.

### Expected Output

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
- The test snapshot was approved.
- The allowlist was working.
- No deletion occurred during the dry-run test.

### Step 5: Enable Actual Deletion

After verifying the dry-run output, I changed:

```python
DRY_RUN = True
```

to:

```python
DRY_RUN = False
```

I kept the allowlist unchanged.

Then I clicked Deploy and executed the Lambda function.

### Actual Deletion Output

```text
Deleted EBS snapshot:
snap-0916dd170bc1e3486

EBS Snapshot Cost Optimization completed.
```

### Step 6: Verify Snapshot Deletion

1. Opened EC2.
2. Navigated to Elastic Block Store → Snapshots.
3. Refreshed the page.
4. Verified that the approved test snapshot was no longer listed.
5. Confirmed that my original snapshot remained.

### Result

I successfully deleted the approved test EBS snapshot using AWS Lambda and Boto3.

**What I Learned**

- How to delete EBS snapshots programmatically.
- Why allowlists are useful.
- How to implement controlled deletion logic.
- How to verify resource deletion from the AWS Console.

---

## Practical 10 – Automating Lambda Execution Using EventBridge Scheduler

### Objective

I configured Amazon EventBridge Scheduler to invoke my Lambda function automatically every day.

Until this practical, I was executing my Lambda function manually using the Test button.

Now I wanted to understand how AWS can automatically trigger Lambda based on a schedule.

### Step 1: Prepare the Lambda Function

Before configuring the schedule, I changed the Lambda configuration back to dry-run mode:

```python
DRY_RUN = True
```

This ensured that scheduled executions would identify eligible snapshots without deleting them.

### Step 2: Open Amazon EventBridge

1. Searched for Amazon EventBridge.
2. Opened EventBridge.
3. Navigated to Scheduler.
4. Selected Schedules.
5. Clicked Create schedule.

### Step 3: Configure Schedule Details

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
2. Chose AWS Lambda – Invoke.
3. Selected my Lambda function:

```text
cost-optimization-ebs-snapshot
```

4. Configured the payload:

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

### Step 6: Review and Create

I reviewed the schedule configuration and created the schedule.

### Step 7: Verify the Schedule

My created schedule was:

```text
daily-ebs-snapshot-cleanup
```

I verified the following configuration:

| Setting | Result |
|---|---|
| Schedule status | Enabled |
| Target service | AWS Lambda |
| Lambda function | `cost-optimization-ebs-snapshot` |
| Schedule group | default |
| Timezone | Asia/Calcutta |
| Action after completion | None |

### Step 8: Disable the Schedule After Testing

After completing the practical:

1. Opened EventBridge Scheduler.
2. Selected `daily-ebs-snapshot-cleanup`.
3. Clicked Disable.

I disabled the schedule to prevent unnecessary scheduled invocations after completing the learning exercise.

### Result

I successfully configured daily Lambda execution using Amazon EventBridge Scheduler and disabled the schedule during final cleanup.

**What I Learned**

- What Amazon EventBridge Scheduler is.
- How rate-based scheduling works.
- How to configure recurring schedules.
- How EventBridge invokes Lambda.
- How to configure a separate IAM role for Scheduler.

---

## Practical 11 – Monitoring Lambda Using Amazon CloudWatch

### Objective

I used Amazon CloudWatch to understand how Lambda execution logs and monitoring metrics are collected.

### Step 1: Open the Lambda Function

1. Opened AWS Lambda.
2. Selected `cost-optimization-ebs-snapshot`.
3. Opened the Monitor tab.

### Step 2: Understand CloudWatch Metrics

Lambda automatically sends runtime metrics to CloudWatch.

I explored the following metrics:

| Metric | Explanation |
|---|---|
| Invocations | Number of times the Lambda function was executed |
| Duration | Time taken by the function to execute |
| Error count | Number of failed executions |
| Success rate | Percentage of successful executions |
| Throttles | Number of requests rejected because of concurrency limits |
| Concurrent executions | Number of executions running at the same time |
| Recursive invocations | Tracks recursive invocation activity |

During my monitoring exercise, the CloudWatch dashboard showed successful Lambda executions and zero errors at the displayed data points.

### Step 3: Open CloudWatch Logs

1. Navigated to the Lambda function.
2. Opened the Monitor tab.
3. Clicked View CloudWatch logs.
4. Opened the latest log stream.

### Step 4: Understand Log Groups

My Lambda function automatically created the following log group:

```text
/aws/lambda/cost-optimization-ebs-snapshot
```

A log group contains log streams, and each log stream contains individual log events.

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

### Step 5: Understand Lambda Execution Logs

I observed execution logs similar to the following:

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

### Explanation of Log Messages

| Log message | Meaning |
|---|---|
| START | Lambda execution started |
| Starting... | Python code started running |
| Total snapshots found | Number of snapshots retrieved |
| Running EC2 instances | Number of running EC2 instances retrieved |
| Keeping snapshot | Snapshot was not selected for cleanup |
| Completed | Function finished its main execution |
| END | Lambda execution ended |
| REPORT | Displays execution duration and memory information |

### Result

I successfully monitored Lambda execution using CloudWatch metrics and logs.

**What I Learned**

- What Amazon CloudWatch is.
- How Lambda sends logs to CloudWatch.
- What log groups and log streams are.
- How to read Lambda execution logs.
- How to monitor invocation count, duration and errors.

---

# 5. Complete Python Code

Below is the final version of my Lambda function.

It includes:

- Boto3 EC2 client.
- Pagination for AWS resource retrieval.
- Snapshot age checking.
- EBS volume checking.
- Running EC2 instance checking.
- Allowlist protection.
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

# 6. Challenges I Faced and How I Solved Them

| Challenge | How I Solved It |
|---|---|
| Understanding the relationship between EBS volumes and snapshots | Created an EC2 instance, attached volume and snapshot |
| Configuring Lambda permissions | Created a custom IAM policy and attached it to the execution role |
| Retrieving AWS resources | Used Boto3 clients and paginators |
| Identifying snapshots with missing volumes | Compared snapshot VolumeIds with the retrieved EBS volumes |
| Avoiding accidental deletion | Implemented dry-run mode |
| Restricting deletion to approved resources | Implemented an allowlist |
| Automating Lambda execution | Configured EventBridge Scheduler |
| Monitoring execution | Used CloudWatch metrics and logs |

---

# 7. Important Production Considerations

This project demonstrates the core EBS snapshot cleanup workflow. Before using it in a production AWS account, I would improve the following areas.

### 1. Protect Volumes Attached to Stopped Instances

My current implementation checks whether a volume is attached to a running EC2 instance.

A volume attached to a stopped instance could be incorrectly considered eligible.

Production logic should explicitly protect volumes attached to EC2 instances in all relevant states.

### 2. Implement a Retention Policy

Some snapshots may still be required for:

- Backup and disaster recovery.
- Compliance requirements.
- Business continuity.
- Application recovery.

A snapshot should not be deleted only because its original volume is missing or appears unused.

### 3. Use Resource Tags

I can use resource tags to identify snapshots approved for cleanup.

For example:

```text
Environment = Testing
CleanupApproved = True
```

### 4. Restrict IAM Permissions

My learning policy uses `Resource: "*"`. In production, I would review the policy and follow least-privilege principles wherever supported.

### 5. Use Dry-Run Before Deletion

I would always validate the resources selected for deletion before enabling actual deletion.

### 6. Configure Monitoring and Alerts

CloudWatch alarms and notifications can help identify failed executions and unexpected behaviour.

---

# 8. Final Project Workflow

```text
Amazon EventBridge Scheduler
          |
          v
      AWS Lambda
          |
          v
     Python + Boto3
          |
          v
  Retrieve EBS Snapshots
          |
          v
  Retrieve EC2 Instances
          |
          v
   Retrieve EBS Volumes
          |
          v
   Check Snapshot Age
          |
          v
Check Volume and Instance Attachment
          |
          v
      Check Allowlist
          |
          v
       Check DRY_RUN
          |
       /        \
      /          \
    True         False
     |              |
     v              v
   Log Only    Delete Approved
               EBS Snapshot
       \          /
        \        /
          v
      CloudWatch
    Logs and Metrics
```

---

# 9. Project Outcome

Through this project, I successfully built an AWS EBS Snapshot Cost Optimization automation using AWS Lambda, Python and Boto3.

I implemented the following:

- Retrieved EC2 instances, EBS volumes and snapshots programmatically.
- Checked snapshot age and associated volume information.
- Identified snapshots whose associated volumes were missing or not attached to running EC2 instances.
- Implemented dry-run mode for safe testing.
- Implemented an allowlist to control snapshot deletion.
- Successfully deleted the approved test snapshot.
- Configured daily Lambda execution using Amazon EventBridge Scheduler.
- Monitored Lambda execution using Amazon CloudWatch.

The approved test snapshot was successfully deleted, while the original snapshot associated with my running EC2 instance was preserved.

---

# 10. Interview Questions and Answers

### 1. What is the main purpose of your project?

The main purpose of my project is to identify potentially unused EBS snapshots and automate their cleanup using AWS Lambda and Python.

### 2. Why did you use AWS Lambda?

I used AWS Lambda because it allows me to execute my cleanup code without managing a dedicated server.

### 3. Why did you use Boto3?

I used Boto3 because it allows Python applications to communicate with AWS services and retrieve or manage resources programmatically.

### 4. Why did you use EventBridge Scheduler?

I used EventBridge Scheduler to invoke my Lambda function automatically according to a configured daily schedule.

### 5. What is the purpose of IAM in your project?

I used IAM to provide my Lambda function with the permissions required to retrieve EC2 and EBS information and delete approved snapshots.

### 6. Why did you implement dry-run mode?

I implemented dry-run mode to verify which snapshots were eligible for cleanup without actually deleting them.

### 7. What is the purpose of the allowlist?

I used an allowlist to restrict deletion to explicitly approved snapshot IDs and provide an additional safety check.

### 8. How did you monitor Lambda execution?

I used Amazon CloudWatch to view execution logs and monitor metrics such as invocations, duration and errors.

### 9. What happens when the original EBS volume is deleted?

The snapshot can still exist even after its original volume is deleted. My function identifies this condition by comparing snapshot VolumeIds with the existing EBS volumes.

### 10. Is your project production-ready?

My project demonstrates the core automation workflow. Before production use, I would add stronger safeguards such as retention policies, protection for stopped-instance volumes, resource tagging, least-privilege IAM and monitoring alerts.

---

# 11. Conclusion

This project gave me practical experience with AWS Lambda, Python, Boto3, IAM, Amazon EC2, Amazon EBS, EventBridge Scheduler and CloudWatch.

I learned how to automate AWS resource management, identify potentially unused snapshots, implement controlled deletion logic and monitor serverless executions.

It also helped me understand how different AWS services work together to build a practical cloud automation solution.

**Project Title:** AWS Cloud Cost Optimization using Lambda and Python

**Technologies Used:** AWS Lambda | Python | Boto3 | IAM | EC2 | EBS | EventBridge Scheduler | CloudWatch
