# Partition Table UUID

A disk can be used with or without partition table.

If partition table is used, there is a Partition Table UUID on disk. For example, on my debian virtual machine, use `/dev/sda` as argument: 

```
ma@jessie64:~$ sudo blkid /dev/sda
/dev/sda: PTUUID="d7714ecb" PTTYPE="dos"
ma@jessie64:~$ sudo udevadm info /dev/sda
P: /devices/pci0000:00/0000:00:0d.0/ata3/host2/target2:0:0/2:0:0:0/block/sda
N: sda
S: disk/by-id/ata-VBOX_HARDDISK_VB589a9187-3abea904
E: DEVLINKS=/dev/disk/by-id/ata-VBOX_HARDDISK_VB589a9187-3abea904
E: DEVNAME=/dev/sda
E: DEVPATH=/devices/pci0000:00/0000:00:0d.0/ata3/host2/target2:0:0/2:0:0:0/block/sda
E: DEVTYPE=disk
E: ID_ATA=1
E: ID_ATA_FEATURE_SET_PM=1
E: ID_ATA_FEATURE_SET_PM_ENABLED=1
E: ID_ATA_SATA=1
E: ID_ATA_SATA_SIGNAL_RATE_GEN2=1
E: ID_ATA_WRITE_CACHE=1
E: ID_ATA_WRITE_CACHE_ENABLED=1
E: ID_BUS=ata
E: ID_MODEL=VBOX_HARDDISK
E: ID_MODEL_ENC=VBOX\x20HARDDISK\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20
E: ID_PART_TABLE_TYPE=dos
E: ID_PART_TABLE_UUID=d7714ecb
E: ID_REVISION=1.0
E: ID_SERIAL=VBOX_HARDDISK_VB589a9187-3abea904
E: ID_SERIAL_SHORT=VB589a9187-3abea904
E: ID_TYPE=disk
E: MAJOR=8
E: MINOR=0
E: SUBSYSTEM=block
E: TAGS=:systemd:
E: UDISKS_ATA_SMART_IS_AVAILABLE=0
E: UDISKS_PARTITION_TABLE=1
E: UDISKS_PARTITION_TABLE_COUNT=3
E: UDISKS_PARTITION_TABLE_SCHEME=mbr
E: UDISKS_PRESENTATION_NOPOLICY=0
E: USEC_INITIALIZED=37813
```
blkid's `PTUUID` is udev's `ID_PART_TABLE_UUID`, and blkid's `PTTYPE` is udev's `ID_PART_TABLE_TYPE`, no magic.

# Partition's PARTUUID and UUID

If partition table is used, each partition has it's own PARTUUID and UUID.

```
ma@jessie64:~$ sudo blkid /dev/sda1
/dev/sda1: UUID="e8e1fcad-52a7-4f44-afa3-a3a0c3ca514f" TYPE="ext4" PARTUUID="d7714ecb-01"
ma@jessie64:~$ sudo udevadm info /dev/sda1
P: /devices/pci0000:00/0000:00:0d.0/ata3/host2/target2:0:0/2:0:0:0/block/sda/sda1
N: sda1
S: disk/by-id/ata-VBOX_HARDDISK_VB589a9187-3abea904-part1
S: disk/by-uuid/e8e1fcad-52a7-4f44-afa3-a3a0c3ca514f
E: DEVLINKS=/dev/disk/by-id/ata-VBOX_HARDDISK_VB589a9187-3abea904-part1 /dev/disk/by-uuid/e8e1fcad-52a7-4f44-afa3-a3a0c3ca514f
E: DEVNAME=/dev/sda1
E: DEVPATH=/devices/pci0000:00/0000:00:0d.0/ata3/host2/target2:0:0/2:0:0:0/block/sda/sda1
E: DEVTYPE=partition
E: ID_ATA=1
E: ID_ATA_FEATURE_SET_PM=1
E: ID_ATA_FEATURE_SET_PM_ENABLED=1
E: ID_ATA_SATA=1
E: ID_ATA_SATA_SIGNAL_RATE_GEN2=1
E: ID_ATA_WRITE_CACHE=1
E: ID_ATA_WRITE_CACHE_ENABLED=1
E: ID_BUS=ata
E: ID_FS_TYPE=ext4
E: ID_FS_USAGE=filesystem
E: ID_FS_UUID=e8e1fcad-52a7-4f44-afa3-a3a0c3ca514f
E: ID_FS_UUID_ENC=e8e1fcad-52a7-4f44-afa3-a3a0c3ca514f
E: ID_FS_VERSION=1.0
E: ID_MODEL=VBOX_HARDDISK
E: ID_MODEL_ENC=VBOX\x20HARDDISK\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20
E: ID_PART_ENTRY_DISK=8:0
E: ID_PART_ENTRY_FLAGS=0x80
E: ID_PART_ENTRY_NUMBER=1
E: ID_PART_ENTRY_OFFSET=2048
E: ID_PART_ENTRY_SCHEME=dos
E: ID_PART_ENTRY_SIZE=96483328
E: ID_PART_ENTRY_TYPE=0x83
E: ID_PART_ENTRY_UUID=d7714ecb-01
E: ID_PART_TABLE_TYPE=dos
E: ID_PART_TABLE_UUID=d7714ecb
E: ID_REVISION=1.0
E: ID_SERIAL=VBOX_HARDDISK_VB589a9187-3abea904
E: ID_SERIAL_SHORT=VB589a9187-3abea904
E: ID_TYPE=disk
E: MAJOR=8
E: MINOR=1
E: SUBSYSTEM=block
E: TAGS=:systemd:
E: UDISKS_PARTITION=1
E: UDISKS_PARTITION_ALIGNMENT_OFFSET=0
E: UDISKS_PARTITION_FLAGS=boot
E: UDISKS_PARTITION_NUMBER=1
E: UDISKS_PARTITION_OFFSET=1048576
E: UDISKS_PARTITION_SCHEME=mbr
E: UDISKS_PARTITION_SIZE=49399463936
E: UDISKS_PARTITION_SLAVE=/sys/devices/pci0000:00/0000:00:0d.0/ata3/host2/target2:0:0/2:0:0:0/block/sda
E: UDISKS_PARTITION_TYPE=0x83
E: UDISKS_PRESENTATION_NOPOLICY=0
E: USEC_INITIALIZED=37829
```

blkid's `UUID` is udev's `ID_FS_UUID`; blkid's `PARTUUID` is udev's `ID_PART_ENTRY_UUID`, which is the **Partition Table UUID** suffixed by partition number (ude's `ID_PART_ENTRY_NUMBER`).

# File System (such as Btrfs) Device

If the whole disk is used as a btrfs volumes device:

```
root@winsuntech:~# blkid /dev/sda
/dev/sda: LABEL="winsun" UUID="cb50fddf-1c13-4080-996f-f01c8e0d35b6" UUID_SUB="eca9659f-ea67-445b-90da-98f67523c52d" TYPE="btrfs"
root@winsuntech:~# udevadm info /dev/sda
P: /devices/pci0000:00/0000:00:0e.0/ata2/host1/target1:0:0/1:0:0:0/block/sda
N: sda
S: disk/by-id/ata-WDC_WD5000AAKX-60U6AA0_WD-WCC2E4JRRYN1
S: disk/by-id/wwn-0x50014ee20babc5a0
S: disk/by-label/winsun
S: disk/by-uuid/cb50fddf-1c13-4080-996f-f01c8e0d35b6
E: DEVLINKS=/dev/disk/by-id/ata-WDC_WD5000AAKX-60U6AA0_WD-WCC2E4JRRYN1 /dev/disk/by-id/wwn-0x50014ee20babc5a0 /dev/disk/by-label/winsun /dev/disk/by-uuid/cb50fddf-1c13-4080-996f-f01c8e0d35b6
E: DEVNAME=/dev/sda
E: DEVPATH=/devices/pci0000:00/0000:00:0e.0/ata2/host1/target1:0:0/1:0:0:0/block/sda
E: DEVTYPE=disk
E: ID_ATA=1
E: ID_ATA_DOWNLOAD_MICROCODE=1
E: ID_ATA_FEATURE_SET_PM=1
E: ID_ATA_FEATURE_SET_PM_ENABLED=1
E: ID_ATA_FEATURE_SET_SECURITY=1
E: ID_ATA_FEATURE_SET_SECURITY_ENABLED=0
E: ID_ATA_FEATURE_SET_SECURITY_ENHANCED_ERASE_UNIT_MIN=88
E: ID_ATA_FEATURE_SET_SECURITY_ERASE_UNIT_MIN=88
E: ID_ATA_FEATURE_SET_SMART=1
E: ID_ATA_FEATURE_SET_SMART_ENABLED=1
E: ID_ATA_ROTATION_RATE_RPM=7200
E: ID_ATA_SATA=1
E: ID_ATA_SATA_SIGNAL_RATE_GEN1=1
E: ID_ATA_SATA_SIGNAL_RATE_GEN2=1
E: ID_ATA_WRITE_CACHE=1
E: ID_ATA_WRITE_CACHE_ENABLED=1
E: ID_BTRFS_READY=0
E: ID_BUS=ata
E: ID_FS_LABEL=winsun
E: ID_FS_LABEL_ENC=winsun
E: ID_FS_TYPE=btrfs
E: ID_FS_USAGE=filesystem
E: ID_FS_UUID=cb50fddf-1c13-4080-996f-f01c8e0d35b6
E: ID_FS_UUID_ENC=cb50fddf-1c13-4080-996f-f01c8e0d35b6
E: ID_FS_UUID_SUB=eca9659f-ea67-445b-90da-98f67523c52d
E: ID_FS_UUID_SUB_ENC=eca9659f-ea67-445b-90da-98f67523c52d
E: ID_MODEL=WDC_WD5000AAKX-60U6AA0
E: ID_MODEL_ENC=WDC\x20WD5000AAKX-60U6AA0\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20
E: ID_REVISION=18.01H18
E: ID_SERIAL=WDC_WD5000AAKX-60U6AA0_WD-WCC2E4JRRYN1
E: ID_SERIAL_SHORT=WD-WCC2E4JRRYN1
E: ID_TYPE=disk
E: ID_WWN=0x50014ee20babc5a0
E: ID_WWN_WITH_EXTENSION=0x50014ee20babc5a0
E: MAJOR=8
E: MINOR=0
E: SUBSYSTEM=block
E: SYSTEMD_READY=0
E: TAGS=:systemd:
E: USEC_INITIALIZED=350278
```

A comparison:

```
------------------------
blkid   | udev
------------------------
LABEL   | ID_FS_LABEL
UUID    | ID_FS_UUID
UUID_SUB| ID_FS_UUID_SUB
TYPE    | ID_FS_TYPE
------------------------
```

Notice that there are prefixes to all types of UUIDs in udev info. For partition table, `ID_PART_TABLE`, for partition `ID_PART_ENTRY`, and for filesystem device `ID_FS`. 

Also, notice the `DEVTYPE` field in udev info, it's `disk` for disk and `partition` for partition.

The conclusion is that `udevadm info` should be preferably used in shell script. It generates output without ambiguity.

