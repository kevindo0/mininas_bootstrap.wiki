```
(for x in o n p 1 33 76288 n p 2 76289 120800 a 1 p w; do echo $x; done) | busybox-x86_64 fdisk /dev/mmcblk0
./mke2fs -F -t ext4 /dev/mmcblk0p1
./mke2fs -F -t ext4 /dev/mmcblk0p2
```