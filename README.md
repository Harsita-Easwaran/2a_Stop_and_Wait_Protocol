# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
### Server:
```

import socket

s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

s.bind(('127.0.0.1', 56595))
s.listen(5)

print("Waiting for connection...")
c, addr = s.accept()
print("Client connected")

while True:
    data = c.recv(1024).decode()

    if not data or data.lower() == "exit":
        break

    print("Received Frame:", data)
    c.send("ACK Received".encode())

c.close()
s.close()

```
### Client:
```

import socket

s = socket.socket()
s.connect(('127.0.0.1', 56595))

while True:
    data = input("Enter a data: ")
    s.send(data.encode())

    if data.lower() == "exit":
        break

    ack = s.recv(1024).decode()
    print(ack)

s.close()

```

## OUTPUT
<img width="2880" height="1706" alt="image" src="https://github.com/user-attachments/assets/c3b0fd4c-e639-48f6-8106-f64d6b2eb62c" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
