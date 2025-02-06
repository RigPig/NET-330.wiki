# Fill out a subnet table for 8 VLANS and design it in packet tracer

![{6964AD86-C7B4-4F3A-BB03-5E24C4F3AC1D}](https://github.com/user-attachments/assets/e58f93b6-c804-48d0-b9e6-2415d0974d55)

![{6970A657-1B54-438F-999C-7F5BFDF5E44B}](https://github.com/user-attachments/assets/bf7754cb-74f1-4f18-b787-8ad8e75392b1)

# Inital packet tracer file I need to network

![{F7F04CD6-3F35-4DE9-BF3F-37F8BCF3B1EB}](https://github.com/user-attachments/assets/fe06a5cd-07e9-45d7-956a-bf22e4986b5e)

## Edge Switches
- 100 and 110 vlans to all switches
### Think about it:
FacStaff and student VLAN needs routing to work together logically

![image](https://github.com/user-attachments/assets/4992bb59-da49-469d-b78d-d352f304feb7)
> Global configuration mode

> vlan naming

![image](https://github.com/user-attachments/assets/0c2f189b-cb82-4a36-89f0-1e9a4426fb6e)

- 130 (Lab1) in East-02 switch only
![image](https://github.com/user-attachments/assets/3ec808a3-7775-49da-baa7-72d0c7785db3)

- 140 (Lab2) in West-02 switch only
![image](https://github.com/user-attachments/assets/b8177e45-f4ed-492d-8242-88aa3c66956a)

1.2 
- Assign VLANs to Switch Ports
Assign VLAN 100 (FacStaff) to ports 4-12 on all Edge switches

![image](https://github.com/user-attachments/assets/f012b943-0438-4564-9ae5-6a03a43722cb)

- Assign VLAN 110 (Student) to ports 13-20 on all Edge switches

![image](https://github.com/user-attachments/assets/495a36ef-478d-4def-b10d-71c44714cba4)

- On East-Edge-02, assign VLAN 130 (Lab1) to ports 21-24:

![image](https://github.com/user-attachments/assets/ceaa7cbe-6cd9-416a-90fd-d7fbf2ab10c1)

- On West-Edge-02, assign VLAN 140 (Lab2) to ports 21-24:

![image](https://github.com/user-attachments/assets/cda3c4a0-355e-4a39-a004-b21a3b959a25)

## Connect Devices

- Faculty/Staff PCs to ports 4-12.
- Student PCs to ports 13-20.
- Lab PCs to the correct VLAN-specific ports (21-24).

![image](https://github.com/user-attachments/assets/f55ebdc9-cf5b-4080-9909-14ba1cf74bdd)

- Verification

- `vlan brief` on switch

![image](https://github.com/user-attachments/assets/315196c4-26d9-469a-95e0-0ce8b4f575e0)

- devices should be able to ping devices on same vlan and same switch

![image](https://github.com/user-attachments/assets/5b4f167e-ae7b-4c7c-b886-983902f7c44a)

## Configure Trunking

- On both Core switches (East-Core-Switch-01, West-Core-Switch-01), add VLANs to the database:

![image](https://github.com/user-attachments/assets/dd83a0de-3651-4048-b553-fb94ed894780)

- Configure FastEthernet 0/1 and FastEthernet 0/2 as trunk ports:

![image](https://github.com/user-attachments/assets/31113703-9b70-463a-a0dc-c036f205a248)

`Switch(config)# interface range fastethernet 0/1-2`

`Switch(config-if-range)# switchport mode trunk`

`Switch(config-if-range)# switchport trunk allowed vlan 100,110,130,140`

`Switch(config-if-range)# exit`

## Trunk Configuration on Edge Switches

![image](https://github.com/user-attachments/assets/c2dd34ab-3d3d-433e-bbcb-bee093d59389)

## Connect Edge Switches to Core

- Cross-over cables

- Edge Switch FastEthernet 0/1 to Core Switch FastEthernet 0/1 or 0/2

![image](https://github.com/user-attachments/assets/d443f529-ced5-461f-ade9-ca309a78b20c)
 
- Devices in the same VLAN but on different switches should now be able to ping

![image](https://github.com/user-attachments/assets/302ce564-e427-4736-802b-fabf8f50e13c)

## Enable Routing on East-Core-Switch 

`Switch# configure terminal`

`Switch(config)# ip routing`

- Configure VLAN interfaces with router addresses from the table:

![image](https://github.com/user-attachments/assets/68663052-200a-45a3-9541-651368f21214)

- Devices in different VLANs on the same switch should now be able to ping.

![image](https://github.com/user-attachments/assets/3651785e-e505-40f7-aa5e-148a1d497231)

## Configure East-West Core Trunk

- On East-Core-Switch-01 and West-Core-Switch-01, configure GigabitEthernet 0/1 as a trunk port:

`Switch(config)# interface gigabitethernet 0/1`

`Switch(config-if)# switchport mode trunk`

`Switch(config-if)# switchport trunk allowed vlan 100,110,130,140`

`Switch(config-if)# exit`

- Copper Cross-Over cable to connect GigabitEthernet 0/1 between the Core switches 

## All devices on the same VLAN across different switches should now be able to ping, devices in different VLANs should also be able to ping due to routing.

- PACKET TRACER CRASHED RIGHT AT THIS POINT so I can't screenshot to verify these but I DID PING BETWEEN THEM ALL 😀 
- I am glad it crashed and I lost all my progress right when I finished with the setup. Glass half full.