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

blkid's `UUID` is udev's `ID_FS_UUID`; blkid's `PARTUUID` is udev's `ID_PART_ENTRY_UUID`, which is the **Partition Table UUID` suffixed by partition number (ude's `ID_PART_ENTRY_NUMBER`).

# Disk as Btrfs Volume's Device

If the whole disk is used as a btrfs volumes device:

