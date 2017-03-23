# GlusterFS Installation and Configuration Guide (In AWS)

## Step 1: Start EC2 instances
Starts 2 or more EC2 instance on the Management Console. In this document 2 m3.xlarge instances will be launched. Note that, the launched instance needs to have at least instance-store volume in order for this process to work.

After the EC2 instances are launched, make sure the traffic between the 2 instance is enabled in the security group.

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
Output:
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
    
