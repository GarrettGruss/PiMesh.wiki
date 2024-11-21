# Understanding ULA in IPv6
Unique Local Addresses (ULAs) in IPv6 are designed for private use within an organization or a limited scope, similar to private IPv4 addresses (e.g., 192.168.x.x). The ULA format is:

```arduino
fc00::/7
```
* The first 7 bits are fixed as fc or fd.
* The next 1 bit (L bit) determines whether the address is globally managed (0) or locally managed (1).
* The subsequent 40 bits form a randomly generated global ID, ensuring uniqueness across different networks.
* The remaining 16 bits can be used for subnets.
For decentralized assignment, locally managed ULAs (`fd00::/8`) are preferred, as they do not require coordination with a central authority.

# Decentralized IP Assignment in BATMAN-adv Mesh
A BATMAN-adv mesh network is inherently decentralized and designed for dynamic environments. Here’s how ULA addresses can be assigned in such a setup:

**1. Random Generation of ULA Prefix**
Each node independently generates a ULA prefix following these steps:
* Generate a random 40-bit global ID to avoid conflicts with other nodes' ULA prefixes.
   * Example: `fdxx:xxxx:xxxx::/48`, where the x values are random.
   * Use a secure random generator to ensure uniqueness.
* Use this prefix for the node's local subnet and any addresses it assigns to devices or services.

**2. Assigning Interface Addresses**
Each node assigns itself a unique IPv6 address using its ULA prefix. For instance:
* The node could assign itself fdxx:xxxx:xxxx::1 as its primary address.

**3. Automatic Collision Avoidance**
To prevent overlapping ULA prefixes:
* Nodes in the mesh should periodically announce their ULA prefixes using BATMAN-adv’s distributed announcement mechanisms.
* If a node detects a conflicting prefix (another node with the same ULA), it generates a new random ULA prefix and reconfigures itself.

**4. Stateless Address Autoconfiguration (SLAAC)**
* Devices connected to a node can use SLAAC to generate their own IPv6 addresses based on the node's ULA prefix.
* The node provides the network prefix (`fdxx:xxxx:xxxx::/64`) in Router Advertisement (RA) messages.

**5. BATMAN-adv Integration**
* BATMAN-adv propagates connectivity information throughout the mesh. Each node advertises its own ULA and any assigned device addresses as part of the routing process.
* Nodes use BATMAN-adv's Layer 2 capabilities to resolve routes dynamically, ensuring packets reach their destination.

**6. Optional: Node Identification in Addresses**
* Incorporate part of the node's unique identifier (e.g., MAC address or BATMAN-adv originator ID) into its IPv6 address for additional uniqueness.
   * For example: `fdxx:xxxx:xxxx::<node-id>`.
# generate_ula.py
generate_ula.py is used to perform automatic ULA self-assignment.

**Make sure the startup script gets called by editing file /etc/rc.local as root user, e.g.**
`sudo nano /etc/rc.local`
and insert:
```bash
python3 /usr/local/bin/generate_ula.py
```
before the last line: exit 0

**Verify the Result**
Check the assigned IP address:

```bash
ip addr show bat0
```
Verify that the ULA prefix is correctly assigned to the interface.