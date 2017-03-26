# AWS S3

## Elastic Load Balancing (ELB)
A classic Elastic Load Balancer routes each request independently to the registered instance with lowest load.
The session information can be accessed in the `/var/lib/php/sessions` of each instance.

### What is the purpose of specifying a security group for your ELB?
In EC2-Classic, Elastic Load Balancing uses the special source security group to ensure the instance receive traffic only from your the load balancer.

### ELB Sticky Session
The sticky session binds a user session to a particular instance which ensures all the requests from the user during the session are sent to the same instance.

The sticky session period can be signed to determine how long the load balancer should consistently route the requests to the same instance. This period is normally set to the same duration of the application session time (or timeouts). Otherwise, it can be created on your own.

### ELB Access Logs
Access logs capture detailed information about requests sent to the load balancer. Each log contains info such as the time received, client IP, latencies, request paths, and server responses. These logs can be used to analyze traffic patterns and to troubleshoot issues. 

No extra charge for access log.

The access logs use the following format:
```
bucket[/prefix]/AWSLogs/aws-account-id/elasticloadbalancing/region/yyyy/mm/dd/aws-account-id_elasticloadbalancing_region_load-balancer-name_end-time_ip-address_random-string.log
```

# HM
1. ### Write a bash script to list all the objects in your S3 bucket with over 1000 objects
```
aws s3 ls s3://jiaxi-training --recursive --human-readable --summarize
```
2. ### Write a Java program to delete all the test objects in your S3 bucket (without deleting the bucket itself)
Edit the following function into the previous `TestS3.java`.
```
public void deleteObjects(String bucket)
        {
                try
                {
                        System.out.println("Deleting S3 objects from: " + bucket);
                        ObjectListing object_listing = client.listObjects(bucket);
                        while(true)
                        {
                                for (Iterator<?> iterator = object_listing.getObjectSummaries().iterator(); iterator.hasNext();)
                                {
                                        S3ObjectSummary summary = (S3ObjectSummary) iterator.next();
                                        System.out.println("deleting " + summary.getKey());
                                        client.deleteObject(bucket, summary.getKey());
                                }

                                if (object_listing.isTruncated())
                                {
                                        object_listing = client.listNextBatchOfObjects(object_listing);
                                }
                                else
                                        break;
                        }


                } catch (Exception e)
                {
                        System.out.println(e.getMessage());
                }
        }

```
Then call the above function in the `main` method, where the args[0] is the name of the bucket you want to delete:
```
test.deleteObjects(args[0]);
```

3. ###
4. ### 