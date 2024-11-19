Update System
```bash
sudo apt update && sudo apt upgrade -y
```

Install Required Tools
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