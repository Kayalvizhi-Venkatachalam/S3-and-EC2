# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-
## NAME : Kayalvizhi V M
## REGISTER NUMBER : 212225040183
## Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2
instance in AWS.

## Procedure
a) Steps to Create a first S3 Bucket:

Step 1: Sign in to the AWS Management Console
Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service
In the console, type S3 in the search bar and select S3 to open the service
dashboard.
Step 3: Create Bucket
Click the Create bucket button.
Step 4: Configure Bucket Settings

• Bucket name: Choose a globally unique name.
• AWS Region: Select the region where you want to store your data.

Step 5: Object Ownership
Choose between:
▪ ACLs disabled (recommended) – Bucket owner has full control.
▪ ACLs enabled – Control access via access control lists.

Step 6: Block Public Access Settings
By default, all public access is blocked. Leave it as-is unless you need
public access.
Step 7: Bucket Versioning (optional)
Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional)
Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional)
Add tags, configure logging, etc.
Step 10: Create the Bucket
Click Create bucket at the bottom of the page.

b) i. Steps to launch an EC2 Instance

1. Go to the EC2 Dashboard in AWS Console.
2. Click on “Launch Instance”.
3. Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).
4. Select an instance type (e.g., t2.micro for Free Tier).



5. Create or choose a key pair for SSH access.
6. Configure network settings (use default VPC/subnet).
7. Configure storage (default root volume is fine).
8. Review the settings and click “Launch Instance”.
9. Wait for the instance to enter the running state.

c) Step 3: Connect to Your Instance

• Linux: Use SSH command with your .pem key.
• Windows: Use RDP with decrypted admin password.

d) Steps to Clean Up (Terminate the Instance)

1. Go to EC2 Instances.
2. Select your instance → Instance State → Terminate.

## Snap Shots:

## Snap Shot 1: Simple Storage Service (S3)

<img width="1862" height="881" alt="Screenshot 2026-12-08 090604" src="https://github.com/user-attachments/assets/a6038349-184a-49d6-84cd-aa646b70bb3d" />

<img width="1858" height="893" alt="Screenshot 2026-12-08 090750" src="https://github.com/user-attachments/assets/cd631b2c-780f-48c0-be2d-3edd2bc0e437" />


## Snap Shot 2: EC2 (Elastic Compute Cloud) – Instance

<img width="1862" height="907" alt="Screenshot 2026-12-08 091129" src="https://github.com/user-attachments/assets/6bf3f299-7136-492b-b65e-b414c66216d6" />

<img width="1865" height="912" alt="Screenshot 2026-12-08 091356" src="https://github.com/user-attachments/assets/d4b5f4c2-2b73-4e09-a279-af92d0924ecc" />


<img width="1857" height="910" alt="Screenshot 2026-12-08 091449" src="https://github.com/user-attachments/assets/7bcdeb53-1a4f-4285-b9a3-b2ca10624a14" />



## Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance
has been successfully created and launched in AWS
