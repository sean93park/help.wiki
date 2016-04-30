Welcome to the help wiki!

***
## Learning C&#35;
* http://www.tutorialspoint.com/csharp/index.htm

### Learn C# and .NET Apps for Windows

* [Tutorial 1: Create a Picture Viewer](https://msdn.microsoft.com/en-us/library/dd492135.aspx)

***
## Ubuntu

### Open remote server in desktop nautilus
```
nautilus-connect-server
```


### New Ubuntu

#### Setup
```
sudo apt-get update
sudo apt-get install ssh vim samba git build-essential
sudo smbpasswd –a <userid>
sudo vi /etc/samba/smb.conf
(enable home)
```
set option to global
```
nt acl support = no
```
set option to share
```
map archive = no
```
restart
```
sudo service smbd restart
```
##### Ubuntu 14.04.03 x86-64
AND dont't upgrade! It'll break versions when installing packages

#### Disable HUD ALT and SUPER key hook
* http://askubuntu.com/questions/151951/how-do-i-prevent-ubuntu-from-capturing-the-alt-key-to-show-the-hud
```
sudo apt-get install compizconfig-settings-manager
```
* run `ccsm` > `Ubuntu Unity Plugin`
 

#### mount usb disk to some place
edit `/etc/fstab`
```
UUID=e94d9f59-7adb-47fc-85bc-2baf274db309 /home/(myid)/usbdisk ext4 noauto,exec,rw,user 0 2
```

## git

### config

```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

***
## Bootable USB
google `universal usb installer`
* http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/

***
## emacs
http://www.gnu.org/software/emacs/manual/html_node/emacs/index.html

***
## Sublime Text 2
* https://github.com/SublimeText/TrailingSpaces
* http://stackoverflow.com/questions/10153998/sublime-text-2-view-whitespace-characters



