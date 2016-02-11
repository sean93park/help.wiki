## Ubuntu Mate 15.10 on RPi2

Follow: https://ubuntu-mate.org/raspberry-pi/

### install
* using 32G microSD
* follow setup of ubuntu 15.10
* open a terminal, mouse can be quite slow so be patient, disable window
```
graphical disable
```
* reboot

### add swap
* adding 4G swap with fdisk, start 54132736, end 62521343
```
Device         Boot    Start      End  Sectors  Size Id Type
/dev/mmcblk0p1 *        2048   133119  131072   64M  c W95 FAT32 (LBA)
/dev/mmcblk0p2        133120  7679999 7546880  3.6G 83 Linux
/dev/mmcblk0p4      54132736 62521343 8388608    4G 82 Linux swap / Solaris
```

* reboot

### resize root-fs
* resize root fs with fdisk
```
sudo fdisk /dev/mmcblk0
```
* inside fdisk commands,
  * delete second (d,2)
  * re-create using defaults (n, p, 2, enter, enter, w)
* reboot again
* resize root file system
```
sudo resize2fs /dev/mmcblk0p2
```
* reboot again

### enable swap
* make swap
```
sudo mkswap /dev/mmcblk0p4
```
* get UUID and turn on
```
sudo blkid /dev/mmcblk0p4
sudo swapon -U 4d85263f-104d-4b61-b906-30b58762c38f
```
* add to /etc/fstab, something like this
```
UUID=4d85263f-104d-4b61-b906-30b58762c38f    none    swap    sw      0   0
```
* reboot and check
```
$ free -m
             total       used       free     shared    buffers     cached
Mem:           925        170        755          6         20         95
-/+ buffers/cache:         54        871
Swap:         4095          0       4095
```

## eth0 ?

```
[    6.060917] smsc95xx 1-1.1:1.0 enxb827eb87bf26: renamed from eth0
[    6.386949] smsc95xx 1-1.1:1.0 enxb827eb87bf26: hardware isn't capable of remote wakeup
[    6.387729] IPv6: ADDRCONF(NETDEV_UP): enxb827eb87bf26: link is not ready
[    7.919077] IPv6: ADDRCONF(NETDEV_CHANGE): enxb827eb87bf26: link becomes ready
[    7.920961] smsc95xx 1-1.1:1.0 enxb827eb87bf26: link up, 100Mbps, full-duplex, lpa 0xCDE1
```
name of ethernet is `enxb827eb87bf26`. where and why?

to give a static ip through `/etc/network/interfaces`, use this name.


## tmpfs

Using ram disk to prevent sd-card worn-out
* ref: http://www.zdnet.com/article/raspberry-pi-extending-the-life-of-the-sd-card/
* all logs won't be saved when power-off.
* do it with your own risk.
* turn on swap on sd-card and moving /var/log to tmpfs is non-sense... :)

1), add to `/etc/fstab`
```
tmpfs   /var/log    tmpfs    defaults,noatime,nosuid,mode=0755,size=100m    0 0
```
2), remove all /var/log files and folders.
* not necessary but will save disk

3) and `tmp` also
```
tmpfs   /tmp        tmpfs    defaults,noatime,nosuid,mode=0777,size=96m    0 0
tmpfs   /var/tmp    tmpfs    defaults,noatime,nosuid,size=30m    0 0
```


## gcc-5.3.0 in RPi2 (on old rasbian)

Reference
* http://www.linuxfromscratch.org/blfs/view/cvs/general/gcc.html

Required packages
```
sudo apt-get install libgmp-dev libmpfr-dev libmpc-dev
```

Build in gcc-build folder
```
mkdir ../gcc-build
cd    ../gcc-build
```


configure
```
export CFLAGS="-mfloat-abi=hard -I/usr/include/arm-linux-gnueabihf"
export C_INCLUDE_PATH=/usr/include/arm-linux-gnueabihf
export LIBRARY_PATH=/usr/lib/arm-linux-gnueabihf
../gcc-5.3.0/configure --prefix=/usr/local \
--disable-multilib --with-system-zlib --enable-languages=c,c++
```

make
```
make
```

**under construction**