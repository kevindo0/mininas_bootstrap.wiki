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

# Partition UUID


