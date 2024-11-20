**Update System**
```bash
sudo apt update && sudo apt upgrade -y
```

**Install Required Tools**
```bash
sudo apt install batctl -y
```

**Stop the DHCP process from trying to manage the wireless lan interface by issuing the following command :**
```bash
echo 'denyinterfaces wlan0' | sudo tee --append /etc/dhcpcd.conf
```
**For Network Manager:**
Create a configuration file to ignore wlan0:

```bash
sudo nano /etc/NetworkManager/conf.d/ignore-wlan0.conf
```

Add the following content:
```plaintext
[keyfile]
unmanaged-devices=interface-name:wlan0
```

Restart Network Manager:
```bash
sudo systemctl restart NetworkManager
```
***
**Configure Mesh Networking**
Using your preferred editor create a file ~/start-batman-adv.sh
`nano /usr/local/bin/start-batman-adv.sh`
```bash
#!/bin/bash
# batman-adv interface to use
sudo batctl if add wlan0
sudo ifconfig bat0 mtu 1468

# Tell batman-adv this is a gateway client
sudo batctl gw_mode client

**Make sure the startup script gets called by editing file /etc/rc.local as root user, e.g.**
`sudo nano /etc/rc.local`
and insert:
```bash
/usr/local/bin/start-batman-adv.sh &
```
before the last line: exit 0

#Client Mode
***
# Activates batman-adv interfaces
# todo: Make the following settings configurable in a config file.
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode ad-hoc
sudo iwconfig wlan0 essid "MeshNetwork"
sudo iwconfig wlan0 channel 1
sudo ifconfig wlan0 up
sudo ifconfig bat0 up
```
Make the start-batman-adv.sh file executable with command
```bash
chmod +x ~/start-batman-adv.sh
```

#Gateway Mode
***

#Bridge Mode
***