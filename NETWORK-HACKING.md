# NETWORK HACKING : 
                     
# Networking : Two or more computers connected with the internet through sharing information, files, resources.

# Network works : 

![what_is_LAN_diagram](https://github.com/user-attachments/assets/2312126d-f3d5-443c-ad08-435181d6e2ae)

A computer sends a packet or request to router. Router sends the packet or request to the internet or destination. 

# MAC address:

MAC address : MAC address stands for media access control. It is a permanent, physical, unique address. MAC address assigned to network interface by manufacture. MAC address decide the destination point. 

![images](https://github.com/user-attachments/assets/a71a4a91-e945-4245-96a4-9d6751c516a2)

# How to change the MAC address : 
  
              1. Get the access permission.
              2. Check the IP and MAC address using "ifconfig" command.
![Parrot Os  Running  - Oracle VM VirtualBox 9_9_2

              3. Down the interface.
              * command- ifconfig (interface name) down
![Parrot Os  Running  - Oracle VM VirtualBox 9_9_2024 8_50_53 PM](https://github.com/user-attachments/assets/9a28baae-cd16-4247-a34b-1d8cdeb9a67a)

              4. Change your MAC address.
              * command- ifconfig (interface name) hw  ether (MAC address 12 digit)
              * MAC address start with 00

![Parrot Os  Running  - Oracle VM VirtualBox 9_9_2024 8_56_33 PM](https://github.com/user-attachments/assets/d680fd44-f983-4fac-9ad0-49891dc3ffaa)

              5. Up your interface.
              * command- ifconfig (interface name) up

![Parrot Os  Running  - Oracle VM VirtualBox 9_9_2024 9_04_22 PM](https://github.com/user-attachments/assets/75d942aa-9dbe-4e4c-970e-a8adfbe4e91f)

             6. Check if the MAC address is change or not. Using ifconfig command.

![Parrot Os  Running  - Oracle VM VirtualBox 9_9_2024 9_07_45 PM](https://github.com/user-attachments/assets/3b143794-5b81-4434-a646-3a8433910235)

             7. Restart your linux original MAC address will be assigned.
               
