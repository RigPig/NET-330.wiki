- Note the full DHCP exchange via the figure below

![image](https://github.com/user-attachments/assets/add7408e-9208-44f2-9e56-f5ef78669c63)

We observe 6 packets. The first being `ipconfig /release`, the release of my current DHCP lease. This is picked up by the configured DHCP server with an address of `216.93.150.162`.

![image](https://github.com/user-attachments/assets/9a88177b-6979-4090-8791-69c17d04f844)

The second packet, a DHCP discover, is my device broadcast to anyone who will listen, so I can be directed to a DHCP server and be given an IP.

The third packet, a DHCP offer, is the DHCP server giving me an IP. The source is from an interface very close to my default gateway, just 3 addresses off. The destination is me, the client. We can see further in the screenshot below the offered subnet masks and that I was also offered DNS servers.

![image](https://github.com/user-attachments/assets/86792066-2dd3-4ff4-bfa4-4872e1f93bea)

The fourth packet is my client formally asked for the IP info the server sent in the offer packet. Note the source is 0.0.0.0 because I haven't technically completed the DHCP exchange yet.

![image](https://github.com/user-attachments/assets/e52783f1-e910-46f0-ba54-811b2b5e5533)

The last packet, DHCP ACK, is from another interface very close to my default gateway. It originates from the DHCP server, though, and is the server accepting my request for the lease it sent me in the offer. 

-Note the source address being within the same network as my default gateway, but that IP itself is unreachable by me after the exchange. 

![image](https://github.com/user-attachments/assets/27b7a2e9-dea8-4f85-94fe-1e9426887bdc)


![image](https://github.com/user-attachments/assets/02244b4a-d5a7-4234-9ce9-1bee1ff350af)



