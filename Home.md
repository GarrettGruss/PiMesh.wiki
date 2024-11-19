**Update System**
```bash
sudo apt update && sudo apt upgrade -y
```

**Install Required Tools**
```bash
sudo apt install wireless-tools iw batctl net-tools -y
```
***
**Configure Mesh Networking**
Identify the Wireless Interface:
```bash
iw dev
```
Note the interface name (e.g., wlan0).

**Bring Down the Wi-Fi Interface:**
```bash
sudo ip link set wlan0 down
```

**Set the Interface to Mesh Mode:**
```bash
sudo iw wlan0 set type mp
```

**Join the Mesh Network: Replace MESH_SSID with your desired mesh network name.**
```bash
sudo iw wlan0 mesh join MESH_SSID freq 2412
```
freq specifies the frequency in MHz (2412 for channel 1).
All nodes must use the same MESH_SSID and frequency.

**Bring Up the Wi-Fi Interface:**
```bash
sudo ip link set wlan0 up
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