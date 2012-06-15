[[Installation|https://github.com/deathstar/QServ/wiki/Home/]] | [[Configuration|https://github.com/deathstar/QServ/wiki/Configuration/]] | [[Commands|https://github.com/deathstar/QServ/wiki/Commands/]] 

Thanks for visiting the QServ Wiki! 

The latest available version of QServ is the new, improved, super-fast **10**: Viper. Installing, compiling and starting can all be done in Terminal. if your computer meets the below requirements, please continue to Install. 

**Requirements**

to get started, you'll need 'make' which comes standard with xCode on mac, and on linux. Make sure you have all the rest of the [[components|http://cube.wikispaces.com/Building+and+Compiling]] as well. If you are using windows, you can [[download a precompiled binary|https://github.com/deathstar/QServ/downloads]] or use [[Cygwin|http://www.cygwin.com]], though programs compiled with Cygwin may have limited functionality.
Make sure you also have [[git|http://git-scm.com/download]], [[cmake|http://www.cmake.org/]] and [[GeoIP|http://geolite.maxmind.com/download/geoip/api/c/]].

For help with installing GeoIP (player country identification) check out this [[guide|http://geolite.maxmind.com/download/geoip/api/ruby/INSTALL]] or if you would like to install QServ without GeoIP, [[click here|https://github.com/deathstar/QServ/downloads]].

**Install**

Ensure you have the above requirements to compile QServ and avoid errors

`cd QServ`

`cmake .`

`make`

`./qserv` to start your server, or `nohup ./qserv &` to run your server in the background, use `killall qserv` to stop the server.

once your done, refer to the [[Configuration page|https://github.com/deathstar/QServ/wiki/Configuration]].

**Common problems**

`Master server registration to sauerbraten.org failed (failed pinging server)` - you haven't forwarded your server ports correctly, refer to [[this|http://quadropolis.us/node/2525]]

`/Users/username/QServ/fpsgame/server.cpp:2:19: error: GeoIP.h: No such file or directory` - you do not have the GeoIP library installed

`./qserv: No such file or directory` - you forgot to use 'make'

`make: command not found` - you don't have make, mac users install [[xCode|http://developer.apple.com/technologies/tools/xcode.html]], linux users: [[click here|http://www.linuxforums.org/forum/mandriva-linux/87569-how-install-make.html]], windows users can use [[Cygwin|http://www.cygwin.com]] to make, though functionality may be affected, otherwise this problem is obsolete.




