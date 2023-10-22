## Task 1: Network Setup
IP ADDRESS
* Host U: 10.0.2.15
* VPN Server: 10.0.2.17
              192.168.60.1
* Host V: 192.168.60.101

![image](https://github.com/KVNuhman/networking/assets/46161259/c24f1104-382a-4c8f-b7fc-fbd8d55a1974)

1. Host U can communicate with the VPN server.

![image](https://github.com/KVNuhman/networking/assets/46161259/6e672680-9a0f-404e-a8f7-6e1b2e4ad161)

2. The VPN server can communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/02b20043-4096-43cd-acf4-84085f9e2311)

3. Host U should not be able to communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/ac54196e-3667-4020-8728-4a36cd067444)


## Task 2: Create and Configure TUN Interface
2.a) After running the given python script, the interface is visible and the code has been adjusted to show my last name

![image](https://github.com/KVNuhman/networking/assets/46161259/4f6ece0b-a3bf-402b-a49e-bb0973c15d0f)

2.b) It is evident that the interface's IP address has been configured after executing the configuration procedures.

![image](https://github.com/KVNuhman/networking/assets/46161259/b646a3a3-2452-4fc1-b5e6-17ea7164d68e)

2.c) 
* On Host U, ping a host in the 192.168.53.0/24 network. What is printed out by the tun.py program? What has happened? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/10a64d1f-6934-4a28-ac24-780c200d4e48)

* On Host U, ping a host in the internal network at 192.168.60.0/24. Does tun.py print out anything? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/63042a59-f63c-4ebe-8357-71da613451a4)

## Task 3: Send the IP Packet to VPN Server Through a Tunnel

## Task 4: Set Up the VPN Server
## Task 5: Handling Traffic in Both Directions
## Task 6: Tunnel-Breaking Experiment
## Task 7: Routing Experiment on Host V
## Task 8: Experiment with the TUN IP Address
## Task 9: Experiment with the TAP Interface