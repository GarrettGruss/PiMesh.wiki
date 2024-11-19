Method 1: Using BATMAN-Adv (Better Approach to Mobile Adhoc Networking)
Steps:
1. Install Dependencies
Update and install the necessary tools:

bash
Copy code
sudo apt update
sudo apt install batctl iw wireless-tools
2. Enable BATMAN-Adv
Load the BATMAN-Adv kernel module:

bash
Copy code
sudo modprobe batman-adv
3. Configure Wi-Fi Interface
Identify your Wi-Fi interface:

bash
Copy code
iwconfig
Bring the interface down and configure it:

bash
Copy code
sudo ip link set wlan0 down
sudo iwconfig wlan0 mode ad-hoc
sudo iwconfig wlan0 essid "MeshNetwork"
sudo iwconfig wlan0 ap 02:12:34:56:78:9A
sudo iwconfig wlan0 channel 1
sudo ip link set wlan0 up
4. Add Interface to BATMAN-Adv
Add the Wi-Fi interface to BATMAN-Adv and bring up the bat0 interface:

bash
Copy code
sudo batctl if add wlan0
sudo ip link set up dev bat0
Save and apply these configurations to start your BATMAN-Adv mesh network.