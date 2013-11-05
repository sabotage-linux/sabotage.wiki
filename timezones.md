by installing the "timezones" package, a couple of timezone description files are installed into /share/zoneinfo.
musl supports timezones via the POSIX TZ environment variable, so you should set that one in your ~/.profile or in /etc/profile. glibc also supports /etc/localtime (a copy or symlink of one of the zoneinfo files).

### example values for the TZ env var:
* `TZ=Europe/Berlin` musl will read the zoneinfo file /share/zoneinfo/Europe/Berlin whenever localtime() is called the first time by an app.
* `TZ=/etc/localtime` musl will read the zoneinfo file /etc/localtime whenever localtime() is called the first time by an app. this file should be a copy or symlink to a some zoneinfo file as described in the above paragraph.
* `TZ=GMT-2` musl will set the timezone to GMT+2 (in POSIX, the meaning of the +/- is reversed)
* `TZ="CET-1CEST,M3.5.0,M10.5.0/3"` should be equivalent to setting Europe/Berlin, except that no zoneinfo file needs to be read (this string is the last "line" from the zoneinfo file, which consists of 2 binary parts and this human readable string).

### links:
* http://www.linuxfromscratch.org/hints/downloads/files/time.txt
* http://wiki.musl-libc.org/wiki/Environment_Variables#TZ
