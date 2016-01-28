## gcc-5.3.0 in RPi2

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
../gcc-5.3.0/configure --prefix=/usr/local --disable-multilib \
--with-system-zlib --enable-languages=c,c++
```

make
```
make -j4
```

**under construction**