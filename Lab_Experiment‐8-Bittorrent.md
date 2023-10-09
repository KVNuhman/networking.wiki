
1.Download the BitTorrent software from the given link https://www.bittorrent.com/. 

![image](https://github.com/KVNuhman/networking/assets/46161259/7e7a34dc-fd34-41b1-aa61-50c5ff3a44d7)

2.Then download any one Torrent file and then save it on your device. 

![image](https://github.com/KVNuhman/networking/assets/46161259/aa6ccda0-1270-409e-9a53-2e9f26bef137)


3.Open Wireshark in the background by choosing the appropriate interface.

![image](https://github.com/KVNuhman/networking/assets/46161259/83ff6e04-c5bd-4a65-a165-b894998306d9)

4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the following questions:

   a. Give a detailed study about the working of BitTorrent in your downloading scenario.   b. Working of BitTorrent.

       The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server 
       responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the 
       list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by 
       sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

   c. Protocol Level Analysis

       Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. Choke/Unchoke: 
       Used for flow control. Peers can stop sending or resume sending to specific peers. Have: Sent when a peer has downloaded a specific piece. 
       Bitfield: Indicates which pieces a peer has. Request: Sent to request a specific piece from another peer. Piece: Contains a piece of the file 
      requested by another peer. Port: Sent by a peer to inform about its listening port for incoming connections

   d. Tracker’s status.

![image](https://github.com/KVNuhman/networking/assets/46161259/cdae3026-bf9e-410e-b29d-d8177a11cb47)


   e. DHT status

![image](https://github.com/KVNuhman/networking/assets/46161259/8ae539d2-d379-4078-b69d-cf31a377a5b3)


   f. Identify other peers involved in the communication 

![image](https://github.com/KVNuhman/networking/assets/46161259/ab31ee6f-3597-400d-b53c-b2a4ae94ba46)


   g. Try to identify the name of the file downloaded.

       File name: Ragna Crimson

![image](https://github.com/KVNuhman/networking/assets/46161259/f07eb696-ce39-44fb-855a-5ef925c62a4a)


5.Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.
![image](https://github.com/KVNuhman/networking/assets/46161259/dbf9ac35-5bfe-4c8d-bcf6-438d6ce9460d)


6.Afterthe Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic. 

![image](https://github.com/KVNuhman/networking/assets/46161259/61a00bca-1da1-414f-b57f-3ef134e81a87)


Downloading involves more varied requests for different pieces of the file. Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent