# Partitioning CF Card for Linux

_We can actually use SD card or MicroSD card with SD/CF Adapter._

We need 3 partitions on the CF card, one **FAT32** partition for Windows CE (for some stuff) and to store the **bootloader** with **kernel**, one **ext4** partition for Linux and one partition for **swap**.

To partition your **CF** card stick it in your CF card reader and connect it via a **usb adapter** to the **Linux machine** (Or Linux **virtual machine** on your main OS, virtual machine must support **USB** device **pass-trough**, such as **VirtualBox**, **Parallels Desktop**). **Unmount your CF card before you begin!** `sudo umount /dev/sdb1` 

 _Linux could mount some partitions automatically, so make your all your partitions are unmounted!_

Now we make sure its there, type at the linux bash:
`sudo fdisk -l`

This will list all partitions, even devices that are not mounted. **YOU MUST NOW REMEMBER THE DEVICE NAME** that is shown, usually this will be a name like **/dev/sdb** although it may be **sda**, **sdb** or **sdd** or so on. The list will show the partitions on the device, so if you have 3 partitions on the device it shows something like **/dev/sdc1** **/dev/sdc2** **/dev/sdc3** Make sure you have the right device

![fdisk](https://github.com/e1z0/jornada-linux/assets/7213361/bdbc8237-ee02-4a52-9dfb-0bce1a8835a8)

Now we know what the device is, lets partition it by typing: 
```
sudo cfdisk /dev/sdc
```

**REPLACE** the **sdc** with your drive and make sure its the correct one or you may lose data or your operating system. Now if there are any partitions already on the device then delete them now by using the up and down arrow to choose the partition then use the left and right arrows to choose **DELETE**

```
To create the needed partitions choose "New" using the left and right arrows.
Now Choose “Primary”
Then for the size type in 20M or whatever size you want M for Megabytes G for Gigabytes
then choose “Beginning”
Now use the down arrow to choose FREE SPACE
```

```
Again move over to “New”
choose “Primary”
for the size now we want to type in the total amount it shows MINUS 128 MB
then choose “Beginning”
Again go down to FREE SPACE ( which should be now 128 MB left )
```

```
Choose “New”
Choose “Primary”
the size should be 128 MB so hit enter
and Hit Beginning again
Now the partitions are almost done
```

Move to the first partition **sdc1** ( 10 MB ) and use the left and right arrows to choose **Type** hit **enter** once then enter **04** then press **enter**. This changes the partition type to a **FAT16** partition. If your partition is higher than 32 MB or even higher, 1GB or more you need to choose the FAT32 type: **B**.

Now we move down to the second partition **sdc2** and choose type then hit enter now type **83** then press **Enter**. It should have already been this type but we do it here just to make sure it should be type **linux**.

Now move to partition 3 **sdc3** and choose type again then press **enter** and select **82** now press **Enter** The third partition should now be as type **linux swap**

We need to move back up to partition 1, **sdc1**, move to the choice **Bootable** and press **Enter** this partition should now be marked as bootable now navigate to **Write** type **yes** and press **Enter**.

Your partition table should now look like this (there may different values, depending on the name of your **/dev/sd*** and size of the **CF card**):
![cfdisk](https://github.com/e1z0/jornada-linux/assets/7213361/72e3ab67-a750-4387-9380-5cd2122b5f22)

Partitioning is done, use the left or right arrow to navigate to **Quit** You should be back at the shell again and no longer in the **CFDISK** utility.

Unmount your CF card (if its auto-mounted again) before doing any formatting!

We have to format the new created partitions, using these commands:
```
sudo mkfs.vfat /dev/sdc1
sudo mkfs.ext4 /dev/sdc2
sudo mkswap /dev/sdc3
```

_Unmount them again if they're auto-mounted!_

[Next step (Copying System)](system-install)


[Original Source](https://web.archive.org/web/20211128142308/http://www.sp-net.at/wiki/doku.php?id=jornada_j720_devuanlinux)