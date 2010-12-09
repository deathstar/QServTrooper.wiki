[[Home|https://github.com/deathstar/QServ/wiki/Home/]] | [[Configuration|https://github.com/deathstar/QServ/wiki/Configuration/]] | [[Home|https://github.com/deathstar/QServ/wiki/Home/]] | [[Configuration|https://github.com/deathstar/QServ/wiki/Commands/]]

Thanks for visiting the QServ Wiki! 

The latest available version of QServ is **3.0**. Installing, compiling and starting can all be done in bash. if your computer meets the below requirements, please continue to Install. 

**Requirements**

to get started, you'll need 'make' which comes standard with xCode on mac, and on linux. Make sure you have all the rest of the [[components|http://cube.wikispaces.com/Building+and+Compiling]] as well. If you are using windows, you can download a precompiled binary.
Make sure you also have [[git|http://git-scm.com/download]], and [[cmake|http://www.cmake.org/]].

**Install**

make sure you have cmake, git and the rest of the stuff you need
open a command line, "terminal" on mac and linux.

`cd QServ`

`cmake .`

`make`

`./qserv` to start your server, or `nohup ./qserv &` to run your server in the background, use `killall qserv` to stop the server.

once your done, refer to the [[Configuration page|https://github.com/deathstar/QServ/wiki/Configuration]].

**Common problems**

`segmentation fault` - this is a common problem, and we are working on it. Continually try restarting the server, eventually the IRC Bot will send an on-time ping to the server and it will launch correctly.

`./qserv: No such file or directory` - you forgot to use 'make'

`make: command not found` - you don't have make, mac users install [[xCode|http://developer.apple.com/technologies/tools/xcode.html]], linux users: [[click here|http://www.linuxforums.org/forum/mandriva-linux/87569-how-install-make.html]]

`master server registration failed: failed pinging server` - you haven't forwarded your ports correctly, refer to [[this|http://quadropolis.us/node/2525]]



