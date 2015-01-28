Intel graphics usually works very well with linux.    
This is what you need to do to have the best of you graphics card.

## Installation

You basically need to install:
* xf86-video-intel
* mesalib (comes with xorg-server)

### Tips
If you are seeing you screen tearing, you should add these lines:

```
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "TearFree"    "true"
EndSection   
```
In your xorg.conf or in a separated e.g /etc/X11/xorg.conf.d/30-intel.conf file.  
This will prevent you screen from tearing.