# Use your own router login page
After successfully cloning the repo., you can move into the fluxion/scripts directory.
![](http://i.imgur.com/QXjf5ew.png)
<br>
## Requirements
Before you execute the script make sure you have all dependencies installed.
In debian, or its derivatives (Kali, Ubuntu, ...), you can do this by running:
```
[sudo] apt-get install cutycapt httrack
```
If you use another OS, simply replace the package manager "apt-get" with your system's default package manager; e.g. in centos, yum, etc.

In arch the installation is simple.
```
[sudo] pacman -S httrack
yaourt cutycapt --noconfirm
```
If you don't have yaourt installed, you can install it by running:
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
After installing all required dependencies, you're ready to rock. Simply execute the script:
```
bash router.sh
```
**Sample output**
<br>
![](http://i.imgur.com/x9P0PT6.png)
<br>
You can find the router'S login page in: <br>
```sites/192.168.X.1```<br><br>
**Sample output**
<br>
![](http://imgur.com/gAmfohN.png)
<hr>

## Add it in fluxion