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

Clear swap by on/off switch
```
sudo swapoff -a
sudo swapon -a
```