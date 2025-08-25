# Goal: Physical setup of this simple network as shown in packet tracer below
![image](https://github.com/user-attachments/assets/701b309a-81ee-4afa-baee-28ad06ef3fa4)

## Hardware and physical setup
<img width="705" height="647" alt="{3BAF251C-BBA6-4F7C-AE16-FB85B83C97ED}" src="https://github.com/user-attachments/assets/d556cd59-260a-45fa-91f3-d3f065529e3f" />
- Two kali desktops loaded via a thumb boot drive

![IMG_0482](https://github.com/user-attachments/assets/322e4582-26b5-4f5d-82b6-eb2f46e2e12b)
- Two basic switches and a 1841 router

### kali #1 (skiff server) -> switch -> router
<img width="1185" alt="image" src="https://github.com/user-attachments/assets/658c7b13-a639-4032-824d-bfe4cbef8a5b" />
- Kali #1 connects to switch port 8 -> switch connects from its first port to router port FE 0/0

- Kali #1 also connected via console cable for CLI control with putty

### kali #2 (foster laptop) -> switch -> router
<img width="1583" alt="image" src="https://github.com/user-attachments/assets/08d3e64a-ac1f-45f0-b846-12916ec348ff" />
- Kali #2 connects to second switch port 8 -> switch connects from its first port to router port FE 0/1


***
## Network configuration
### Kali #1 
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f3d96ab5-2516-4a4c-a78a-ea66cdf45d51" />

### Kali #2
<img width="501" alt="image" src="https://github.com/user-attachments/assets/975e8ade-a5c7-42b3-b84b-f9814de61b3d" />

Putty via kali #1 -> connect to router CLI -> set both of the router ports 
![image](https://github.com/user-attachments/assets/6d6b5d7e-bf85-4d62-83f2-ab23ced2df85)

**They can communicate with each other and our simple network is a success**

