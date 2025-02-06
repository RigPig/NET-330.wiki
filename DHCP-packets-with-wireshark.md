- Note the full DHCP exchange via the figure below

![image](https://github.com/user-attachments/assets/add7408e-9208-44f2-9e56-f5ef78669c63)

We observe 6 packets. The first being `ipconfig /release`, the release of my current DHCP lease. This is picked up by the configured DHCP server with an address of `216.93.150.162`.

![image](https://github.com/user-attachments/assets/9a88177b-6979-4090-8791-69c17d04f844)

The second packet, a DHCP discover, is my device broadcast to anyone who will listen, so I can be directed to a DHCP server and be given an IP.

The third packet, a DHCP offer,