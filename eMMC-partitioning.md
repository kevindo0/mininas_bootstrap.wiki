# Scripting fdisk

* o - create new (dos) partition
* n - create new partition
* p - primary
* 1 - partition number 1
* 33 - start
* 76288 - end
* n - create new partition
* p - primary
* 2 - partition number 2
* 76289 - start
* 120800 - end
* a - set boot partition
* 1 - choose partition one
* p - print informatin
* w - write to disk

```
(for x in o n p 1 33 76288 n p 2 76289 120800 a 1 p w; do echo $x; done) | busybox-x86_64 fdisk /dev/mmcblk0
./mke2fs -F -t ext4 /dev/mmcblk0p1
./mke2fs -F -t ext4 /dev/mmcblk0p2
```