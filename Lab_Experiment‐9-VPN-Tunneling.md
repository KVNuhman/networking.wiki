## Task 1: Network Setup
IP ADDRESS
* Host U: 10.0.2.15
* VPN Server: 10.0.2.17
              192.168.60.1
* Host V: 192.168.60.101

![image](https://github.com/KVNuhman/networking/assets/46161259/c24f1104-382a-4c8f-b7fc-fbd8d55a1974)

1. VPN Client can communicate with the VPN server on Nat network but not on the internal network.

![image](https://github.com/KVNuhman/networking/assets/46161259/57efdba0-d652-449c-b62d-8e1e4f68f0dd)

2. The VPN server can communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/6da52238-cbe5-4a67-a576-c50df0112d89)

3. Host U should not be able to communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/ecfba817-5d93-429c-9be1-d0a186ba8c7b)


## Task 2: Create and Configure TUN Interface
2.a) After running the given python script, the interface is visible.

![image](https://github.com/KVNuhman/networking/assets/46161259/79cab103-de82-4590-b3c0-d92e5035be7f)

![image](https://github.com/KVNuhman/networking/assets/46161259/3c6ff8a9-338e-47e0-bb10-87c5d6ec36e7)

The code has been adjusted to show my last name.

![image](https://github.com/KVNuhman/networking/assets/46161259/7d648751-ac35-4da0-866e-9f9816b3c4a9)

![image](https://github.com/KVNuhman/networking/assets/46161259/7cf71c71-52e5-4ff7-b05c-ac83c8480d4f)


2.b) It is evident that the interface's IP address has been configured after executing the configuration procedures.

![image](https://github.com/KVNuhman/networking/assets/46161259/723bbae4-3248-421e-b0ed-1dcff4ff85b4)

![image](https://github.com/KVNuhman/networking/assets/46161259/fce42134-7b9a-4325-b9e2-8a6b917c63a9)


2.c) 
* On Host U, ping a host in the 192.168.53.0/24 network. What is printed out by the tun.py program? What has happened? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/0e093a09-2d73-4c66-8e2d-6c690a887e0b)

The tun interface 192.168.53.99 is sending ICMP packets to the host queried 192.168.53.1. This happens because when the host is pinged, the ICMP packet would be sent through the TUN interfaceas it is in the same subnet.

* On Host U, ping a host in the internal network at 192.168.60.0/24. Does tun.py print out anything? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/be9e28ab-7aaa-4771-a8c7-02e0a9ab5aa4)

This is because the host would be within the internal network and thus the packets sent would not be passed to the tun interface. Therefore, as tun.py only prints when packets are received, tun.py would not print out anything.

2.d) 

After running the modified code, and pinging the IP address, we can see that the ping receives the ICMP reply as expected by the code.

![image](https://github.com/KVNuhman/networking/assets/46161259/fcf4d249-b441-4422-8d2f-5559e11e233d)

After running the code again, the ping does not receive a valid ICMP reply, and hence shows 0 received as shown in the below screenshot.




## Task 3: Send the IP Packet to VPN Server Through a Tunnel

![image](https://github.com/KVNuhman/networking/assets/46161259/28f5ef9e-5d11-48e9-a255-c37a47540061)

We try to ping 192.168.60.0/24 from the Host U, but as the above screenshot shows, we do not see anything printed in the terminal.

This is expected, as we have not yet added the route information for the tunnel that was created.

![image](https://github.com/KVNuhman/networking/assets/46161259/fc4f0b59-ab4e-4809-81ab-db021d2b8bf2)





## Task 4: Set Up the VPN Server
## Task 5: Handling Traffic in Both Directions
## Task 6: Tunnel-Breaking Experiment
## Task 7: Routing Experiment on Host V
## Task 8: Experiment with the TUN IP Address
## Task 9: Experiment with the TAP Interface