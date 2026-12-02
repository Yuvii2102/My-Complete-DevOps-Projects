# AWS Cloud Cost Optimization Using Lambda and Python ( Theory )

## 1. Introduction

Cloud cost optimization is an important responsibility of Cloud and DevOps Engineers. Organizations use cloud platforms like AWS to host applications, store data and manage infrastructure.

However, developers sometimes create cloud resources for testing or development purposes and forget to delete them after completing their work.

These unused resources continue to exist and may generate unnecessary costs.

To avoid this problem, organizations implement cloud cost optimization techniques to identify and manage unused resources.

In this project, we use **AWS Lambda, Python and Boto3** to identify and automatically delete unnecessary Amazon EBS snapshots based on predefined conditions.

## 2. Problem Statement

Consider a developer working on an application using AWS.

The developer performs the following activities:

1. Creates an EC2 instance.
2. Attaches an EBS volume to the instance.
3. Creates multiple EBS snapshots to back up important data.
4. Completes the development or testing work.
5. Deletes the EC2 instance and its associated EBS volume.

However, the developer forgets to delete the snapshots.

Even after deleting the EC2 instance and EBS volume, the snapshots can remain in the AWS account.

AWS continues charging for the snapshot storage.

When multiple developers create unnecessary resources, the organization's cloud expenses can increase significantly.

### Our Solution

We implement an automated system using AWS Lambda and Python that:

- Retrieves EC2 instances, EBS volumes and snapshots.
- Checks the relationships between these resources.
- Identifies snapshots that meet predefined stale-resource conditions.
- Deletes eligible snapshots automatically.
- Uses Amazon EventBridge to schedule execution.
- Uses Amazon CloudWatch to monitor execution logs.

## 3. Understanding Stale Resources

Stale resources are cloud resources that are no longer required but still exist in the cloud environment.

These resources may increase infrastructure costs unnecessarily.

Examples:

| AWS Resource | Example of Stale Resource |
|---|---|
| EC2 Instance | Unused EC2 instance |
| EBS Volume | Unattached EBS volume |
| EBS Snapshot | Snapshot whose backup is no longer required |
| S3 Bucket | Unused bucket containing unnecessary data |
| RDS | Database instance no longer required |

In this project, we focus on identifying stale EBS snapshots.

## 4. Understanding EBS Volumes and Snapshots

Before understanding the automation, we need to understand two important AWS concepts.

### 4.1 Amazon EBS Volume

Amazon Elastic Block Store (EBS) provides persistent block storage for EC2 instances.

It works like a hard disk attached to a computer.

An EBS volume can store:

- Operating system files.
- Application files.
- Configuration files.
- Other application data.

**Example:**

- EC2 Instance = Computer
- EBS Volume = Hard Disk

### 4.2 Amazon EBS Snapshot

An EBS snapshot is a point-in-time backup of an EBS volume.

It allows us to preserve the data stored in a volume and restore it when required.

For example, if an EBS volume contains important application data, we can create a snapshot as a backup.

The snapshot can later be used to create another EBS volume.

**Remember:**

- EBS Volume = Storage
- EBS Snapshot = Backup of that storage

### 4.3 Relationship Between EC2, EBS and Snapshots

The relationship works as follows:

1. An EC2 instance uses an EBS volume.
2. The EBS volume stores application data.
3. We create snapshots of the EBS volume for backup purposes.
4. Snapshots can be used to restore data or create new volumes.

**Important:** EBS snapshots are independent resources. Deleting an EC2 instance or its EBS volume does not automatically delete the snapshots.

This is the main problem addressed by our project.

## 5. Project Requirements and Identification Logic

Our automation checks the relationship between EC2 instances, EBS volumes and EBS snapshots.

The project considers the following scenarios.

### Scenario 1: Snapshot Without an Existing Volume

A snapshot exists, but its associated EBS volume no longer exists.

If the snapshot is no longer required for backup or recovery, it can be identified for deletion.

### Scenario 2: Snapshot Belongs to an Unattached Volume

A snapshot belongs to an existing EBS volume, but that volume is not attached to an active EC2 instance.

Our project identifies this snapshot as unnecessary and deletes it according to the implemented conditions.

### Scenario 3: Snapshot Belongs to an Active EC2 Instance

A snapshot belongs to an EBS volume that is attached to an active EC2 instance.

Our automation keeps this snapshot.

### Example

Suppose AWS contains the following resources:

| Resource | Status |
|---|---|
| EC2 Instance A | Running |
| EC2 Instance B | Terminated |
| Volume A | Attached to Instance A |
| Volume B | Unattached |
| Snapshot A | Belongs to Volume A |
| Snapshot B | Belongs to Volume B |
| Snapshot C | Original volume deleted |

Expected decisions:

| Snapshot | Action | Reason |
|---|---|---|
| Snapshot A | Keep | Volume is attached to a running EC2 instance |
| Snapshot B | Delete | Volume is not attached to an active EC2 instance |
| Snapshot C | Delete | Associated volume no longer exists |

**Note:** An unattached volume or old snapshot is not automatically useless in a real organization. Production environments should implement retention policies, backup requirements and approval mechanisms before deleting resources.

## 6. AWS Services and Technologies Used

The project uses the following AWS services and technologies.

### 6.1 AWS Lambda

AWS Lambda is a serverless computing service that allows us to execute code without managing servers.

**Purpose in this project:**

- Executes our Python automation code.
- Retrieves AWS resource information.
- Identifies unnecessary snapshots.
- Deletes eligible snapshots.

### 6.2 Python

Python is the programming language used to develop the automation logic.

**Purpose in this project:**

- Processes AWS resource information.
- Checks snapshot and volume relationships.
- Identifies stale snapshots.
- Performs conditional deletion.

### 6.3 Boto3

Boto3 is the AWS SDK for Python.

It allows Python applications to communicate with AWS services through AWS APIs.

**Purpose in this project:**

We use Boto3 to interact with EC2 and EBS resources.

Important operations:

| Boto3 Operation | Purpose |
|---|---|
| `describe_instances()` | Retrieves EC2 instance information |
| `describe_volumes()` | Retrieves EBS volume information |
| `describe_snapshots()` | Retrieves EBS snapshot information |
| `delete_snapshot()` | Deletes an EBS snapshot |

### 6.4 AWS IAM

IAM stands for Identity and Access Management.

It controls access to AWS resources by defining permissions.

Our Lambda function requires an IAM execution role to perform the necessary operations.

Important permissions:

| IAM Permission | Purpose |
|---|---|
| `ec2:DescribeInstances` | Retrieves EC2 instance information |
| `ec2:DescribeVolumes` | Retrieves EBS volume information |
| `ec2:DescribeSnapshots` | Retrieves snapshot information |
| `ec2:DeleteSnapshot` | Deletes eligible snapshots |

**Least Privilege Principle:**

We should provide only the permissions required for the Lambda function to perform its task.

This helps improve security and prevents unnecessary access to AWS resources.

### 6.5 Amazon EventBridge

Amazon EventBridge is an event-driven service that can trigger AWS services based on events or schedules.

**Purpose in this project:**

We use EventBridge to schedule the Lambda function.

For example, we can configure it to execute the automation once every day without manually triggering the function.

### 6.6 Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and logging service.

**Purpose in this project:**

- Monitors Lambda executions.
- Stores execution logs.
- Helps identify Python errors.
- Helps troubleshoot permission and timeout issues.

## 7. Project Architecture

The architecture consists of the following components:

1. Amazon EventBridge
2. AWS Lambda
3. Python
4. Boto3
5. AWS EC2 and EBS
6. AWS IAM
7. Amazon CloudWatch

### Architecture Flow

**Amazon EventBridge**

Triggers the Lambda function based on a configured schedule.

↓

**AWS Lambda**

Executes the Python automation code.

↓

**Python + Boto3**

Communicates with AWS APIs and retrieves resource information.

↓

**EC2 + EBS Volumes + EBS Snapshots**

Provides information about existing infrastructure resources.

↓

**Identify Stale Snapshots**

Checks resource relationships and identifies snapshots that meet the deletion conditions.

↓

**Delete Eligible Snapshots**

Deletes the identified snapshots using the Boto3 API.

↓

**Amazon CloudWatch**

Stores execution logs and helps monitor the automation.

**IAM Execution Role:** Provides the required permissions to the Lambda function throughout the process.

## 8. Working Flow of the Project

The complete project works through the following steps.

### Step 1: Create AWS Resources

Create an EC2 instance and identify its associated EBS volume.

Create an EBS snapshot from the volume to understand the relationship between the resources.

### Step 2: Create a Lambda Function

Create an AWS Lambda function using Python as the runtime.

This function will contain our automation logic.

### Step 3: Import Boto3

Use the Boto3 library to communicate with AWS services.

Create an EC2 client and retrieve the required resource information.

### Step 4: Fetch AWS Resource Information

Retrieve information about:

- Running EC2 instances.
- Existing EBS volumes.
- Existing EBS snapshots.

### Step 5: Identify Active EC2 Instances

Extract the instance IDs of running EC2 instances and store them in a Python set.

This information helps identify whether an EBS volume is attached to an active instance.

### Step 6: Identify Stale Snapshots

Check each snapshot and verify:

- Whether an associated volume exists.
- Whether the volume is attached to an active EC2 instance.
- Whether the snapshot meets the project's deletion conditions.

### Step 7: Delete Eligible Snapshots

Use the Boto3 `delete_snapshot()` operation to delete snapshots identified as stale.

### Step 8: Monitor Execution

Use Amazon CloudWatch Logs to monitor Lambda execution and troubleshoot errors.

### Step 9: Schedule Automation

Configure Amazon EventBridge to trigger the Lambda function automatically based on a schedule.

## 9. Python Concepts Used

The project also helps us understand some important Python concepts.

### 9.1 Sets

A Python set stores unique values.

In our project, we use a set to store the IDs of active EC2 instances.

Example:

```python
active_instance_ids = {
    "i-12345",
    "i-67890"
}
```

This helps us check whether an EC2 instance ID belongs to an active instance.

### 9.2 For Loops

For loops are used to iterate through resource information.

For example, we can iterate through the snapshots retrieved from AWS and check each snapshot individually.

### 9.3 Conditional Statements

Conditional statements help us make decisions based on snapshot and volume relationships.

For example:

- If the associated volume does not exist, the snapshot can be considered for deletion.
- If the volume is not attached to an active EC2 instance, the snapshot can be considered for deletion.
- Otherwise, the snapshot is retained.

### 9.4 Try-Except

Python's try-except mechanism helps handle exceptions during execution.

For example, when checking an associated volume that no longer exists, we can handle the resulting error and continue processing.

This prevents certain resource-related errors from unnecessarily stopping the entire automation.

## 10. Challenges Faced During Implementation

During implementation, we encountered several issues.

| Challenge | Solution |
|---|---|
| Lambda execution timed out | Increased the configured execution timeout |
| Missing snapshot permissions | Added `ec2:DescribeSnapshots` |
| Missing EC2 permissions | Added `ec2:DescribeInstances` |
| Missing volume permissions | Added `ec2:DescribeVolumes` |
| Snapshot deletion permission error | Added `ec2:DeleteSnapshot` |

These challenges helped us understand Lambda execution settings and IAM permissions.

## 11. Real-World Applications

The same cost optimization approach can be extended to other AWS resources.

| AWS Resource | Possible Optimization |
|---|---|
| EBS Snapshots | Identify snapshots that have passed retention requirements |
| EBS Volumes | Identify unused unattached volumes |
| EC2 Instances | Identify idle or unnecessary instances |
| S3 Buckets | Apply lifecycle policies to manage storage costs |
| RDS | Identify unused database instances |
| EKS | Review unnecessary clusters and associated resources |

These are possible extensions of the project and are not all implemented in the current version.

## 12. Benefits of the Project

- Reduces unnecessary AWS storage expenses.
- Automates repetitive cloud administration tasks.
- Reduces manual monitoring efforts.
- Improves AWS resource management.
- Demonstrates serverless automation.
- Helps understand Python-based AWS automation.
- Provides practical experience with IAM permissions and CloudWatch monitoring.

## 13. Important Interview Questions

### Q1. What is cloud cost optimization?

Cloud cost optimization is the process of managing cloud resources efficiently to reduce unnecessary expenses while maintaining the required performance and availability.

### Q2. What are stale resources?

Stale resources are cloud resources that are no longer required but still exist in the cloud environment and may generate unnecessary costs.

### Q3. What is AWS Lambda?

AWS Lambda is a serverless computing service that allows us to execute code without managing the underlying servers.

### Q4. What is Boto3?

Boto3 is the AWS SDK for Python. It allows Python programs to interact with AWS services through APIs.

### Q5. What is an EBS snapshot?

An EBS snapshot is a point-in-time backup of an EBS volume that can be used to restore data or create another volume.

### Q6. Why did you use IAM roles?

We used an IAM execution role to provide the Lambda function with the permissions required to retrieve AWS resource information and delete eligible snapshots.

### Q7. Why did you use EventBridge?

We used EventBridge to schedule the Lambda function so that the automation could execute periodically without manual intervention.

### Q8. Why did you use CloudWatch?

We used CloudWatch to monitor Lambda executions, view logs and troubleshoot errors.

### Q9. What happens when an EC2 instance and its EBS volume are deleted?

The associated EBS snapshots can remain in the AWS account because deleting an instance or volume does not automatically delete its snapshots.

### Q10. How can you prevent accidental deletion of important snapshots?

We can implement age-based retention policies, resource tags, backup requirements, dry-run reports and approval mechanisms before deletion.

## 14. Conclusion

Through this project, we understand how AWS services can be combined to automate cloud cost optimization.

We use AWS Lambda to execute Python code, Boto3 to communicate with AWS APIs, IAM to manage permissions, EventBridge to schedule automation and CloudWatch to monitor execution.

The project demonstrates how Cloud and DevOps Engineers can automate repetitive infrastructure management tasks and help organizations manage their AWS resources more efficiently.

---

**Technologies Used:** AWS Lambda, Amazon EC2, Amazon EBS, Python, Boto3, AWS IAM, Amazon EventBridge and Amazon CloudWatch.
