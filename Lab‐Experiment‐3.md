1- Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?
   
   The browser and the server seems to be running in HTTP 1.1.
![image](https://github.com/KVNuhman/networking/assets/46161259/79de403e-46fd-457c-9627-c4399358c915)

2- What languages (if any) do your browser indicate that it can accept to the server?

   Languages used:- en-US
![image](https://github.com/KVNuhman/networking/assets/46161259/ce542e43-f67f-441d-bc03-676669e315f9)

3- What is the IP address of your computer? Of the gaia.cs.umass.edu server?

   SOURCE IP- 10.11.137.109 Destination IP (gaia.cs.umass.edu)- 128.119.245.12
![image](https://github.com/KVNuhman/networking/assets/46161259/6b128012-2802-4c16-93e1-c53431f00b04)

4- What is the status code returned from the server to your browser?

   Status Code- 200
![image](https://github.com/KVNuhman/networking/assets/46161259/646a783b-d071-4f54-ae01-0f5658ea8d5c)

5- When was the HTML file that you are retrieving last modified at the server?

   Last Modified- Fri, 19 OCT 2023 05:59:02 GMT
![image](https://github.com/KVNuhman/networking/assets/46161259/eb88b38b-20f1-4518-925f-2e8d27920645)

6- How many bytes of content are being returned to your browser?

   Data Bytes- 128 Bytes
![image](https://github.com/KVNuhman/networking/assets/46161259/dc5cca59-e3de-4409-a362-7031eea5c74c)

7- By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? 
   If so, name one.

   No, as the content displayed in both the line based header and webpage are similar, we can say that all contents are displayed and none of them are encrypted.
![image](https://github.com/KVNuhman/networking/assets/46161259/e75397d7-423a-41e6-8e5e-659d2be11c44)

8- Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

   NO.
![image](https://github.com/KVNuhman/networking/assets/46161259/182cfcbb-57d5-4c7a-8ef9-47c78d5c1320)

9- Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?

   Yes, the server returned all the contents, since the content is visible in the Line-Based text data.
![image](https://github.com/KVNuhman/networking/assets/46161259/a83ec330-755e-45c9-b9e3-ead8b67ac0d7)

10- Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? 
    What information follows the “IF-MODIFIED-SINCE:” header?

    Yes, the information is "19 Oct 2023 05:59:02 GMT\r\n"

![image](https://github.com/KVNuhman/networking/assets/46161259/c036830c-9738-4b66-bedd-b6d35e0a9c6a)

11- What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s 
    contents? Explain.

    Status Code- 304
    Response Phrase- Not Modified
    The server didn't return any file's contents since the browser loaded it from cache.

![image](https://github.com/KVNuhman/networking/assets/46161259/b67891dd-aed7-4244-8c19-efae5423e6b5)

12- How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?

    No. of HTTP GET requests- 3 Packet No. 172 contains GET message for Bill.
![image](https://github.com/KVNuhman/networking/assets/46161259/7c5bd7d8-1d79-42dd-9bf6-662e91f69005)

13- Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

    Packet no.182 contains status code (200) and phrase (ok) associated with the response to the HTTP GET request.
![image](https://github.com/KVNuhman/networking/assets/46161259/15b7f07c-f90f-47f7-b4b0-d2fabb4bccab)

14- What is the status code and phrase in the response?

    Status Code- 200
    Phrase- OK
![image](https://github.com/KVNuhman/networking/assets/46161259/68154f30-e025-4026-8025-0fc170e7b3aa)

15- How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?

![image](https://github.com/KVNuhman/networking/assets/46161259/5873ca74-d921-4773-b3ca-6c89be2f16f3)

16- What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?

    Status Code- 401
    Phrase- Unauthorized

![image](https://github.com/KVNuhman/networking/assets/46161259/ad308550-1cfb-4bca-982d-deab333ba95a)

17- When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

    New Field- Authorization

![image](https://github.com/KVNuhman/networking/assets/46161259/25a15916-11a9-4665-bc0d-fadb84f1ebf7)





