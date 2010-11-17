Thanks for visiting the QServ Wiki! 

This mod is about simplicity, elegance and convince.

**Requirements**

to get started, you'll need 'make' which comes standard with xCode on mac, and on linux. Make sure you have all the rest of the [[components|http://cube.wikispaces.com/Building+and+Compiling]] as well. If you are using windows, you can download a precompiled binary.
You will also need to install the [[geoip library|http://geolite.maxmind.com/download/geoip/api/c/GeoIP-1.4.6.tar.gz]]

**Install**

Windows

 download a precompiled version by clicking on the big "Download" button at the top right of the Source page. Configure your server in server-init.cfg and run server.bat to start QServ.

Mac

open terminal

download qserv by typing `git clone git://github.com/deathstar/QServ.git`

ensure that the qserv folder is named "qserv"

download [[GeoIP|http://geolite.maxmind.com/download/geoip/api/c/GeoIP-1.4.6.tar.gz]]

'cd GeoIP-1.4.6.tar.gz;' to change directories to GeoIP

'./configure; make; make check; make install'

`cd qserv` to change directories to qserv

`make` to compile the code

make sure you've configured the server in server-init.cfg

`./qserv` to start the server

**Common problems**

`./qserv: No such file or directory` - you forgot to use 'make'

`make: command not found` - you don't have make, mac users install [[xCode|http://developer.apple.com/technologies/tools/xcode.html]], linux users: [[click here|http://www.linuxforums.org/forum/mandriva-linux/87569-how-install-make.html]]

`master server registration failed: failed pinging server` - you haven't forwarded your ports correctly, refer to [[this|http://quadropolis.us/node/2525]]




