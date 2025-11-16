## Q1 understanding how web works


### what happpen when you type a url ? 
>1. User enters URL
>2. Browser checks cache
>3. DNS lookup (domain → IP)
>4. TCP handshake
>5. TLS handshake (HTTPS)
>6. Browser sends HTTP request
>7. Server processes request
>8. Server sends HTTP response
>9. Browser renders HTML/CSS/JS
>10. Browser makes additional requests for assets


## Q2 client server architechure

>Client–Server Architecture is a communication model where the client sends requests and the server processes them and returns responses.

### diagram
```
Client (Browser / App)
        |
        |  HTTP Request
        v
-------------------------
|       Server          |
|  Backend + Database   |
-------------------------
        |
        |  Response
        v
Client shows data
```


## Q3 HTTP , DNS , IP , SERVER


### 1. HTTP (HyperText Transfer Protocol)
>HTTP is a communication protocol used between client (browser) and server.

**Client sends HTTP Request**

**Server sends HTTP Response**

### diagram

```
Client (Browser)
       |
       |  HTTP Request  ---> (GET /home)
       |
       v
----------------------
|      SERVER        |
|  Processes request |
----------------------
       |
       |  HTTP Response  ---> (HTML / JSON)
       v
Client displays result

```
### example request 

```
GET /page HTTP/1.1
Host: example.com
```

### 2. DNS (Domain Name System)
>DNS is like the phonebook of the Internet.

>👉 It converts domain name → IP address

#### example

>google.com → 142.250.76.78

### digram
```
You type: google.com
        |
        v
-------------------------
|      DNS Server       |
| (finds IP address)    |
-------------------------
        |
        v
Returns IP: 142.250.76.78
```
### 3. IP Address (Internet Protocol Address)

>IP is the address of a device on the internet.

>It tells the browser where the server is located.


#### example of IPv4
>142.250.76.78

#### example of IPv6
>2404:6800:4009:805::200e

### digram
```
Domain: google.com
DNS → gives IP: 142.250.76.78

Browser uses IP to reach server:
Browser ----> 142.250.76.78 ----> Google Server
```

## 4. server

```
Server is a powerful computer that:
Stores websites
Runs backend code (Node.js, Java, Python)
Stores databases
Sends data to clients
```
### Diagram
```
 -------------------------
|        SERVER           |
|  Backend Code (API)     |
|  Database (MySQL/Mongo) |
|  Files (HTML/CSS/JS)    |
 -------------------------
It waits for requests → processes → responds.
```

# ⭐ 🔥 Putting All Four Together (Complete Flow Diagram)

```
User types: www.example.com
           |
           v
     1. DNS Lookup
 --------------------------
|      DNS SERVER         |
|  www.example.com -> IP  |
|    returns: 93.184.216.34|
 --------------------------
           |
           v
     2. Browser now knows IP
           |
           v
  3. HTTP Request sent to Server
 -----------------------------
|          SERVER             |
| IP: 93.184.216.34           |
| Runs backend code           |
| Returns HTML/JSON           |
 -----------------------------
           |
           v
   4. HTTP Response received
           |
           v
   Browser renders website

```

> # summary 

```
HTTP → Language used between browser & server
DNS → Converts domain name → IP address
IP → Actual address of server
Server → Machine that stores website & sends response
```


# basic linux commands for devs

```
pwd         → where am I?
ls          → show files
cd          → move between folders
mkdir       → create folder
touch       → create file
rm / rm -r  → delete
cp / mv     → copy/move
cat         → read file
nano/vim    → edit file
curl        → test API
ssh         → connect to server
git         → version control

```