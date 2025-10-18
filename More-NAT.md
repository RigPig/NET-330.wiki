After setting interfaces, I set the inside and outside NAT

<img width="987" height="588" alt="nat" src="https://github.com/user-attachments/assets/31b5aad1-0dbd-4644-b779-0c8bd87c77a5" />


- Set default route 

<img width="1013" height="562" alt="defaultroute" src="https://github.com/user-attachments/assets/d62c2d4e-805e-4b6c-b2a7-3118935eb9bf" />

- set NAT pool so all private IPs use this shared public IP

<img width="1055" height="585" alt="natpool" src="https://github.com/user-attachments/assets/27872708-e684-417e-9e0f-90e676321571" />

**Mistake: used an invalid public IP**

I originally did not use a public IP available to the champlain public network.

`ip nat pool telecom 30.0.0.2 30.0.0.2 netmask 255.255.255.0` - 30.0.0.2 as the shared public IP

- set NAT access list so these two subnets can access 

<img width="1033" height="587" alt="accesslist" src="https://github.com/user-attachments/assets/f30f3eab-964b-479b-ac79-d5dc06dbbe9b" />

- Set burlington telecom server default gateway 

<img width="1075" height="581" alt="gateway" src="https://github.com/user-attachments/assets/f8a19d88-6680-481d-ab89-b6908f81f850" />


