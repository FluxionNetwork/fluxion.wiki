# Install custom driver for rtl8812au chipset

**Steps to get monitor mode working: <br><br>**
`git clone https://github.com/astsam/rtl8812au`<br>
`cd rtl8812au`<br>
`git checkout v5.1.5`<br>
`sudo make`<br>
`sudo make install`<br><br>
**Reboot**
<br>
If you get build issues, be sure to have your headers installed:<br>
`sudo apt-get install linux-headers-$(uname -r)`<br>
or<br>
`sudo apt-get install linux-headers-amd64`<br>
<br>
To set the AWUS036ACH into monitor mode, you have to do it with iwconfig:<br>
`sudo ip link set wlan0 down`<br>
`iwconfig wlan0 mode monitor`<br>
`sudo ip link set wlan0 up`<br><br>
**Now you can start airodump-ng:<br>**
`airodump-ng wlan0`<br>