## How to create pools

-DHCP in the services tab

- We outline the gateway (in this scenario it is the VLANs interface)
- We outline the start IP for the DHCP leases and the subnet mask, number of users
-Can provide a DNS server if you want

![image](https://github.com/user-attachments/assets/6900e3d8-4542-490f-a882-9e56b7247536)


## Assigning ip helper addresses

- If a DHCP server is on a different network, clients broadcasts for DHCP won't reach it. We assign an ip helper address so the router can send the clients to the DHCP server.

![image](https://github.com/user-attachments/assets/aae35d1b-b174-43f4-b877-2e59cb03441f)
