1. PING - It is a computer network utility used to test the reachability of a host (typically a computer or a server) on an Internet Protocol (IP) 
   network. It also measures the round-trip time it takes for a data packet to travel from your computer to the target host and back.

    a) 
     ![ping_1a](https://github.com/KVNuhman/networking/assets/46161259/997af24b-ac5f-4364-8a56-ae83e260f10d)


    b) By sending more packets(8 instead of default 4), you get a more accurate picture of the network's performance and the responsiveness of the target 
       host.
       ![image](https://github.com/KVNuhman/networking/assets/46161259/8cd17331-19d0-4ce1-b5b2-448b3e41c365)


    c)  Pinging localhost is a common diagnostic tool used to test the network stack and loopback interface of your 
        own computer. 
       ![image](https://github.com/KVNuhman/networking/assets/46161259/4dcdf266-7155-497e-aff1-5cc178c3b0cc)

2. Traceroute is a network diagnostic tool used to trace the route that packets of data take from your computer to a destination host. It helps you 
   identify the intermediate network devices that the data packets pass through on their journey and measures the time it takes 
   for the packets to reach each of these devices.

    a) 
       ![image](https://github.com/KVNuhman/networking/assets/46161259/8cc75e1a-ab50-414a-8646-6d605a3c64fc)


    b) The -d makes tracert display the IP addresses of the routers and network devices without attempting to resolve them to their corresponding 
       hostnames
       ![image](https://github.com/KVNuhman/networking/assets/46161259/980e310c-ccef-4d30-95b6-8b075e0626a4)

       1) It took the machine 13 hops to reach google.

       2) When done a second time, we can observe that the results vary slightly as the route or network condition may change between the two executions
          ![image](https://github.com/KVNuhman/networking/assets/46161259/b74f491c-dfca-4a9f-a779-f6a7df3f26cc)







