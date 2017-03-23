# GlusterFS Installation and Configuration Guide (In AWS)

## Step 1: Start EC2 instances
Starts 2 or more EC2 instance on the Management Console. In this document 2 m3.xlarge instances will be launched. Note that, the launched instance needs to have at least instance-store volume in order for this process to work.

After the EC2 instances are launched, make sure the traffic between the 2 instance is enabled in the **security group**.

Edit /etc/hosts on both EC2 instances with adding the following lines (replace the IPs with your own instances):
```
172.31.31.199	gluster01
172.31.17.126	gluster02
```

## Step 2: Format and Mount Bricks (for both EC2 instances)
First, in both launched instances, format one of its instance-store volume to `xfs` as the follow.
```    
    sudo mkfs.xfs -i size=512 /dev/xvdc
    sudo mkdir -p /data/brick1
```
Then add '/dev/xvdc /data/brick1 xfs defaults 1 2' into the '/etc/fstab' and mount it with 'sudo mount'.
```
    sudo mount -a && mount
```
Then the `/data/brick1' folder should appear in both and `/dev/xvdc' is mounted.

## Step 3: Install GlusterFS (for both EC2 instances)
Install GlusterFS software:
```
    sudo apt-get install glusterfs-server
```
Then start the GlusterFS daemon and check for its status:
```
    sudo service glusterfs-server start
    sudo service glusterfs-server status
```
Output should be produced without errors:
```
● glusterfs-server.service - LSB: GlusterFS server
   Loaded: loaded (/etc/init.d/glusterfs-server; bad; vendor preset: enabled)
   Active: active (running) since Thu 2017-03-23 04:09:11 UTC; 1h 39min ago
     Docs: man:systemd-sysv-generator(8)
   CGroup: /system.slice/glusterfs-server.service
           ├─16819 /usr/sbin/glusterd -p /var/run/glusterd.pid
           ├─17887 /usr/sbin/glusterfsd -s 172.31.31.199 --volfile-id gv0.172.31.31.199.da
           ├─17908 /usr/sbin/glusterfs -s localhost --volfile-id gluster/nfs -p /var/lib/g
           ├─17913 /usr/sbin/glusterfs -s localhost --volfile-id gluster/glustershd -p /va
           └─17923 /sbin/rpc.statd
```

## Step 4: Set the Trusted Pool
When using hostnames, the first gluster server needs to be probed from one other server to set its hostname. Only the . To do that,

In gluster01:
```
    gluster peer probe gluster02
```
In gluster02:
```
    gluster peer probe gluster02
```

## Step 5: Set up GlusterFs Volume
On both gluster server (gluster01 and gluster02):
```
    mkdir -p /data/brick1/gv0
```

Then create volumes from any one of the gluster servers:
```
    gluster volume create gv0 replica 2 server1:/data/brick1/gv0 server2:/data/brick1/gv0
    gluster volume start gv0
```
Output:
```
    volume create: gv0: success: please start the volume to access data
    volume start: gv0: success
```

Now make sure that the created volume Status is "Started":
```
    Volume Name: gv0
    Type: Replicate
    Volume ID: aee74c65-ab68-408d-a4af-979a95e58479
    Status: Started
    Number of Bricks: 1 x 2 = 2
    Transport-type: tcp
    Bricks:
    Brick1: 172.31.31.199:/data/brick1/gv0
    Brick2: 172.31.17.126:/data/brick1/gv0
    Options Reconfigured:
    performance.readdir-ahead: on
```
If errors produced, check the log files under /var/log/glusterfs on one or both of the servers - usually in etc-glusterfs-glusterd.vol.log

Now the glusterfs servers are setup and ready to use.


## Step 6: Testing with the gluster volumes
Typically, using gluster volumes require an external machine as Client. Since it takes some time to [setup Client](http://gluster.readthedocs.io/en/latest/Administrator%20Guide/Setting%20Up%20Clients/) by installing additional packages, the testing will be proceed in one of the gluster servers we have setup previously. Therefore, one of the servers is acting as if it were the Client. In this case, gluster01 is used as "Client".

In the Client, mount the glutsterfs server (either gluster01 or gluster02)
```
    mount -t glusterfs gluster01:/gv0 /mnt
```
Test if the replication work properly by writing files into `/mnt`:
```
    for i in `seq -w 1 100`; do cp -rp <some file> /mnt/testfile-$i; done
```
Check if the files are successfully created in the Client mount point:
```
    ls -lA /mnt | wc -l
```
Should output `100` in the console.

Check the GlusterFS mount points on each server:
```
    ls -lA /data/brick1/gv0
``` 
And you should see `100` files are created. Note that, we have used replica volume when creation, if without replication, the pure distributed only volume should contain `50` files on each server.

### Monitor The Speed
+ option 1
  Use `iostat` to monitor the Read/Write process in the console while performing the writings.
  
+ option 2
  Use `dd`
  Write:
  ```
      $ sudo dd if=/dev/zero of=/mnt/testfile bs=1M count=1000 oflag=direct
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 10.0862 s, 104 MB/s

      $ sudo dd if=/dev/zero of=/mnt/testfile1 bs=1M count=1000 oflag=direct
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 8.32516 s, 126 MB/s

      $ sudo dd if=/dev/zero of=/mnt/testfile2 bs=1M count=1000 oflag=direct
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 8.11386 s, 129 MB/s
  ```
  Read:
  ```
      $ sudo dd if=/mnt/testfile of=/dev/null bs=1M
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 3.1785 s, 330 MB/s

      $ sudo dd if=/mnt/testfile1 of=/dev/null bs=1M
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 2.90893 s, 360 MB/s

      $ sudo dd if=/mnt/testfile2 of=/dev/null bs=1M
      1000+0 records in
      1000+0 records out
      1048576000 bytes (1.0 GB, 1000 MiB) copied, 3.14054 s, 334 MB/s
  ```
