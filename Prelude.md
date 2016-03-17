# Extract zImage from DOM Image

USB/DOM Disk Image

```
file: XPEnoboot_DS3615xs_5.2-5644.4.img
md5sum: 59e96a63333b5c6d8911f902a23ca99f
```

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

The first partition starts from sector 63, 63 * 512 = **32256**. 

Create a loop device for the partition and mount it:

```
sudo losetup -o 32256 /dev/loop0 XPEnoboot_DS3615xs_5.2-5644.4.img
mkdir mnt
sudo mount -t vfat /dev/loop0 mnt
```

Now we have the USB drive image mounted at folder `mnt`:
```
$ ls -sail mnt
total 17194
       1    16 drwxr-xr-x 2 root root    16384 Jan  1  1970 .
28237326     4 drwxrwxr-x 5 ma   ma       4096 Mar 17 10:21 ..
    2758   114 -r-xr-xr-x 1 root root   116684 Dec 13 01:01 ldlinux.c32
    2763    62 -r-xr-xr-x 1 root root    61952 Dec 13 01:01 ldlinux.sys
    2759    24 -rwxr-xr-x 1 root root    24124 Dec 13 01:01 libutil.c32
    2760    26 -rwxr-xr-x 1 root root    26336 Dec 13 01:01 menu.c32
    2761     2 -rwxr-xr-x 1 root root      767 Dec 13 01:01 syslinux.cfg
    2762 16946 -rwxr-xr-x 1 root root 17351456 Dec 13 01:01 zImage
```

Copy all files into a new folder and remove the loop device:
```
$ mkdir orig
$ cp mnt/* orig
$ sudo umount mnt
$ sudo losetup -d /dev/loop0
```

Now we have required files.

# Extrace initramfs (cpio)

`binwalk` zImage file

```
$ binwalk orig/zImage 

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
16461         0x404D          xz compressed data
....
```

Extract the xz compressed image, skipping decompression code prepended in the zImage file.

```
$ mkdir tmp
$ dd if=orig/zImage of=tmp/xzImage bs=1 skip=16461
$ ls -sail tmp
total 16940
28910747     4 drwxrwxr-x 2 ma ma     4096 Mar 17 10:37 .
28237326     4 drwxrwxr-x 7 ma ma     4096 Mar 17 10:35 ..
28910748 16932 -rw-rw-r-- 1 ma ma 17334995 Mar 17 10:36 xzImage
```

There are some garbage data appended in this file, `xz` will refuse to decompress it directly. So we use output stream to create the new file. `xz` complains but the output file is OK.

```
$ xz --decompress --stdout tmp/xzImage > tmp/Image
xz: tmp/xzImage: Compressed data is corrupt
$ ls -sail tmp
total 71940
28910747     4 drwxrwxr-x 2 ma ma     4096 Mar 17 10:41 .
28237326     4 drwxrwxr-x 7 ma ma     4096 Mar 17 10:35 ..
28910749 55000 -rw-rw-r-- 1 ma ma 62097608 Mar 17 10:41 Image
28910748 16932 -rw-rw-r-- 1 ma ma 17334995 Mar 17 10:36 xzImage
```

Now the Image file contains the kernel and initramfs cpio file. `binwalk` will get a long list of suspicious results. The first cpio archive line is what we need. The offset is `13866864`.

```
$ binwalk tmp/Image

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             ELF 64-bit LSB executable, AMD x86-64, version 1 (SYSV)
...
...
...
13866864      0xD39770        ASCII cpio archive (SVR4 with no CRC), file name: ".", file name length: "0x00000002", file size: "0x00000000"
...
...
...
```



