## Task 1: Network Setup
IP ADDRESS
```
* Host U: 10.0.2.15
* VPN Server: 10.0.2.5
              192.168.60.1
* Host V: 192.168.60.101
```

![image](https://github.com/KVNuhman/networking/assets/46161259/c24f1104-382a-4c8f-b7fc-fbd8d55a1974)

1. VPN Client can communicate with the VPN server on Nat network but not on the internal network.

![image](https://github.com/KVNuhman/networking/assets/46161259/57efdba0-d652-449c-b62d-8e1e4f68f0dd)

2. The VPN server can communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/6da52238-cbe5-4a67-a576-c50df0112d89)

3. Host U should not be able to communicate with Host V.

![image](https://github.com/KVNuhman/networking/assets/46161259/ecfba817-5d93-429c-9be1-d0a186ba8c7b)


## Task 2: Create and Configure TUN Interface
2.a) 

Given python script tun.py
```
 #!/usr/bin/python3
 import fcntl
 import struct
 import os
 import time
 from scapy.all import *

 TUNSETIFF=0x400454ca
 IFF_TUN =0x0001
 IFF_TAP =0x0002
 IFF_NO_PI=0x1000
 #Createthetuninterface
 tun=os.open("/dev/net/tun",os.O_RDWR)
 ifr=struct.pack(’16sH’,b’tun%d’,IFF_TUN|IFF_NO_PI)
 ifname_bytes =fcntl.ioctl(tun,TUNSETIFF,ifr)
 #Gettheinterfacename
 ifname=ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
 print("InterfaceName:{}".format(ifname))
 whileTrue:
     time.sleep(10)
```

After running the given python script, the interface is visible.

![image](https://github.com/KVNuhman/networking/assets/46161259/79cab103-de82-4590-b3c0-d92e5035be7f)

![image](https://github.com/KVNuhman/networking/assets/46161259/3c6ff8a9-338e-47e0-bb10-87c5d6ec36e7)

The code has been adjusted to show my last name.

![image](https://github.com/KVNuhman/networking/assets/46161259/7d648751-ac35-4da0-866e-9f9816b3c4a9)

![image](https://github.com/KVNuhman/networking/assets/46161259/7cf71c71-52e5-4ff7-b05c-ac83c8480d4f)


2.b) 

It is evident that the interface's IP address has been configured after executing the configuration procedures.

![image](https://github.com/KVNuhman/networking/assets/46161259/723bbae4-3248-421e-b0ed-1dcff4ff85b4)

![image](https://github.com/KVNuhman/networking/assets/46161259/fce42134-7b9a-4325-b9e2-8a6b917c63a9)


2.c) 

Modified tun.py

```
#!/usr/bin/python3

import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

while True:
    # Get a packet from the tun interface
    packet = os.read(tun, 2048)
    if True:
        ip = IP(packet)
        print(ip.summary())
```

* On Host U, ping a host in the 192.168.53.0/24 network. What is printed out by the tun.py program? What has happened? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/0e093a09-2d73-4c66-8e2d-6c690a887e0b)

The tun interface 192.168.53.99 is sending ICMP packets to the host queried 192.168.53.1. This happens because when the host is pinged, the ICMP packet would be sent through the TUN interfaceas it is in the same subnet.

* On Host U, ping a host in the internal network at 192.168.60.0/24. Does tun.py print out anything? Why?

![image](https://github.com/KVNuhman/networking/assets/46161259/be9e28ab-7aaa-4771-a8c7-02e0a9ab5aa4)

This is because the host would be within the internal network and thus the packets sent would not be passed to the tun interface. Therefore, as tun.py only prints when packets are received, tun.py would not print out anything.

2.d) 

Modified tun.py

```
#!/usr/bin/python3

import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

def checkIcmpReq(bytesIn):
  pktIn = IP(bytesIn)
  # check for ICMP packet
  # check for echo request type
  if (
    ICMP in pktIn and
    pktIn[ICMP].type == 8
  ):
    return True
  return False

def createIcmpReply(bytesIn):
  pktIn = IP(bytesIn)
  ipOut = IP(src=pktIn.dst, dst=pktIn.src)
  pktOut = ipOut / pktIn.payload
  # set ICMP packet type as echo reply
  pktOut[ICMP].type = 0
  return bytes(pktOut)

while True:
    # Get a packet from the tun interface
    packet = os.read(tun, 2048)
    if checkIcmpReq(packet):
        os.write(tun, createIcmpReply(packet))
```

After running the modified code, and pinging the IP address, we can see that the ping receives the ICMP reply as expected by the code.

![image](https://github.com/KVNuhman/networking/assets/46161259/fcf4d249-b441-4422-8d2f-5559e11e233d)

After running the code again, the ping does not receive a valid ICMP reply, and hence shows 0 received as shown in the below screenshot.




## Task 3: Send the IP Packet to VPN Server Through a Tunnel

tun_server.py in VPN Server VM

```
#!/usr/bin/python3

from scapy.all import *

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  pkt = IP(data)
  print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```

Changed tun.py in client to tun_client.py and modified the code
```
#!/usr/bin/python3

import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

def checkIcmpReq(bytesIn):
  pktIn = IP(bytesIn)
  # check for ICMP packet
  # check for echo request type
  if (
    ICMP in pktIn and
    pktIn[ICMP].type == 8
  ):
    return True
  return False

def createIcmpReply(bytesIn):
  pktIn = IP(bytesIn)
  ipOut = IP(src=pktIn.dst, dst=pktIn.src)
  pktOut = ipOut / pktIn.payload
  # set ICMP packet type as echo reply
  pktOut[ICMP].type = 0
  return bytes(pktOut)

SERVER_IP = "192.168.60.1"
SERVER_PORT = 9090

# Create UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

while True:
    # Get a packet from the tun interface
    packet = os.read(tun, 2048)
    if True:
        # Send the packet via the tunnel
        sock.sendto(packet, (SERVER_IP, SERVER_PORT))
```

![image](https://github.com/KVNuhman/networking/assets/46161259/28f5ef9e-5d11-48e9-a255-c37a47540061)

We try to ping 192.168.60.0/24 from the Host U, but as the above screenshot shows, we do not see anything printed in the terminal.

This is expected, as we have not yet added the route information for the tunnel that was created.

![image](https://github.com/KVNuhman/networking/assets/46161259/fc4f0b59-ab4e-4809-81ab-db021d2b8bf2)



## Task 4: Set Up the VPN Server

Modified tun_server.py

```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'Ananthan%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  pkt = IP(data)
  print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```

Modified tun_client.py
```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# bind the socket to the specified port
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  # treat the received data as an IP packet
  pkt = IP(data)
  os.write(tun, bytes(pkt))
```

Before running the modified tun server.py, we need to enable the IP forwarding. Unless specifically configured, a computer will only act as a host, not as a gateway. VPN Server needs to forward packets between the private network and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a computer to behave like a gateway. IP forwarding can be enabled using the following command:

```
sudo sysctl net.ipv4.ip_forward=1
```

If everything is set up properly, we can ping Host V from Host U. The ICMP echo request packets should eventually arrive at Host V through the tunnel. Please show your proof. It should be noted that although Host V will respond to the ICMP packets, the reply will not get back to Host U, because we have not set up everything yet. Therefore, for this task, it is sufficient to show (using Wireshark) that the ICMP packets have arrived at Host V. On the VPN Server, the code is run with sudo ./tun_server.py

On the Host U,

in one Terminal, sudo ./tun_client.py is run

in another Terminal, sudo ip route add 192.168.60.0/24 dev uk0 via 192.168.53.99 is run

On the Host V,

Wireshark packet capture is started

in a Terminal, ping 192.168.60.101 command is run

The packet capture is observed as shown in below screenshot.

![image](https://github.com/KVNuhman/networking/assets/46161259/43a3b1b0-7acc-473d-975d-d389b1fe7b55)

## Task 5: Handling Traffic in Both Directions

* On the Host V, the default gateway needs to be set using the below command.
```
sudo route add default gw 192.168.60.1
```

Modified tun_server.py
```
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
import select
from scapy.all import *

# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98"  # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4"  # VPN Server's IP on NAT Network
PORT = 9090

# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'Ananthan%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))

# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))

ip = "10.0.2.15"  # NAT Network IP for VPN Client

while True:
    # This will block until at least one interface is ready
    ready, _, _ = select.select([sock, tun], [], [])
    for fd in ready:
        if fd is sock:
            data, (ip, port) = sock.recvfrom(2048)
            pkt = IP(data)
            print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
            os.write(tun, data)
        if fd is tun:
            packet = os.read(tun, 2048)
            pkt = IP(packet)
            print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
            sock.sendto(packet, (ip, port))
```

Modified client code
```
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
import select
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4"  # Replace with the actual server IP address
SERVER_PORT = 9090  # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

while True:
    try:
        # This will block until at least one interface is ready
        ready, _, _ = select.select([sock, tun], [], [])
        for fd in ready:
            if fd is sock:
                data, (ip, port) = sock.recvfrom(2048)
                pkt = IP(data)
                print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
                os.write(tun, bytes(pkt))
            if fd is tun:
                packet = os.read(tun, 2048)
                pkt = IP(packet)
                print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
                sock.sendto(packet, (SERVER_IP, SERVER_PORT))
    
    except Exception as e:
        print(f"Error processing packet: {e}")

    time.sleep(1)  # Adjust the sleep time as needed
```

![image](https://github.com/KVNuhman/networking/assets/46161259/b288e07e-9526-40fb-b727-ff26027ac7b0)

To proof that the VPN tunnel works and trace the sequence of events, a single ping can be done from Host U to Host V with ping 192.168.60.101 as seen below

![image](https://github.com/KVNuhman/networking/assets/46161259/f705e870-2c18-4927-804d-246a915bb46f)

Wireshark Packet capture is started on Host V

ping 192.168.60.101 command is run on Host U

![image](https://github.com/KVNuhman/networking/assets/46161259/b7f05503-0d9c-405f-bfec-df390be787a3)

A similar process can be observed with telnet as well. Host U can telnet to Host V using telnet 192.168.60.101 as shown below.

![image](https://github.com/KVNuhman/networking/assets/46161259/f1acd1d6-33eb-4b6b-b9a9-c7620cafef50)

As ping and telnet from Host U to Host V can be performed successfully, it can be seen that the VPN tunnel is complete and enables Host U to communicate with Host V and vice versa.


