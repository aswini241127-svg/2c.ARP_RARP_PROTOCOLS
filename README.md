# 2c.SIMULATING ARP /RARP PROTOCOLS
```
DEVELOPED BY: ASWINI       REG NO: 212225240015
```
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
## PROGRAM - ARP
```
client side:
import socket 
s=socket.socket() 
s.bind(('localhost',8000)) 
s.listen(5) 
c,addr=s.accept() 
address={"165.165.80.80":"6A:08:AA:C2","165.165.79.1":"8A:BC:E3:FA"}; 
while True: 
  ip=c.recv(1024).decode() 
  try: 
    c.send(address[ip].encode()) 
  except KeyError: 
    c.send("Not Found".encode())
server side:
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    ip=input("Enter logical Address : ") 
    s.send(ip.encode()) 
    print("MAC Address",s.recv(1024).decode())
```
## OUPUT - ARP
<img width="1467" height="876" alt="image" src="https://github.com/user-attachments/assets/f4970095-79d9-469b-9873-275258dc630b" />
<img width="1403" height="863" alt="image" src="https://github.com/user-attachments/assets/7646bf31-498b-4fb5-b23d-4138e0d0fa67" />


## PROGRAM - RARP
```
client side:
import socket
s = socket.socket()
s.connect(('localhost',9000))
while True:
    ip = input("Enter MAC Address : ")
    s.send(ip.encode())
    print("Logical Address", s.recv(1024).decode())
server side:
import socket
s = socket.socket()
s.bind(('localhost',9000))
s.listen(5)
c, addr = s.accept()
address = { "6A:08:AA:C2":"192.168.1.100", "A:BC:E3:FA":"192.168.1.99"}
while True:
    ip = c.recv(1024).decode()
    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```
## OUPUT -RARP
<img width="1212" height="827" alt="image" src="https://github.com/user-attachments/assets/c6b78230-a007-414c-9275-bb8d2f93a32e" />
<img width="1028" height="741" alt="image" src="https://github.com/user-attachments/assets/20661752-8622-4bc5-9f31-14a22f1cddfd" />



## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
