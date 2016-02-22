### Settings

##### Show Computer at desktop
* Personal

##### Custom background color
```
control /name Microsoft.Personalization /page pageWallpaper
```

##### Wheel invert
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\HID\(something)\(another)\Device Parameters
```
* Set `FlipFlopHScroll` to 1
* Set `FlipFlopWheel` to 1
* Reboot

##### Map Caps lock to CTRL
```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layout]
"Scancode Map"=hex:00,00,00,00,   00,00,00,00,   02,00,00,00,   1d,00,3a,00,  00,00,00,00
```

##### Visual Studio 2015 Install

##### Install GOM player