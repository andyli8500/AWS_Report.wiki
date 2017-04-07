m3.xlarge

### Turn an instance store volume into swap
```sh
sudo mkswap /dev/xvdc
```
### Put swap permanent
Put the following line into `/etc/fstab`
```
UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX none swap sw,pri=5 0 0
```

Enable swap by:
```
sudo swapon -a
```

(optional) Clear swap by on/off switch
```
sudo swapoff -a
sudo swapon -a
```

### When to trigger swappiness
The following line displays when starting using swap
```
cat /proc/sys/vm/swappiness
```
The default value is `60` which means when the RAM usage is hitting `40%` (60% left), the swap will be in use.

To change this limit, add/change the following line in `/etc/sysctl.conf`, and reboot the instance:
```
vm.swappiness = 10
```
