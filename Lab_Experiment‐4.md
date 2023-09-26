## 1. TCP
  ### a) 
         IP: 192.168.1.102  TCP Port No.: 1161
![image](https://github.com/KVNuhman/networking/assets/46161259/54fa8feb-082d-4047-8c30-5bc0ec9c30be)


  ### b)  
![image](https://github.com/KVNuhman/networking/assets/46161259/a5219582-3b68-4c04-b599-972a3308f4d7)

  ### c) 
         [Sequence Number: 0] [Sequence number (Raw): 232129012]
         SYN FLAG SET is used to identify the segment as a SYN segment, ie the SYN flag is set to 1 and it indicates that this segment is a SYN segment.

![image](https://github.com/KVNuhman/networking/assets/46161259/0f880d60-cc32-446b-bca0-1e847ed69bd9)

  ### d) 
         [Sequence Number: 0] [Sequence number (Raw): 883061785]
         [Acknowledgment Number: 1] [Acknowledgement Number (Raw): 232129013]

         The value of the Acknowledgement field in the SYNACK segment is determined by gaia.cs.umass.edu by adding 1 to the initial sequence number of 
         SYN segment from the client computer
         The SYN flag and Acknowledgement flag in the segment are set to 1 and they indicate that this segment is a SYNACK segment.
![image](https://github.com/KVNuhman/networking/assets/46161259/d1bcc75a-ee6f-46e6-a7c9-9028ce68c64b)

  ### e) 
         [Sequence Number: 1] [Sequence Number (Raw): 232129013]
![image](https://github.com/KVNuhman/networking/assets/46161259/6494fb05-79cc-4444-9ea2-41f42768ab18)

  ### f) 
![image](https://github.com/KVNuhman/networking/assets/46161259/54aac27c-a048-43b1-9d63-8d51a7e8ad7a)
  ### g) 
![image](https://github.com/KVNuhman/networking/assets/46161259/fa076966-6de4-4cc4-a2d4-379b7f435b2b)

  ### h) 
         NO, there are no retransmitted segments in the trace file. For checking the retransmission status we check the iRTT Field since they there is no                   
         change in the iRTT field of any packet so we can say that there no packet retransmission.
![image](https://github.com/KVNuhman/networking/assets/46161259/ca5b3833-4452-499d-8b24-683d980d8ef8)

  ### i)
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







        