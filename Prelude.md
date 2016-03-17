# USB/DOM Disk Image

file: `XPEnoboot_DS3615xs_5.2-5644.4.img`

md5sum: `59e96a63333b5c6d8911f902a23ca99f`

# Mount

Use `fdisk` to check image info.

```
$ fdisk -l XPEnoboot_DS3615xs_5.2-5644.4.img 
Disk XPEnoboot_DS3615xs_5.2-5644.4.img: 24 MiB, 25165824 bytes, 49152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00070826

Device                             Boot Start   End Sectors Size Id Type
XPEnoboot_DS3615xs_5.2-5644.4.img1 *       63 49151   49089  24M  e W95 FAT16 (LBA)
```

The first partition starts from sector 63, 63 * 512 = **32256**, so:

