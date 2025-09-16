RESPONSIBILITY MODEL EXPLANATION

The AWS Shared Responsibility Model defines the split of security duties between AWS and its customers. AWS is responsible for securing the cloud infrastructure itself, which includes the physical data centers, hardware, networking, and foundational services that run AWS. They ensure high availability, resilience, and compliance of the infrastructure, as well as protecting managed services like S3, EC2, and RDS at the infrastructure level.
On the other hand, the customer is responsible for security in the cloud. This means one must configure and manage access controls (IAM policies, roles, and permissions), secure ones operating systems and applications, patch software, encrypt data, and ensure network security settings like firewalls and security groups are correctly applied. Summarily, AWS keeps the cloud secure, but users are responsible for securing what they put in the cloud.



AWS Identity and Access Management (IAM) (The Assignment)
Steps Followed:
	Creation of an IAM user with programmatic access
	Creation of Group and attachment of access policy
	Created user was added to the Group created
	Custom policy was created to allow full access to S3 and limited access to EC2 instance
	The same custom policy was assigned to the group.
	A VM was setup on local machine, and AWS CLI was installed using command “aws configure” using the access key and secret of already created user. Thereafter, S3 bucket was created.
	Cloud Shell was launched on AWS to confirmed the bucket created can be seen.
	Finally, IAM role that allows S3 ReadWrite access was created. The role was then attached to a running EC2 instance.
	EC2 instance was connected to from the VM on the local machine, a file was uploaded to S3 bucket to confirm accessibility.


CHALLENGES FACED AND HOW IT WAS SUMMOUNTED 
The only challenge that was faced was during the time I connected to the EC2 instance. I was not able to run the ‘aws’ due to absence of aws installation. I could not use ordinary “apt install aws”. I had to use the following commands;

# Update system
sudo apt update

# Install required tools
sudo apt install -y unzip curl

# Download AWS CLI v2 installer
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

# Unzip installer
unzip awscliv2.zip

# Run installer
sudo ./aws/install

To confirm if aws is fully installed, I run; aws --version
