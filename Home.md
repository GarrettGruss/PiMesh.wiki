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
`nano ~/start-batman-adv.sh`
```bash
#!/bin/bash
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
Make the start-batman-adv.sh file executable with command
```bash
chmod +x ~/start-batman-adv.sh
```


***
#Assign IP Addresses
To allow communication between nodes, assign static IP addresses.

Assign a Static IP Address: (Use different IPs for each node to avoid conflicts.)
```bash
sudo ifconfig wlan0 192.168.1.1 netmask 255.255.255.0
```
Replace 192.168.1.1 with a unique IP for each node (e.g., 192.168.1.2, 192.168.1.3, etc.).

***
#Set Up B.A.T.M.A.N. Advanced
**Enable B.A.T.M.A.N. on the Interface:**
```bash
sudo batctl if add wlan0
```

**Bring Up the bat0 Interface:**
```bash
sudo ip link set up dev bat0
```

**Assign an IP Address to bat0:**
```bash
sudo ip addr add 192.168.2.1/24 dev bat0
```
Use a different subnet (e.g., 192.168.2.x) for bat0.

***
#Automate Mesh Network Setup
To automatically set up the mesh network at boot:

**Create a Script:**
```bash
sudo nano /etc/mesh-setup.sh
```

**Add the Following Commands:**
```bash
#!/bin/bash
ip link set wlan0 down
iw wlan0 set type mp
iw wlan0 mesh join MESH_SSID freq 2412
ip link set wlan0 up
ifconfig wlan0 192.168.1.1 netmask 255.255.255.0
```
Update the IP address for each node.

**Make the Script Executable**
```bash
sudo chmod +x /etc/mesh-setup.sh
```

**Run the Script at Boot**: Edit rc.local to execute the script:
```bash
sudo nano /etc/rc.local
```

**Add this line before exit 0**

```bash
/etc/mesh-setup.sh &
```

***
#Test the Mesh Network
**Ping Other Nodes**
```bash
ping 192.168.1.2
```

Verify Mesh Neighbors:
```bash
sudo iw wlan0 station dump
```

**If using B.A.T.M.A.N. Advanced, check neighbors:**
```bash
sudo batctl n
```