# Design

**Subnet table**

![image](https://github.com/user-attachments/assets/41f98028-6af1-4b03-8754-7bcc186507f7)

Packet Tracer Workspace

![image](https://github.com/user-attachments/assets/876bb712-1a34-4a9f-ad69-90d5264c62eb)

# Build

**Configure Hospital Router**

* Enable Routing

![image](https://github.com/user-attachments/assets/ce2e245d-5c93-45d3-8406-af219252a7c6)

* Add VLANs to Router

![image](https://github.com/user-attachments/assets/8424a72e-61ca-41c0-959b-7442c80cf642)

* Add IP addresses to VLAN interfaces

![image](https://github.com/user-attachments/assets/f1d49e82-8d3e-4c7d-94b8-76b06c178d70)

* Configure trunk ports to connect router and edge switch

![image](https://github.com/user-attachments/assets/6a7cb036-5048-4791-ab6e-e8ef0aa97d15)

**Configure North-Core Switch (can copy to South Later)**

* Add VLANS

![image](https://github.com/user-attachments/assets/f3e388da-3133-48b6-bd4a-d01e42e8df0c)

- Configure Trunk Port to Router

![image](https://github.com/user-attachments/assets/544f0886-7bdc-4639-81a7-b1e4720ba7bb)

![image](https://github.com/user-attachments/assets/3a7919ee-a424-4ea5-9aeb-9357ab7bdb82)

**Configure North Wing Edge Switch (can copy to South later)**

- Assign 6 ports to Clinic

- Assign 4 ports to Visitor

- Assign 6 ports to Office

- Configure trunk port to connect core switch

![image](https://github.com/user-attachments/assets/87338466-5c9b-4b04-876f-fe7fb5c96f50)

**Configure Data-Center-Core Switch**

![image](https://github.com/user-attachments/assets/e4fab82a-ab57-424f-afd8-c55af2069d58)

**Configure DHCP Server**

- Set Static IP Address for DHCP Server

![image](https://github.com/user-attachments/assets/f516621a-e17a-4299-8854-6dfccf31666f)

![image](https://github.com/user-attachments/assets/fac083ec-5703-472d-980e-1c3f8783d910)

- Create DHCP Pools

![image](https://github.com/user-attachments/assets/546da20c-90f8-4666-a647-0270305a91af)

- Enable DHCP Helper on Router

![image](https://github.com/user-attachments/assets/cd591c1a-0d7a-4a53-b334-60e62eb1152d)

**Configure Clients in North Wing Edge**

- Problem, the 3560 router only has 2 GB ethernet ports

- I will connect it to the Data Center Core, and then extend connectivity using VLAN trunking.

![image](https://github.com/user-attachments/assets/e599264b-a05a-40bc-a231-a9a17f4e8acb)
![image](https://github.com/user-attachments/assets/fe382b76-1069-4800-95c4-977f0394daa3)




