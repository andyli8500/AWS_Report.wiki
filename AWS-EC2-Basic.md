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
The following line give the instance id:
```
curl http://169.254.169.254/latest/meta-data/instance-id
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

## Interact with AWS EC2 Using Python
Python uses [boto3](http://boto3.readthedocs.io/en/latest/reference/services/ec2.html#EC2.Client.describe_instances) for interacting with EC2 instances.

Add a single line to our `<test.py>` to enable logging for API calls to AWS, as below:
```
boto3.set_stream_logger(name='botocore')
```

## AWS EC2 SDK for Java
+ [AWS EC2 SDK JAVA](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/index.html)
+ [Logging AWS SDK for Java Calls](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/java-dg-logging.html)

Install Java Development Kit (JDK):
```shell
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt update; sudo apt install oracle-java8-installer
$ javac -version
javac 1.8.0_121
$ java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)
```

Then download AWS SDK:
```
$ cd ~
$ wget https://sdk-for-java.amazonwebservices.com/latest/aws-java-sdk.zip
$ sudo apt-get install zip
$ unzip aws-java-sdk.zip
```
**Note that**, you will get a different version number when you unzip aws-java-sdk.zip.

It is recommended that you put this CLASSPATH definition into your `.bashrc` by adding following line:
```
$ export CLASSPATH=~/aws-java-sdk-1.11.98/lib/aws-java-sdk-1.11.98.jar:~/aws-java-sdk-1.11.98/third-party/lib/*:.
```

Enable logging for debug purposes:
```
$ cd ~
$ wget http://apache.mirror.digitalpacific.com.au/logging/log4j/1.2.17/log4j-1.2.17.zip
$ unzip log4j-1.2.17.zip
$ export CLASSPATH=$CLASSPATH:~/apache-log4j-1.2.17/log4j-1.2.17.jar
```
Then we will need to have a file called `log4j.properties` in the same folder as your `TestEC2.java` and `TestEC2.class`, with the following content:
```
log4j.rootLogger=WARN, A1
log4j.appender.A1=org.apache.log4j.ConsoleAppender
log4j.appender.A1.layout=org.apache.log4j.PatternLayout
log4j.appender.A1.layout.ConversionPattern=%d [%t] %-5p %c -  %m%n
# Turn on DEBUG logging in com.amazonaws.request to log
# a summary of requests/responses with AWS request IDs
log4j.logger.com.amazonaws.request=DEBUG
```

## HM
develop a bash script, a Python script, and a Java application to create an AMI from a running EC2 instance, wait for the AMI to be available, launch an EC2 instance with the newly created AMI, wait for the newly launched EC2 instance to pass 2/2 health checks, then terminate the newly launched EC2 instance. Oh yes your code needs to be running from within the EC2 instance from which you will make the new AMI. :-)

1. Bash script
Install `jq` for formalizing the Jason string:
```
$ sudo apt-get install jq
```
Then, the `INSTANCEID` is differ on which instance is currently running.
```sh
#!/bin/bash

INSTANCEID="i-099e44d1f162cdfaa"
NAME="server3"
TYPE="t2.micro"

keyname="$(aws ec2 describe-instances --instance-ids i-099e44d1f162cdfaa | jq '.Reservations[] | .Instances[] | .KeyName')"
keyname=${keyname:1:-1}

security="$(aws ec2 describe-instances --instance-ids i-099e44d1f162cdfaa | jq '.Reservations[] | .Instances[] | .SecurityGroups[] | .GroupId')"
security=${security:1:-1}

# create image
ami="$(aws ec2 create-image --instance-id "$INSTANCEID" --name "$NAME" --no-reboot)"
ami_id="$(echo $ami | jq .ImageId)"
ami_id=${ami_id:1:-1}  # get rid of \"s
echo $ami_id

# check availability
echo "checking availability..."
aws ec2 wait image-available --image-ids $ami_id

echo "running instance..."
new=$(aws ec2 run-instances --image-id $ami_id --count 1 --instance-type $TYPE --key-name $keyname --security-group-ids $security)

new_id=$(echo $new | jq '.Instances[] | .InstanceId')
new_id=${new_id:1:-1}
echo $new_id

echo "checking new instance status..."
aws ec2 wait instance-status-ok --instance-ids $new_id
echo "passed"

echo "terminating new instance..."
echo $(aws ec2 terminate-instances --instance-ids $new_id | jq '.TerminatingInstances[] | .CurrentState | .Name')
```

2. Python script
```python
import boto3
#boto3.set_stream_logger(name='botocore')

instance_id = 'i-099e44d1f162cdfaa'
name = 'server1'
aws_region = 'ap-southeast-2'

# get the instance info 
client = boto3.client('ec2', aws_region)
instance_response = client.describe_instances(InstanceIds=[instance_id])

for resp in instance_response['Reservations']:
    for instance in resp['Instances']:
        keyname = instance['KeyName']

        for security in instance['SecurityGroups']:
            security_group = security['GroupId']
            break
        break
    break

# type of instance
instance_type = 't2.micro'

# create image
print 'creating ami...'
create = client.create_image(
    InstanceId=instance_id,
    Name=name,
    NoReboot=True
)

ami_id = create['ImageId']
print 'ami id:', ami_id

# wait for image availability
print 'waiting for availability'
available_waiter = client.get_waiter('image_available')
available_waiter.wait(ImageIds=[ami_id])

# run instance
print 'runing instance...'
run_instance = client.run_instances(
    ImageId=ami_id,
    MinCount=1,
    MaxCount=1,
    KeyName=keyname,
    SecurityGroupIds=[security_group],
    InstanceType=instance_type
)
new_instance_id = run_instance['Instances'][-1]['InstanceId']
print 'new running instance id:', new_instance_id

# check status
print 'checking status...'
status_waiter = client.get_waiter('instance_status_ok')
status_waiter.wait(InstanceIds=[new_instance_id])

# terminate instance after checks passed
print 'terminating...'
terminate_response = client.terminate_instances(InstanceIds=[new_instance_id])
for resp in  terminate_response['TerminatingInstances']:
    print resp['CurrentState']['Name']
```

3. Java
```
```