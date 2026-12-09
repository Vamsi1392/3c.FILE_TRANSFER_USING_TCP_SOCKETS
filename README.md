# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
# Server
```

import socket
import os

s = socket.socket()
host = socket.gethostname()
port = 60000

s.bind((host, port))
s.listen(5)

print("Server is waiting for client...")

while True:
    conn, addr = s.accept()
    print("Connected to:", addr)

    data = conn.recv(1024)
    print("Server received:", data.decode())

    filename = os.path.join(os.path.dirname(os.path.abspath(__file__)), "mytext.txt")

    if os.path.exists(filename):
        with open(filename, 'rb') as f:
            while True:
                data = f.read(1024)
                if not data:
                    break
                conn.sendall(data)

        print("File sent successfully")
    else:
        print("File not found")

    conn.close()
    print("Connection closed")

```
# Client
```

import socket

s = socket.socket()
host = socket.gethostname()
port = 60000

s.connect((host, port))
print("Connected to server")

s.sendall("Hello server!".encode())

with open('received_file.txt', 'wb') as f:
    while True:
        data = s.recv(1024)
        if not data:
            break

        f.write(data)
        print("Receiving data...")

print("Successfully received the file")

s.close()
print("Connection closed")

```
## OUPUT
# Server
<img width="1842" height="228" alt="image" src="https://github.com/user-attachments/assets/90dee7c9-43a3-48da-a57d-33f4f8994e59" />

# Client
<img width="1452" height="192" alt="image" src="https://github.com/user-attachments/assets/beb5e7a6-6626-4e3a-93ef-968e324e6de9" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
