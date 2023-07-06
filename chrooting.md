# Chrooting into existing Installation and installing additional software

## Mounting

Mount your CF card's second partition **ext4** usually **/dev/sdc2** to **/mnt/cf2**
```
mount /dev/sdc2 /mnt/cf2
```

## Preparing your desktop linux

For your Linux OS you have to install additional software that emulates ARMv4 CPU architecture
```
apt-get install qemu-user-static
cp $(which qemu-arm-static) /mnt/cf2/usr/bin
```

## Chrooting

```
chroot /mnt qemu-arm-static /bin/bash
```

Then in chroot environment you can install any software and manage your jornada linux OS from your desktop as you where in real Jornada. 

First thing you should fix is to update your repository information (for Devuan), open /etc/apt/sources.list `nano /etc/apt/sources.list` and replace all lines with these:
```
deb http://archive.devuan.org/merged ascii          main
deb http://archive.devuan.org/merged ascii-security main
```
Save it and run:
```
apt-get update
```
Now you can install any software with standard **debian** utils `apt-get install mc` or `apt install mc`