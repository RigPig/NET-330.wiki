Network Diagram: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2  

<img width="1013" height="579" alt="image" src="https://github.com/user-attachments/assets/b819df6a-943f-4d98-a0a1-cfca60020a41" />

## R1 interfaces

<img width="1091" height="1057" alt="image" src="https://github.com/user-attachments/assets/3021992d-3018-4344-a771-088e0bbcc7cc" />


## R0 interfaces 

<img width="1107" height="1061" alt="image" src="https://github.com/user-attachments/assets/5313760a-35c6-401d-9e4d-c4e300216301" />

##  Configure Routing

- Need to tell R0 and R1 to forward packets coming from the 30.0.0.0 network address

<img width="1031" height="203" alt="image" src="https://github.com/user-attachments/assets/a1f563cc-c77f-4fd5-a2cc-cffd30fd1076" />

<img width="670" height="101" alt="image" src="https://github.com/user-attachments/assets/412461de-4727-46b9-af1e-63d3f173073a" />
 
## NAT configuration

There is no route for the PCs connected to the switch to get to 10.0.0.2

<img width="448" height="227" alt="image" src="https://github.com/user-attachments/assets/195c66ef-d980-4043-88c2-8c3772ca1170" />

<img width="1051" height="594" alt="image" src="https://github.com/user-attachments/assets/2ef9e3b9-cd33-401a-9316-1939e8791eb6" />

.2 is the "outside" nat config, .1 is the "inside"

- Now I set the rule 

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`

PC's connected to the switch can now access the public IP of my server

<img width="1112" height="1086" alt="image" src="https://github.com/user-attachments/assets/3f19a9f1-7476-4117-b7ac-a3fee913627c" />
 



