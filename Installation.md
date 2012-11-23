## Macintosh 

### What you need
- make (comes with xCode)
- CMake
- GeoIP for mac (optional)

### Installing & Compiling
- Open "Terminal" (Applications/Utilities)
- Type: git clone git://github.com/deathstar/QServ.git
- Change directories to the QServ file (type: cd NAMEOFQSERVFOLDER)
- Type: cmake .; make

- You're all set! To start QServ, use ./qserv
- If you want to run QServ in the background use: nohup ./qserv &