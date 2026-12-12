# lan-vlan-mac-flooding-lab
Practical MAC Flooding lab under GNS3 (Cisco, Kali Linux, Wireshark) & CAM table saturation overview.
## Lab Environment
- **Simulation:** GNS3
- **Network Device:** Cisco Switch (`Et2/0`)
- **Attacker Machine:** Kali Linux
- **Traffic Analysis:** Wireshark

## Key Results
- **Before the attack:** `2` dynamic entries in the MAC address table.
- **During the attack:** Saturated up to `6,877` dynamic entries on interface `Et2/0`.

## Mitigation & Takeaways
- Saturation of the CAM table can degrade switching behavior and expose local traffic.
- Enabling **Port Security** (limiting MAC addresses per port and defining violation actions) helps protect Layer 2 access.

 > *Note: Performed in an isolated virtual lab environment for educational purposes only.*
 ## Tools & Software Used
- **Network Lab:** GNS3, Cisco Switch, Kali Linux, Wireshark
- **Presentation & Video Editing:** Slide deck, Recordly
  
## Reproducing the Lab (Educational Environment Only)
1. Set up a topology in **GNS3** with a **Cisco Switch**, a **Kali Linux** VM, and **Wireshark** capturing on the target link.
2. Check initial MAC table entries on the switch (e.g., interface `Et2/0`) before running the test.
3. Run the lab test from **Kali Linux** and observe how dynamic MAC entries increase on `Et2/0`.
4. Apply **Port Security** on the switch interface and test how unauthorized MAC addresses are handled.
