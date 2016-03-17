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

Extract the dirty cpio image.

```
$ dd if=tmp/Image of=orig/initrd.dirty.cpio bs=1 skip=13866864
$ ls -sail orig
total 64300
28910740     4 drwxrwxr-x 2 ma ma     4096 Mar 17 10:50 .
28237326     4 drwxrwxr-x 7 ma ma     4096 Mar 17 10:35 ..
28910787 47108 -rw-rw-r-- 1 ma ma 48230744 Mar 17 10:51 initrd.dirty.cpio
28910741   116 -r-xr-xr-x 1 ma ma   116684 Mar 17 10:27 ldlinux.c32
28910742    64 -r-xr-xr-x 1 ma ma    61952 Mar 17 10:27 ldlinux.sys
28910743    24 -rwxr-xr-x 1 ma ma    24124 Mar 17 10:27 libutil.c32
28910744    28 -rwxr-xr-x 1 ma ma    26336 Mar 17 10:27 menu.c32
28910745     4 -rwxr-xr-x 1 ma ma      767 Mar 17 10:27 syslinux.cfg
28910746 16948 -rwxr-xr-x 1 ma ma 17351456 Mar 17 10:27 zImage
```

Clean tmp folder and extract cpio archive here.
```
$ rm tmp/*
$ cd tmp
$ sudo cpio -id < ../orig/initrd.dirty.cpio
$ cd ..
$ ls -sail tmp
total 136
28910747  4 drwxrwxr-x 18 ma   ma    4096 Mar 17 10:58 .
28237326  4 drwxrwxr-x  7 ma   ma    4096 Mar 17 10:35 ..
29160991  4 drwxr-xr-x  2 root root  4096 Mar 17 10:58 bin
29161043 44 drwxr-xr-x  6 root root 40960 Mar 17 10:58 dev
28910788  4 drwxr-xr-x  7 root root  4096 Mar 17 10:58 etc
28911560  0 lrwxrwxrwx  1 root root     3 Mar 17 10:58 etc.defaults -> etc
28911445  0 lrwxrwxrwx  1 root root    11 Mar 17 10:58 init -> bin/busybox
28910861  4 drwxr-xr-x  4 root root  4096 Mar 17 10:58 lib
28911397  4 drwxr-xr-x  2 root root  4096 Mar 17 10:58 lib64
28910749  0 lrwxrwxrwx  1 root root    11 Mar 17 10:58 linuxrc -> bin/busybox
28910748 12 -rwxr-xr-x  1 root root 11414 Mar 17 10:58 linuxrc.syno
28910860 12 -rwxr-xr-x  1 root root 11270 Mar 17 10:58 linuxrc.syno.orig
28911447  4 drwxr-xr-x  2 root root  4096 Mar 17 10:58 mnt
29160990  4 drwxr-xr-x  2 root root  4096 Mar 17 10:58 proc
29160987  4 drwx------  2 root root  4096 Mar 17 10:58 root
28911443  4 drwxr-xr-x  3 root root  4096 Mar 17 10:58 run
29160953  4 drwxr-xr-x  2 root root  4096 Mar 17 10:58 sbin
29160989  4 dr-xr-xr-x  2 root root  4096 Mar 17 10:58 sys
28911446  4 drwxrwxrwt  2 root root  4096 Mar 17 10:58 tmp
28911448  4 drwxr-xr-x  8 root root  4096 Mar 17 10:58 usr
28911432  4 drwxr-xr-x  9 root root  4096 Mar 17 10:58 var
28911442  4 drwxrwxrwx  2 root root  4096 Mar 17 10:58 volume1
29160836  4 drwxr-xr-x  8 root root  4096 Mar 17 10:58 .xpenoboot
```

Now we have the extracted cpio archive, aka, the initramfs. Repack the folder to a new file.

```
$ cd tmp
$ sudo bash -c "find . | cpio -H newc -o > ../orig/initrd.cpio"
$ cd ..
$ ls -sail orig
total 111300
28910740     4 drwxrwxr-x 2 ma ma     4096 Mar 17 11:02 .
28237326     4 drwxrwxr-x 7 ma ma     4096 Mar 17 10:35 ..
28911561 47000 -rw-rw-r-- 1 ma ma 48125440 Mar 17 11:02 initrd.cpio
28910787 47108 -rw-rw-r-- 1 ma ma 48230744 Mar 17 10:51 initrd.dirty.cpio
28910741   116 -r-xr-xr-x 1 ma ma   116684 Mar 17 10:27 ldlinux.c32
28910742    64 -r-xr-xr-x 1 ma ma    61952 Mar 17 10:27 ldlinux.sys
28910743    24 -rwxr-xr-x 1 ma ma    24124 Mar 17 10:27 libutil.c32
28910744    28 -rwxr-xr-x 1 ma ma    26336 Mar 17 10:27 menu.c32
28910745     4 -rwxr-xr-x 1 ma ma      767 Mar 17 10:27 syslinux.cfg
28910746 16948 -rwxr-xr-x 1 ma ma 17351456 Mar 17 10:27 zImage
```

The final `initrd.cpio` file will be used in further process.



