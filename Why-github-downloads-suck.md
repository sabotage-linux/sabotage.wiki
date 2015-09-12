# HTTPS only
HTTPS is a nice feature to have *additionally* to regular HTTP downloads.
HTTPS only though is an unnecessary restriction and make it impossible to download with older clients
or embedded devices (think NAS, routers, home-theater boxes etc) which typically ship busybox wget which doesn't implement support for HTTPS.
# No choice of compression algorithm
Github tag downloads are only available as .zip (which is for windows people) and .tar.gz.
usually one would want the download as tar.xz, which compresses up to 50% better, and so has a considerable impact on download transfer times and harddisk usage.
# Without guarantee of integrity
Github downloads are created on the fly and come without guarantee that the checksum or filesize will not change once github servers are updated to a newer version of gzip.
This will break automated download scripts which do checksum verification.
# autoconf-dilemma
many projects are using autoconf, which is designed such that the developer of the source code package creates
a configure script as part of the release workflow. since configure scripts are huge, generated, and change often they are usually not checked-in into the source code repo. as a result lazy maintainers leave the onus to create the portable configure script to the user, which has to have the right versions of autoconf, automake, libtool, and all the m4 macros of all the used libraries. usage of "autogen.sh" puts a lot of burden and dependencies on the consumer, which can easily be avoided if the portable configure script is created as part of a proper "make dist" workflow, which results in a designated release tarball hosted on some other service than github.