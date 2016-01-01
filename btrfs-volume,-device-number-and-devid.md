# Theory

Each btrfs volume has a unique id (uuid), which is stored in the `fsid[BTR_FSID_SIZE]` inside super block.

The device number is stored as the `num_devices` inside super block.

```
struct btrfs_super_block {
    u8 csum[BTRFS_CSUM_SIZE];
    /* the first 3 fields must match struct btrfs_header */
    u8 fsid[BTRFS_FSID_SIZE];    /* FS specific uuid */
    __le64 bytenr; /* this block number */
    __le64 flags;

    /* allowed to be different from the btrfs_header from here own down */
    __le64 magic;
    __le64 generation;
    __le64 root;
    __le64 chunk_root;
    __le64 log_root;

    /* this will help find the new super based on the log root */
    __le64 log_root_transid;
    __le64 total_bytes;
    __le64 bytes_used;
    __le64 root_dir_objectid;
    __le64 num_devices;
    __le32 sectorsize;
    __le32 nodesize;
    __le32 leafsize;
    __le32 stripesize;
    __le32 sys_chunk_array_size;
    __le64 chunk_root_generation;
    __le64 compat_flags;
    __le64 compat_ro_flags;
    __le64 incompat_flags;
    __le16 csum_type;
    u8 root_level;
    u8 chunk_root_level;
    u8 log_root_level;
    struct btrfs_dev_item dev_item;

    char label[BTRFS_LABEL_SIZE];

    __le64 cache_generation;
    __le64 uuid_tree_generation;

    /* future expansion */
    __le64 reserved[30];
    u8 sys_chunk_array[BTRFS_SYSTEM_CHUNK_ARRAY_SIZE];
    struct btrfs_root_backup super_roots[BTRFS_NUM_BACKUP_ROOTS];
} __attribute__ ((__packed__));
```

However, super block does NOT contain the information of **ALL** devices. Each device just records the device information of **itself**, which is stored in `struct btrfs_dev_item dev_item` field.

This struct is defined as:

```
struct btrfs_dev_item {
    /* the internal btrfs device id */
    __le64 devid;

    /* size of the device */
    __le64 total_bytes;

    /* bytes used */
    __le64 bytes_used;

    /* optimal io alignment for this device */
    __le32 io_align;

    /* optimal io width for this device */
    __le32 io_width;

    /* minimal io size for this device */
    __le32 sector_size;

    /* type and info about this device */
    __le64 type;

    /* expected generation for this device */
    __le64 generation;

    /*
     * starting byte of this partition on the device,
     * to allowr for stripe alignment in the future
     */
    __le64 start_offset;

    /* grouping information for allocation decisions */
    __le32 dev_group;

    /* seek speed 0-100 where 100 is fastest */
    u8 seek_speed;

    /* bandwidth 0-100 where 100 is fastest */
    u8 bandwidth;

    /* btrfs generated uuid for this device */
    u8 uuid[BTRFS_UUID_SIZE];

    /* uuid of FS who owns this device */
    u8 fsid[BTRFS_UUID_SIZE];
} __attribute__ ((__packed__));
```

`devid` is the internally recorded devid.

`uuid` is the UUID_SUB for this device and `fsid` is the UUID for the volume.

That is to say, there is no information stored anywhere for all device information of a volume inside one device. 

Each time the volume is mounted, all (block) devices are scanned to find out all devices for the volume. If there is device missing. The devid for the missing device is **CALCULATED** and the uuid (UUID_SUB) for the missing device can not be found.

This is exactly why we must record devid, UUID_SUB and other useful information of btrfs device in a separate place, to provide useful information about missing device to users.

## btrfs-progs source code

The relevant files and functions are:

`volume.c` and `volume.h` for volume and device operation.

`btrfs_scan_one_device` scans one device.

`btrfs_read_dev_super` retrieves super block data.

`devid` is retrieved by `btrfs_stack_device_id` and the device number is read by `btrfs_super_num_devices`. The latter is defined by macro in `ctree.h`.

# Practice

The output of `mkfs.btrfs` changes vehemently between versions. It's not a shell script friendly tool.

Use `btrfs filesystem show` instead. The trick is to use Perl regex in `grep`:

`$ btrfs fi show | grep -P "\tdevice"`

This will filter out all irrelevant information.


