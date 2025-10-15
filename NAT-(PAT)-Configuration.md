**PAT (Port Address Translation)** allows multiple private IP addresses (e.g., 192.168.0.x) to share one public IP address (30.0.0.120) by differentiating traffic using port numbers.

It’s also known as NAT overload — a common method used by home routers and enterprises with limited public IPs.


***

Internal Network: 192.168.0.0/24

Public IP Address: 30.0.0.120

Router1: Acts as the NAT device

Router2: Represents the external (public/internet) router

<img width="1102" height="672" alt="image" src="https://github.com/user-attachments/assets/07507a84-fc1c-40eb-9e68-85e193b28721" />

1. Interfaces

r1:

`interface fa0/0`

 `ip address 192.168.0.1 255.255.255.0`

`ip nat inside`

 `no shutdown`

`interface s0/0/0`

 `ip address 30.0.0.1 255.0.0.0`

 `ip nat outside`

 `no shutdown`

2. Default Route

_Router1 sends unknown traffic toward Router2_

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`

3. Define inside and outside NAT interfaces, set NAT pool

<img width="455" height="190" alt="image" src="https://github.com/user-attachments/assets/58625f8f-5ff4-4aff-b766-b83546bb8151" />

`ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

4. Create access list

_which private addresses can use the configured public addresses?_

`access-list 1 permit 192.168.0.0 0.0.0.255`

5. Enable PAT

_linking the access list with the pool_

`ip nat inside source list 1 pool test overload`


***

IP NAT Table 

<img width="839" height="179" alt="image" src="https://github.com/user-attachments/assets/5efa057f-66c9-4d5d-9f41-a5ca94891b7d" />
