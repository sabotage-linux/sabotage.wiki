### Requirements
Hardware accelerated video usually requires firmware built into kernel.  
Install linux-firmware(-git) and see [[Radeon|Radeon]] for detailed instructions.  

Nouveau users will usually need to extract firmware blob from NVidia binary.  
See <https://nouveau.freedesktop.org/VideoAcceleration.html> for instructions.  
Some cards need firmware from linux-firmware as well, see [here](https://wiki.gentoo.org/wiki/Nouveau#Firmware).  

For Intel, separate drivers needs to be built, these are not packaged yet.  
Some Intel GPUs require additional firmware, some don't.  

### Installation
Video acceleration via VA-API can be enabled by installing libva:
```
butch install libva libva-utils
```
Libva is optional dependency for mesalib, ffmpeg, mpv etc.  
_If_ you have those installed, rebuild is necessary.  

For Nouveau and Intel
```
butch rebuild mesalib-standard ffmpeg mpv
```
For Radeon:
```
butch rebuild mesalib-radeon ffmpeg mpv
```
If you have correct firmware in kernel and rebuild was successfully finished,  
you can run ```vainfo``` which will display your driver and supported profiles.  

### Using
Play video with acceleration:
```
mpv -vo vaapi --hwdec=vaapi file.mkv
```
MPEG-4 acceleration is disabled by default. It can be enabled with envvar:
```
export VAAPI_MPEG4_ENABLED=true
```
With hardware acceleration, CPU usage of my old Pentium4 dropped from  
100% to 1% and it can actually decode 1080p content from Youtube flawlessly.
### More info and troubleshooting
Arch Linux wiki page about [Hardware video acceleration](https://wiki.archlinux.org/title/Hardware_video_acceleration)  
Gentoo wiki page about [VA-API](https://wiki.gentoo.org/wiki/VAAPI)