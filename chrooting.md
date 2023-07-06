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

## Compiling kernel

There are some problems with the default kernel, like cisco aironet 350 pcmcia wireless card is not supported, you can use precompiled kernels in **kernels/linux-3.16.81-binaries** with name prefix `zImage_bX` they are the experimental releases for Jornada with various support.

But you can build it by yourself! There is how. Copy kernel sources from kernels/linux-3.16.81 to /mnt/cf2/usr/src/linux (kernel config is already prepared for Jornada 720)
```
cp -r kernels/linux-3.16.81 /mnt/cf2/usr/src/linux
```

When in chroot environment you have to run:
```
cd /usr/src/linux
make zImage&&make modules&&make modules_install
```

Then out of chroot you have to copy compiled kernel to the cf1 partition

```
cp /mnt/cf2/usr/src/linux/arch/arm/boot/zImage /mnt/cf1/
```
