[[Installation|https://github.com/deathstar/QServ/wiki/Home/]] | [[Configuration|https://github.com/deathstar/QServ/wiki/Configuration/]] | [[Commands|https://github.com/deathstar/QServ/wiki/Commands/]] |
[[GeoIP Installation|https://github.com/deathstar/QServ/wiki/GeoIP-Installation/]] |
[[QServ Installation|https://github.com/deathstar/QServ/wiki/QServ-Installation/]] 

## Mac
- Download the [GeoIp Library](http://webscripts.softpedia.com/dyn-postdownload.php?p=64878&t=0&i=1)
- Change directories to the GeoIP Library `cd GeoIP-1.4.8`
- Authenticate by typing `sudo su`
- Type `./configure; make; make install`

**You're all set!** Now you can see where people are from. 

## Windows
- Download the GeoIP C Library 
- Install it 
- If you don't have time, disable GeoIP in the server-init.cfg: enablegeoip 0 (under Miscellaneous)

## Linux
- Download the [GeoIp Library](http://webscripts.softpedia.com/dyn-postdownload.php?p=64878&t=0&i=1)
- Change directories to the GeoIP Library `cd GeoIP-1.4.8`
- Authenticate by typing `sudo su`
- Type `./configure; make; make install`

**You're all set!** Now you can see where people are from. 