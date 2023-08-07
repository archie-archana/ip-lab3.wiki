### Exploration of HTTP:


![image](https://github.com/archie-archana/ip-lab3/assets/140914702/bc868a43-4478-4ae0-b34a-9e1cdccf6ff3)




1.1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?


    --Browser is running on HTTP version 1.1.
    --The server runs on HTTP version 1.1

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/9f757ab4-5fde-4fff-97b9-38641430dee4)


1.2. What languages (if any) do your browser indicate that it can accept to the server? 
 
   -- The browser indicated it can accept EN-gb(English UNitedKingdom)

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/400a3979-d89e-425c-81ff-37b52f220feb)

1.3. What is the IP address of your computer? Of the gaia.cs.umass.edu server?
  
   --The IP addresss of computer is 10.11.130.233
   
   --The Service address is 108.158.231.50

1.4. What is the status code returned from the server to your browser?

   -- 200 ok

1.5. When was the HTML file that you are retrieving last modified at the server?

The file was last modified at the server on 07 Aug 2023 09:22:27 GMT 

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/50e48392-95ba-4255-9fee-3ca6bf4fe01f)


1.6. How many bytes of content are being returned to your browser?

 - 660 bytes of content were returned to browser

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/1901d481-36b1-4fba-bd1f-852514d59e4d)

1.7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

  -- The raw data appears to match up exactly with what is shown in the packet-listing window


***


## 2.

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/d5a9b193-1b3c-45c2-be7e-89b8e73752f2)


2.8.Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

    -- NO

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/d5a9b193-1b3c-45c2-be7e-89b8e73752f2)




2.9.Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?

  --Yes the server explicitly return the contents of the file

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/069c94e4-efe2-440e-8eed-1867290e7015)


2.10.Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED- SINCE:” header?

-- If-Modified-Since: Mon, 07 Aug 2023 05:59:01 GMT

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/0e49a51c-9bd7-4218-a56c-552832b581d0)

2.11.What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.



we got  - HTTP/1.1 304 Not Modified 

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/57f1ed5c-a400-4f92-ad44-c31350e37c64)


***


## 3.

3.12.How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights

-- browser sent only 1 HTTP GET request messages.The packet that contained the GET message was packet number 167.

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/d097f1ba-7ff1-423b-ae85-573e5c25e837)


3.13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

--The packet that contains the status code and phrase which server sent in response to GET message was

   packet number 906

   Phrase : 304 Not Modified

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/cef751d7-7f21-4fa8-af2c-11247e8b9987)


3.14. What is the status code and phrase in the response?

--The code and phrase in the response was 200 OK.

3.15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?

 -- 4 data-containing TCP segments were needed to carry the single HTTP response

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/b8be3e5f-1a26-416b-bde9-6894dff4a216)


***


### 4.

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/0aae8498-65cd-4de7-92f0-06188247ac87)


4.16. What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?


--  Status code - 401. Phrase - Unauthorized  

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/461c3961-ee53-49be-9c7f-678a7aa04cf1)


4.17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

-- "Authorization" field got included in the HTTP.

![image](https://github.com/archie-archana/ip-lab3/assets/140914702/d287bce0-b637-4c83-a6d5-27ad4f10070f)
