# Use your own router login page
After successfully cloned the repo. You can move into fluxion/scripts
![](http://i.imgur.com/QXjf5ew.png)
<br>
## Requirements
Before you execute the script make sure you have all dependencies installed. 
In debian you can do this by following:
```
[sudo] apt-get install cutycapt httrack
```
If you use another OS you simply replace the package manager apt-get with your default package manager e.g. in centos yum etc.

In arch the installation is simple.
```
[sudo] pacman -S httrack
yaourt cutycapt --noconfirm
```
If you don't have yaourt installed you can do this like:
```
pacman -S base-devel
curl -O https://aur.archlinux.org/cgit/aur.git/snapshot/package-query.tar.gz
tar -xvzf package-query.tar.gz
cd package-query
makepkg -si

cd ..
curl -O https://aur.archlinux.org/cgit/aur.git/snapshot/yaourt.tar.gz
tar -xvzf yaourt.tar.gz
cd yaourt
makepkg -si
```

## Clone router page
After installing all required dependencies you now ready to rock. Simple executing the script.
```
bash router.sh
```
**Sample output**
<br>
![](http://i.imgur.com/x9P0PT6.png)
<br>
You can now continue with processing. The router login page is now cloned. You can find the router login page in: <br>
```sites/192.168.X.1```<br><br>
Before you switch to the folder first check if the folder exists. <br>
```ls sites/ | grep 192.168```

**Sample output**
<br>
![](http://imgur.com/gAmfohN.png)

## Add it in fluxion