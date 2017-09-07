Before checking for master mode manually, try running fluxion with the process killer flag:
```
export FLUXIONWIKillProcesses=1; ./fluxion.sh
```
If this does not work, continue reading, otherwise you're good to go.

To verify your driver supports master mode with hostpad, try the following.<br>
Pick an interface you'd like to use and switch it to monitor mode:
```
airmon-ng start wlanX
```
**Alternatively**, try:
```
ip link set wlanX down
iwconfig wlanX mode monitor
ip link set wlanX up
```
**Alternatively**, try:
```
ifconfig wlanX down
iwconfig wlanX mode monitor
ifconfig wlanX up
```
Check the interface is in monitor mode by looking for "Mode:Monitor" after running:
```
iwconfig wlanX
```
Now, create a test configuration file with the following content:
```
interface=wlanX
driver=nl80211
ssid=TestAP
channel=1
```
Save it as hostapd.conf, then try starting hostapd with it:
```
hostapd hostapd.conf
```
You should get a screen saying:
```
Configuration file: hostapd.conf
Using interface wlanX with hwaddr XX:XX:XX:XX:XX:XX and ssid "TestAP"
wlanX: interface state UNINITIALIZED->ENABLED
wlanX: AP-ENABLED
```
If this looks fine, check with another device (like a phone/tablet) if a new AP is available.<br>
The AP will not have any routes, but it should spawn and you should see it available.<br>
<br>
If all the steps succeeded and you're able to see a new wireless network, your driver supports master mode with hostapd.<br>
To kill hostapd, simply do ctrl+c.