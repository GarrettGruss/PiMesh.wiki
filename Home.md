# Setup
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
Using your preferred editor create a file ~/start-batman-adv.sh
`nano /usr/local/bin/start-batman-adv.sh`

Make the start-batman-adv.sh file executable with command
```bash
chmod +x ~/start-batman-adv.sh
```

**Make sure the startup script gets called by editing file /etc/rc.local as root user, e.g.**
`sudo nano /etc/rc.local`
and insert:
```bash
/usr/local/bin/start-batman-adv.sh &
```
before the last line: exit 0

# Client Mode

```bash
#!/bin/bash
# /usr/local/bin/start-batman-adv.sh
# batman-adv interface to use
sudo batctl if add wlan0
sudo ifconfig bat0 mtu 1468

# Tell batman-adv this is a gateway client
sudo batctl gw_mode client

# Activates batman-adv interfaces
# todo: Make the following settings configurable in a config file.
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode ad-hoc
sudo iwconfig wlan0 essid "MeshNetwork"
sudo iwconfig wlan0 channel 1
sudo ifconfig wlan0 up
sudo ifconfig bat0 up
```

#  Gateway Mode
Install the DHCP software with command : `sudo apt-get install -y dnsmasq`
Configure the DHCP server by editing the dnsmasq.conf file as root user: `sudo nano /etc/dnsmasq.conf`
and add the following lines to the end of the file:
```bash
interface=bat0
dhcp-range=192.168.199.2,192.168.199.99,255.255.255.0,12h
```
Change the startup file to add the routing rules to forward mesh traffic to the home/office network and do the Network Address Translation on the reply. Set the node as a mesh gateway and also configure the gateway interface IP address. To do this update the start-batman-adv.sh file and change the content to:
```bash
#!/bin/bash
# /usr/local/bin/start-batman-adv.sh
# batman-adv interface to use
sudo batctl if add wlan0
sudo ifconfig bat0 mtu 1468

# Tell batman-adv this is an internet gateway
sudo batctl gw_mode server

# Enable port forwarding
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth0 -o bat0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i bat0 -o eth0 -j ACCEPT

# Activates batman-adv interfaces
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode ad-hoc
sudo iwconfig wlan0 essid "MeshNetwork"
sudo iwconfig wlan0 channel 1
sudo ifconfig wlan0 up
sudo ifconfig bat0 up
sudo ifconfig bat0 192.168.199.1/24
```

# Bridge Mode
1. Install the bridge utilities using command : `sudo apt-get install -y bridge-utils`
2. Create an interface config for the eth0 interface. This will allow the ethernet port to be hotplugged, which means the ethernet cable can be connected and disconnected. Do this by creating file **/etc/network/interfaces.d/eth0** as root user `sudo nano /etc/network/interfaces.d/eth` and setting the content to:
```bash
#!/bin/bash
# batman-adv interface to use
sudo batctl if add wlan0
sudo ifconfig bat0 mtu 1468

sudo brctl addbr br0
sudo brctl addif br0 eth0 bat0

# Tell batman-adv this is a gateway client
sudo batctl gw_mode client

# Activates batman-adv interfaces
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode ad-hoc
sudo iwconfig wlan0 essid "MeshNetwork"
sudo iwconfig wlan0 channel 1
sudo ifconfig wlan0 up
sudo ifconfig bat0 up

# Restart DHCP now bridge and mesh network are up
sudo dhclient -r br0
sudo dhclient br0
```