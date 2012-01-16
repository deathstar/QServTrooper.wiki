[[Installation|https://github.com/deathstar/QServ/wiki/Home/]] | [[Configuration|https://github.com/deathstar/QServ/wiki/Configuration/]] | [[Commands|https://github.com/deathstar/QServ/wiki/Commands/]] 

Thanks for visiting the QServ Wiki! 

The latest available version of QServ is **8.0**: PROServer. Installing, compiling and starting can all be done in Terminal. if your computer meets the below requirements, please continue to Install. 

**Requirements**

to get started, you'll need 'make' which comes standard with xCode on mac, and on linux. Make sure you have all the rest of the [[components|http://cube.wikispaces.com/Building+and+Compiling]] as well. If you are using windows, you can download a precompiled binary.
Make sure you also have [[git|http://git-scm.com/download]], [[cmake|http://www.cmake.org/]] and [[GeoIP|http://geolite.maxmind.com/download/geoip/api/c/]].

For help with installing GeoIP (player country identification) check out this [[guide|http://geolite.maxmind.com/download/geoip/api/ruby/INSTALL]] or if you would like to install QServ without GeoIP, [[click here|https://github.com/deathstar/QServ/downloads]].

**Install**

make sure you have cmake, git and the rest of the stuff you need
open a command line, "terminal" on mac and linux.

`cd QServ`

`cmake .`

`make`

`./qserv` to start your server, or `nohup ./qserv &` to run your server in the background, use `killall qserv` to stop the server.

once your done, refer to the [[Configuration page|https://github.com/deathstar/QServ/wiki/Configuration]].

**Common problems**

`/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2:19: error: GeoIP.h: No such file or directory
/Users/x90265/Desktop/QServ/fpsgame/server.cpp: In function ‘void server::parsepacket(int, int, packetbuf&)’:
/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2283: error: ‘GeoIP’ was not declared in this scope
/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2283: error: ‘gi’ was not declared in this scope
/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2284: error: ‘GEOIP_STANDARD’ was not declared in this scope
/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2284: error: ‘GeoIP_open’ was not declared in this scope
/Users/x90265/Desktop/QServ/fpsgame/server.cpp:2285: error: ‘GeoIP_country_name_by_name’ was not declared in this scope
make[2]: *** [CMakeFiles/qserv.dir/fpsgame/server.cpp.o] Error 1
make[1]: *** [CMakeFiles/qserv.dir/all] Error 2
make: *** [all] Error 2` - you do not have the GeoIP library installed

`./qserv: No such file or directory` - you forgot to use 'make'

`make: command not found` - you don't have make, mac users install [[xCode|http://developer.apple.com/technologies/tools/xcode.html]], linux users: [[click here|http://www.linuxforums.org/forum/mandriva-linux/87569-how-install-make.html]]

`Master server registration to sauerbraten.org failed (failed pinging server)` - you haven't forwarded your ports correctly, refer to [[this|http://quadropolis.us/node/2525]]



