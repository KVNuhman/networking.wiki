## 1. TCP
  ### a) IP address and TCP port number
         IP: 192.168.1.102  TCP Port No.: 1161
![image](https://github.com/KVNuhman/networking/assets/46161259/54fa8feb-082d-4047-8c30-5bc0ec9c30be)


  ### b)  IP address of gaia.cs.umass.edu
![image](https://github.com/KVNuhman/networking/assets/46161259/a5219582-3b68-4c04-b599-972a3308f4d7)

  ### c) TCP SYN segment
         [Sequence Number: 0] [Sequence number (Raw): 232129012]
         SYN FLAG SET is used to identify the segment as a SYN segment, ie the SYN flag is set to 1 and it indicates that this segment is a SYN segment.

![image](https://github.com/KVNuhman/networking/assets/46161259/0f880d60-cc32-446b-bca0-1e847ed69bd9)

  ### d) Sequence number of SYNACK
         [Sequence Number: 0] [Sequence number (Raw): 883061785]
         [Acknowledgment Number: 1] [Acknowledgement Number (Raw): 232129013]

         The value of the Acknowledgement field in the SYNACK segment is determined by gaia.cs.umass.edu by adding 1 to the initial sequence number of 
         SYN segment from the client computer
         The SYN flag and Acknowledgement flag in the segment are set to 1 and they indicate that this segment is a SYNACK segment.
![image](https://github.com/KVNuhman/networking/assets/46161259/d1bcc75a-ee6f-46e6-a7c9-9028ce68c64b)

  ### e) TCP sequence number
         [Sequence Number: 1] [Sequence Number (Raw): 232129013]
![image](https://github.com/KVNuhman/networking/assets/46161259/6494fb05-79cc-4444-9ea2-41f42768ab18)

  ### f) RTT graph
![image](https://github.com/KVNuhman/networking/assets/46161259/54aac27c-a048-43b1-9d63-8d51a7e8ad7a)
  ### g) Length of TCP segment
![image](https://github.com/KVNuhman/networking/assets/46161259/fa076966-6de4-4cc4-a2d4-379b7f435b2b)

  ### h) Retransmitted segment
         NO, there are no retransmitted segments in the trace file. For checking the retransmission status we check the iRTT Field since they there is no                   
         change in the iRTT field of any packet so we can say that there no packet retransmission.
![image](https://github.com/KVNuhman/networking/assets/46161259/ca5b3833-4452-499d-8b24-683d980d8ef8)

  ### i) Throughput
           We can calculate throughput by using the following equation = (Total_bytes_transferred)/time.
           First note down the time and ACK of the first file upload, (ie when SEQ=1 ACK=1 and len>0) .
           Time (t1):- 19:14:20.596858
           ACK(1):- 1
![image](https://github.com/KVNuhman/networking/assets/46161259/9e209d22-5d0d-408a-bc06-2baecc056fc7)

           Now, note down the time and ACK of the final packet.
           Time (t2):- 19:14:26.026211
           ACK(2):- 164091
![image](https://github.com/KVNuhman/networking/assets/46161259/22990421-f7d3-47e2-8ba0-f3ce738b3f71)

           from above details:-
           Total bytes transferred = ACK(2)-ACK(1) = 164091-1 = 164090 bytes
           Time = t2-t1 = 19:14:26.026211-19:14:20.596858 = 5.429353 s
           Throughput = (Total_bytes_transfered)/time = 16490/5.429353 bytes/s
           ie: 30222.75 bytes/s

## 2. UDP

  ### j) Fields of UDP
         There are 4 fields.
         -Source Port
         -Destination Port
         -Length
         -Checksum 
![image](https://github.com/KVNuhman/networking/assets/46161259/b9d7462c-b4d9-43bb-9149-02ec2247ee9d)

  ### k) Length of UDP header fields
         Source Port: 2 Bytes
![image](https://github.com/KVNuhman/networking/assets/46161259/b3f91fe9-26f5-4560-a366-8794c4a20d19)

         Destination Port: 2 Bytes
![image](https://github.com/KVNuhman/networking/assets/46161259/8deddc97-a234-4b53-a728-85feff69ee3d)

         Length: 2 Bytes
![image](https://github.com/KVNuhman/networking/assets/46161259/c2c04351-a307-4dd3-b8d1-acb7e56acb0d)

         Checksum: 2 Bytes
![image](https://github.com/KVNuhman/networking/assets/46161259/05d0ba17-208e-4856-a1a3-f363b393cc48)

  ## i) Value of length field 
         The value in the length field is the sum of the 8 header bytes, plus the 51 encapsulated data bytes.
![image](https://github.com/KVNuhman/networking/assets/46161259/2b195f38-2888-4dae-ad05-d34da9f0a6b5)

  ## m) Protocol number of UDP 
         UDP protocol number-
           -Decimal: 17
           -Hexadecimal: 11
![image](https://github.com/KVNuhman/networking/assets/46161259/afdda037-6eea-40c0-b1aa-14fd8f292eb2)

  ### n) Examining UDP packets
         The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and conversely the destination port 
         of the UDP packet sent by the host is the same as the source port of the reply packet.
![image](https://github.com/KVNuhman/networking/assets/46161259/97fab30d-82d0-4355-bb3e-ae692d4b238e)
![image](https://github.com/KVNuhman/networking/assets/46161259/7dabf38e-5474-48fb-ad4f-907ce762731a)









        