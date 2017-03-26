# AWS EC2 Basic

## Instance Metadata and User Data
Instance metadata is data about your instance that you can use to configure or manage the running instance. Instance metadata is divided into [categories](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html#instancedata-data-categories).

Also, [Running Commands on Your Linux Instance at Launch](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

## AWS CLI
Install AWS CLI in instances by using:
```bash
$ sudo apt-get update
$ sudo apt-get install python-pip
$ sudo pip install awscli
$ aws --version
aws-cli/1.11.55 Python/2.7.12 Linux/4.4.0-64-generic botocore/1.5.18
```
Be aware of the [Access Keys](https://aws.amazon.com/developers/access-keys/). Access keys are primarily used by AWS for two purposes:
+ Check who sent the API request.
+ Determine if that user is allowed to do what they're asking to do.

The frequent used [AWS EC2 CLI Commands](http://docs.aws.amazon.com/cli/latest/reference/ec2/) are:
+ describe-instances
+ reboot-instances
+ stop-instances
+ start-instances
+ create-image
+ describe-images
+ run-instances
+ ...

The API calls to create, modify, delete AWS resources are handled in an __asynchronous__ way. The EC2 services endpoint returns "200 OK" immediately, while sending the API call to the background for processing. If you want to create a bash script to automate the process of creating an AMI and launching a new EC2 instance with the newly created AMI, you might want to use a loop to describe-images until the newly created AMI becomes available.

## IAM Role
The AWS credentials (access key and secrete key) are stored in a text file, in clear text, in `.aws` folder. This is a security concern, because if a person has SSH access to the EC2 instance then he/she can easily copy your AWS credentials away. If you create an AMI and share your AMI with others, you might leak your AWS credentials without knowing that.

The solution is to associate an IAM Role to your EC2 instance instead of using a set of access key and secret key in clear text. See setup [IAM Roles for Amazon EC2](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) and [attach IAM Role to instances](https://aws.amazon.com/about-aws/whats-new/2017/02/new-attach-an-iam-role-to-your-existing-amazon-ec2-instance/)