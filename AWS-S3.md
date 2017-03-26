# AWS S3
S3 stores data as "objects" within resources called "buckets". You can store as many objects as you want within a bucket, and write, read, and delete objects in your bucket. The objects can be up to 5 terabytes in size.

+ [AWS CLI for S3](http://docs.aws.amazon.com/cli/latest/reference/s3/)
+ [AWS S3 SDK for Java](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/s3/AmazonS3Client.html)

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
```java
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
```java
test.deleteObjects(args[0]);
```

Option 2 (recommended): use [deleteObjects](http://docs.aws.amazon.com/AmazonS3/latest/dev/DeletingMultipleObjectsUsingJava.html) in the AWS S3 Java SDK.

3. ### Modify the code to limit the end user to upload image files only
Add the following lines in to the `upload.php` file.
```php
<?php
        $server   = $_SERVER['SERVER_ADDR'];
        session_start();
        $session_id = session_id();
        if (!isset($_SESSION['marker']))
        {
                $_SESSION['marker'] = $server . ' - ' . time();
        }

        require 'aws.phar';
        $s3 = new Aws\S3\S3Client(['version' => 'latest','region'  => 'us-east-1']);
        $bucket = 'jiaxi-training';

?>

<HTML>
        <Head>
                <title>Simple S3 Demo</title>
        </Head>
        <body>
                <H1><?php echo $server;?></H1>
                <H3><?php echo 'Session ID: ' . $session_id;?></H3>
                <H3><?php echo 'Session Marker: ' . $_SESSION['marker'];?></H3>
                <HR>

                <form action='upload.php' method='post' enctype='multipart/form-data'>
                <input type='file' id='fileToUpload' name='fileToUpload' id='fileToUpload'>
                <input type='submit' value='Upload' id='submit_button' name='submit_button'>
                </form>

<?php
        if (isset($_FILES["fileToUpload"]))
        {
                //$errors     = array();
                $acceptable = array(
                        'application/pdf',
                        'image/jpeg',
                        'image/jpg',
                        'image/gif',
                        'image/png'
                );
        }

        if(!in_array($_FILES["fileToUpload"]['type'], $acceptable) && (!empty($_FILES["fileToUpload"]["type"])))
        {
                //$errors[] = "Invalid file type. Only PDF, JPG, GIF and PNG types are accepted.";      
                $error = "Invalid file type. Only PDF, JPG, GIF and PNG types are accepted.";
                echo '<script>alert("'.$error.'");</script>';
        } else
        {

                if (isset($_FILES["fileToUpload"]))
                {
                        save_upload_to_s3($s3, $_FILES["fileToUpload"], $bucket);
                }
        }

        echo "<p>";
        $result = $s3->listObjects(array('Bucket' => $bucket));
        foreach ($result['Contents'] as $object)
        {
                echo $object['Key'] . "<br>";
        }


        function save_upload_to_s3($s3_client, $uploadedFile, $s3_bucket)
        {
                try
                {
                        // Upload the uploaded file to S3 bucket
                        $key = $uploadedFile["name"];
                        $s3_client->putObject(array(
                                'Bucket' => $s3_bucket,
                                'Key'    => $key,
                                'SourceFile' => $uploadedFile["tmp_name"],
                                'ACL'    => 'public-read'));

                        echo "Upload successful<br>";
                } catch (S3Exception $e)
                {
                        echo "There was an error uploading the file.<br>";
                        return false;
                }
        }
?>
                <HR>
                <footer>
                        <p align='right'>AWS Tutorials prepared by Qingye Jiang (John).</p>
                </footer>
        </body>
</HTML>
                    
```
To display the image uploaded, put the following / make the following changes:
```php
if (isset($_FILES["fileToUpload"]))
                {
                        save_upload_to_s3($s3, $_FILES["fileToUpload"], $bucket);
                        //echo $_FILES["fileToUpload"]["name"];
                        $keyname = $_FILES["fileToUpload"]["name"];
                        $res = $s3->getObject(array(
                                'Bucket' => $bucket,
                                'Key'    => $keyname
                        ));
                        //header("Content-Type: {$res['ContentType']}");
                        $img = $res['@metadata']['effectiveUri'];
                        echo '<img src="' . $img . '" \>';
                }
```
4. ### How do you resolve the session synchronization issue on different EC2 instances (if not enabling sticky sessions on the ELB)