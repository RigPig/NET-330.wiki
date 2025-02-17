# Goal: Build this setup in packet tracer and document it 

![image](https://github.com/user-attachments/assets/20641e2a-c209-455c-9569-ba6efdd806ef)

## Configure Multi-Layer Switches

1. Enable routing on each MLS

![image](https://github.com/user-attachments/assets/520c58de-98cf-4053-b745-ea8daf22a73d)

2. Create Vlans

- Only two vlans need to be configured on each MLS

![image](https://github.com/user-attachments/assets/292f89bd-5216-4dea-aa2e-d347f01a5eb7)

`vlan 100
name West_Clinic`

`vlan 110
name West_Admin`

`vlan 200
name Central_Clinic`

`vlan 210
name Central_Admin`

`vlan 300
name East_Clinic`

`vlan 310
name East_Admin`

3. Configure VLAN Interfaces

- West MLS default gateways for its two vlans

![image](https://github.com/user-attachments/assets/4fb8bed6-4da7-454f-9abc-867e3ae967b0)

- Central MLS default gateways for its two vlans

![image](https://github.com/user-attachments/assets/f26b1bad-b2ec-4646-96b2-d76aaddf9def)

- East MLS default gateways for its two vlans

![image](https://github.com/user-attachments/assets/f4c94665-7ec6-419e-a4a5-31756ff1229b)

4. Configure Trunk Ports to Edge Switches

- On each MLS:

![image](https://github.com/user-attachments/assets/332ebbb7-8a88-467a-9081-87301e2444c9)

## Configure Edge Switches 

- Define the appropriate vlans

- Repeat for all switches

![image](https://github.com/user-attachments/assets/24d20b7a-f72f-424c-93b7-2eb41d2d7184)

- Assign VLANs to Access Ports 

> example for North-West-Wing-SW access ports for vlan 100

![image](https://github.com/user-attachments/assets/3268f0ec-6b5b-4b35-86bc-37b45fe0894b)

> example for North-West-Wing-SW access ports for vlan 110

![image](https://github.com/user-attachments/assets/d7ee619a-c656-4bef-92a0-a792042c054b)

- Assign the trunk port to the MLS

![image](https://github.com/user-attachments/assets/d66b13d6-f6c4-441a-af8f-c72adc56ea73)

## Configure PCs

- Their default gateways is the VLAN IP configured on the MLS switch 

![image](https://github.com/user-attachments/assets/d0579c74-5e2b-4c5f-bd89-cbd5e772225c)

- An IP within the VLAN scope

![image](https://github.com/user-attachments/assets/1a30523e-3ed7-41f1-9481-13cd6ee7e255)

- attached to an access port on the switch 

## Troubleshooting

- Hospital West devices can ping each other and are all setup, but the other two vlans can not

- Useful commands for me were:

`show ip interface brief` to check if VLAN interfaces were up

`show interfaces trunk` to check if trunk lines were carrying VLANs correctly

`show vlan brief` to check if PCs were assigned to correct VLANs

`show running-config | include ip routing` to check if routing was enabled. This one was the key for me, because I saw that I did not have IP routing configured on 2 / 3 MLS switches






