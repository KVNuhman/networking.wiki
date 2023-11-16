# Capture various Wi-Fi traffic as per the below instructions:

# Analyse the given parameters for each of the traffic files captured.

## a. Open Wi-Fi (No Password) -Personal

### 2(a). Analyse the Wi-Fi header parameters for each of the traffic files captured.

![image](https://github.com/KVNuhman/networking/assets/46161259/984aea75-2f29-40a8-85ad-ce8568a36593)


### 2(e). Capture other devices' traffic in open Wi-Fi and try to find its risks.

![image](https://github.com/KVNuhman/networking/assets/46161259/398848b5-44ba-44b4-a269-121e7e3acc0a)

we were able to monitor the packet send by another person in the same network

## b. Wi-Fi with WPA2 –Personal (As an insider)

### 2(a). Analyse the Wi-Fi header parameters for each of the traffic files captured.

**Probe Request**

![image](https://github.com/KVNuhman/networking/assets/46161259/b8c7b3bf-e010-4ed4-a1d4-19eb1fcf22bf)

**Probe Response**

![image](https://github.com/KVNuhman/networking/assets/46161259/f2403f17-e613-48e0-938d-fa2dee5b2e30)

**Authentication Request**

![image](https://github.com/KVNuhman/networking/assets/46161259/e130dc35-4e5b-4b93-b2c6-c5e927b20be6)

**Association Request**

![image](https://github.com/KVNuhman/networking/assets/46161259/2eef08ac-68dd-4db2-b34a-4faa99d59947)

**Association Response**

![image](https://github.com/KVNuhman/networking/assets/46161259/ea65bc22-3523-44ed-99da-e8759d0e87da)

### 2(b). Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

The below screenshot will give the information of 4 way handshake which has EAPOL protocol.
![image](https://github.com/KVNuhman/networking/assets/46161259/80f1f71e-3fb7-424e-9c4b-17df23694791)

## c. Wi-Fi with WPA2 –Personal (As an outsider)

### 2(b). Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.

### 2(c). After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

**Beacon Frame**

![image](https://github.com/KVNuhman/networking/assets/46161259/2f2782ff-6c68-4ce5-9557-301c175c20e7)

**Probe Request**

![image](https://github.com/KVNuhman/networking/assets/46161259/46204dd1-9e8c-409a-9ebc-6b51035cc20d)

**Probe Response**

![image](https://github.com/KVNuhman/networking/assets/46161259/e68ee212-93ac-4b36-a977-1638cf67e653)

**Acknowledgement**

![image](https://github.com/KVNuhman/networking/assets/46161259/9ae64774-19ac-4315-a385-a990252ee8e7)

Client making HTTPS request using Web Browser

![image](https://github.com/KVNuhman/networking/assets/46161259/53e154e5-f9fa-4c20-95cb-5e5d200fa6db)

## e. Wi-Fi with WPA2 – Enterprise

### 2(a). Analyse the Wi-Fi header parameters for each of the traffic files captured.

**Beacon Frame**
![image](https://github.com/KVNuhman/networking/assets/46161259/75c56e2f-8f02-4330-8364-e777e78e76e5)

**Probe Response**

![image](https://github.com/KVNuhman/networking/assets/46161259/6e378aaa-1afd-4b61-81f9-4a3c46ee0a4f)

**Acknowledgement**

![image](https://github.com/KVNuhman/networking/assets/46161259/c85431ed-df42-4a94-a566-236392c41f35)

**Authentication**

![image](https://github.com/KVNuhman/networking/assets/46161259/e66df262-eddf-4ced-a425-da00400abb60)

**Request Identity**

![image](https://github.com/KVNuhman/networking/assets/46161259/af29def2-a1c8-4d9c-a1a8-833cd225eb6b)

**Response Identity**

![image](https://github.com/KVNuhman/networking/assets/46161259/1210407c-f988-42bb-917b-b00b4c93499f)

**4 Way handshake**

![image](https://github.com/KVNuhman/networking/assets/46161259/6b056d2c-64d4-4b7f-a02e-647f4a3f39fc)

**Start**
![image](https://github.com/KVNuhman/networking/assets/46161259/8e0d672a-d844-4380-931f-56845c308e15)

### 2(f). Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

**WPA2-Personal**

![image](https://github.com/KVNuhman/networking/assets/46161259/b9066380-b5f1-49a1-9300-664ea22fc3dc)


**WPA2-Enterprise**

![image](https://github.com/KVNuhman/networking/assets/46161259/97cdebef-f38d-4bba-b001-097d6c0c7179)

### Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

[WigleWifi.csv](https://github.com/KVNuhman/networking/files/13380289/3.WigleWifi_20231116102324.csv)


We are able to see the latitude and longitude location of the Access Point.

We are also able to see the Channel in which the Access Point is broadcasting the beacons.

We are able to see the AuthMode and MAC address of the Access Point.

The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/KVNuhman/networking/assets/46161259/c46ffa4d-c9ca-43c1-ba40-5cbb50600c71)
