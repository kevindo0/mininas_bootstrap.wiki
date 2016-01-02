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

# Format ext4 File System

Somebody says latest busybox has ext4 support. I didn't find it.

Get the e2fsprogs source tarball from sourceforge.net. 

Build on jessie, 64bit. `configure` with `LDFLAGS=-static` and `make`. `mke2fs` is located in `misc` folder, unstriped.