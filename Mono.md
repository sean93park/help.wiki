## Build Mono from source

### Prerequisite
```
sudo apt-get install build-essential git autoconf libtool automake
```

### Get the source
```
git clone https://github.com/mono/mono.git
cd mono
```
checkout latest version(4.2.2.10 as of writing this, from tag) and checkout as `mono-4.2.2.10-ts`.
```
git checkout mono-4.2.2.10
git checkout -b mono-4.2.2.10-ts
```

May have to init git sub modules if `git://` is blocked, if behind firewall.
Edit `.gitmodules` file and change `git://` to `https://` and fetch submodules
```
vim .gitmodules
# do the edit...

# download submodules
git submodule update --init --recursive
```

### Build

Prepare
```
export PREFIX=/opt/local
PATH=$PREFIX/bin:$PATH
./autogen.sh --prefix=$PREFIX

# download monolite at mcs/class/lib/monolite
make get-monolite-latest
```

Build and install
```
make -j2
sudo make install
```

### Reference
* http://www.mono-project.com/docs/compiling-mono/linux/