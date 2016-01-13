## Tizen 3.0 on Raspberry Pi 2
Source: http://blogs.s-osg.org/tizen-rpi2-now-supporting-3d-acceleration/

_status: working on this task, not finished_

### Get the source
```
# tizen distro
git clone git://git.s-osg.org/tizen-distro.git
cd tizen-distro
git checkout 3d_accel_vc4

# meta-raspberry pi
git clone git://git.s-osg.org/meta-raspberrypi.git
cd meta-raspberrypi
git checkout 3d_accel_vc4
cd ..
```

### Set build environment
```
source ./tizen-common-init-build-env build
```

Change target
```
vim conf/local.conf
```
change to rpi2
```
MACHINE ??= "raspberrypi2"
```

### Add rpi2 meta
```
vim conf/bblayers.conf
```

add two `meta-raspberrypi` lines
```
# LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
LCONF_VERSION = "5"
 
BBPATH = "${TOPDIR}"
BBFILES ?= ""
 
BBLAYERS ?= " \
  /home/mchehab/tizen-distro/meta \
  /home/mchehab/tizen-distro/meta-raspberrypi \
  /home/mchehab/tizen-distro/meta-openembedded/meta-oe \
  /home/mchehab/tizen-distro/meta-openembedded/meta-multimedia \
  /home/mchehab/tizen-distro/meta-openembedded/meta-ruby \
  /home/mchehab/tizen-distro/meta-openembedded/meta-systemd \
  /home/mchehab/tizen-distro/meta-openembedded/meta-gnome \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-adaptation/meta \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-adaptation/meta-oe \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-common-base \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-common-share \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-common-devtools \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-common-demo \
"
 
BBLAYERS_NON_REMOVABLE ?= " \
  /home/mchehab/tizen-distro/meta \
  /home/mchehab/tizen-distro/meta-raspberrypi \
  /home/mchehab/tizen-distro/meta-openembedded/meta-oe \
  /home/mchehab/tizen-distro/meta-openembedded/meta-multimedia \
  /home/mchehab/tizen-distro/meta-openembedded/meta-ruby \
  /home/mchehab/tizen-distro/meta-openembedded/meta-systemd \
  /home/mchehab/tizen-distro/meta-openembedded/meta-gnome \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-adaptation-oe-core \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-adaptation-meta-oe \
  /home/mchehab/tizen-distro/meta-tizen/meta-tizen-common-base \
"
```


### Start building
```
bitbake rpi-hwup-image
```

error...
```
...
In file included from /.../tizen-distro/build/tmp-glibc/work/i686-linux/ncurses-native/5.9-r15.1/ncurses-5.9/ncurses/curses.priv.h:283:0,
                 from ../ncurses/lib_gen.c:19:
_13283.c:835:15: error: expected ')' before 'int'
...
log file is located at /.../tizen-distro/build/tmp-glibc/work/i686-linux/ncurses-native/5.9-r15.1/temp/log.do_compile.3455
...
ERROR: Task 927 (virtual:native:/.../tizen-distro/meta/recipes-core/ncurses/ncurses_5.9.bb, do_compile) failed with exit code '1'
```

fix last line in `build/tmp-glibc/work/i686-linux/ncurses-native/5.9-r15.1/build/narrowc/ncurses/lib_gen.c`
```
- mouse_trafo (int * a1, int * a2,
+ NCURSES_EXPORT() (mouse_trafo) (int * a1, int * a2,
```

...(waiting for compile to finish)