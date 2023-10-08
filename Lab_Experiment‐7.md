## Connections:
    1. 3 routers
    2. 3 switches
    3. 2 end devices per network
     
    
![image](https://github.com/KVNuhman/networking/assets/46161259/c4e8002f-612d-4ab2-8e4c-1200be795443)


## Concepts

### 1.  Use RIP protocol to enable the communications between all the systems
![image](https://github.com/KVNuhman/networking/assets/46161259/1ca9735c-365d-4d11-b457-7f08b8513c1b)
![image](https://github.com/KVNuhman/networking/assets/46161259/c1ff9afc-bbd8-4848-8955-f6c1b8bcb14c)


### 2.Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A).

PC0 is blocked from accessing PC1 and Laptop1 that is connected to the router 1.

![image](https://github.com/KVNuhman/networking/assets/46161259/33b7d435-879e-40cf-bead-195569fc03ff)

In the below image, PC0 has failed sending message to connected to router 1 but Laptop0 is successful

![image](https://github.com/KVNuhman/networking/assets/46161259/16a046ac-1401-47c4-aca1-877d00bf00f5)

### 3. Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.

Telnet access is enabled for router 2 and is being accessed by Laptop 1

![image](https://github.com/KVNuhman/networking/assets/46161259/a1d87067-a590-4d82-8873-f4c14ef4433b)

### 4. Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule. 

Telnet access is restricted for devices in network 192.168.1.0

![image](https://github.com/KVNuhman/networking/assets/46161259/5eb5c26b-eed6-4a7b-bd39-2004e4af4ee7)





      