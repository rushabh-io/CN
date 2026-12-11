# Experiment 8: Socket Programming Using TCP and UDP (Java on Linux)

## Aim
To implement client-server socket communication programs using **TCP** (`ServerSocket` / `Socket`) and **UDP** (`DatagramSocket` / `DatagramPacket`) in **Java** on Linux.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- Java Development Kit (`default-jdk`)

---

## Brief Theory
- **TCP (`ServerSocket` / `Socket`):** Connection-oriented, reliable stream protocol. The server listens on a port (`accept()`), and the client connects (`new Socket(ip, port)`).
- **UDP (`DatagramSocket` / `DatagramPacket`):** Connectionless protocol. Messages are packed into `DatagramPacket` objects (up to 64 KB) with destination IP and port and sent via `send()` / `receive()`.

---

## Step-by-Step Procedure

### Step 1: Install Java (if not already installed) and Create Lab Folder
```bash
sudo apt update
sudo apt install -y default-jdk
java -version
javac -version

mkdir -p ~/cn_lab/exp8
cd ~/cn_lab/exp8
```

---

### Part A: TCP Client–Server Program in Java

#### Step 2: Create `TCPServer.java`
Run `nano TCPServer.java` and paste the following code (save with `Ctrl + O`, `Enter`, `Ctrl + X`):

```java
import java.io.*;
import java.net.*;

public class TCPServer {
    public static void main(String[] args) {
        int port = 8080;
        try (ServerSocket server = new ServerSocket(port)) {
            System.out.println("TCP Server listening on port " + port + "...");
            try (Socket client = server.accept();
                 BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream()));
                 PrintWriter out = new PrintWriter(client.getOutputStream(), true);
                 BufferedReader console = new BufferedReader(new InputStreamReader(System.in))) {

                System.out.println("Client connected: " + client.getInetAddress());
                String msg;
                while ((msg = in.readLine()) != null) {
                    System.out.println("Client: " + msg);
                    if (msg.equalsIgnoreCase("exit")) break;

                    System.out.print("Server: ");
                    String reply = console.readLine();
                    out.println(reply);
                    if (reply == null || reply.equalsIgnoreCase("exit")) break;
                }
            }
        } catch (IOException e) {
            System.err.println("Server error: " + e.getMessage());
        }
    }
}
```

#### Step 3: Create `TCPClient.java`
Run `nano TCPClient.java` and paste:

```java
import java.io.*;
import java.net.*;

public class TCPClient {
    public static void main(String[] args) {
        String host = (args.length > 0) ? args[0] : "127.0.0.1";
        int port = 8080;
        try (Socket socket = new Socket(host, port);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader console = new BufferedReader(new InputStreamReader(System.in))) {

            System.out.println("Connected to TCP Server " + host + ":" + port + " (type 'exit' to quit)");
            while (true) {
                System.out.print("You: ");
                String msg = console.readLine();
                out.println(msg);
                if (msg == null || msg.equalsIgnoreCase("exit")) break;

                String reply = in.readLine();
                if (reply == null) break;
                System.out.println("Server: " + reply);
                if (reply.equalsIgnoreCase("exit")) break;
            }
        } catch (IOException e) {
            System.err.println("Client error: " + e.getMessage());
        }
    }
}
```

#### Step 4: Compile & Run TCP Programs (Use 2 Terminals)
```bash
# Compile both files inside ~/cn_lab/exp8
javac TCPServer.java TCPClient.java

# Terminal 1 (Start Server first):
cd ~/cn_lab/exp8 && java TCPServer

# Terminal 2 (Start Client):
cd ~/cn_lab/exp8 && java TCPClient 127.0.0.1
```
*(To run across two Linux PCs, start `java TCPServer` on PC 1 and `java TCPClient <PC1_IP>` on PC 2.)*

---

### Part B: UDP Client–Server Program in Java

#### Step 5: Create `UDPServer.java`
Run `nano UDPServer.java` and paste:

```java
import java.net.*;

public class UDPServer {
    public static void main(String[] args) {
        int port = 9090;
        try (DatagramSocket socket = new DatagramSocket(port)) {
            System.out.println("UDP Server listening on port " + port + "...");
            byte[] buf = new byte[1024];

            while (true) {
                DatagramPacket packet = new DatagramPacket(buf, buf.length);
                socket.receive(packet);

                String msg = new String(packet.getData(), 0, packet.getLength()).trim();
                System.out.println("Client (" + packet.getAddress() + "): " + msg);
                if (msg.equalsIgnoreCase("exit")) break;

                byte[] replyBytes = ("ACK: " + msg).getBytes();
                DatagramPacket reply = new DatagramPacket(
                        replyBytes, replyBytes.length, packet.getAddress(), packet.getPort());
                socket.send(reply);
            }
        } catch (Exception e) {
            System.err.println("UDP Server error: " + e.getMessage());
        }
    }
}
```

#### Step 6: Create `UDPClient.java`
Run `nano UDPClient.java` and paste:

```java
import java.io.*;
import java.net.*;

public class UDPClient {
    public static void main(String[] args) {
        String host = (args.length > 0) ? args[0] : "127.0.0.1";
        int port = 9090;
        try (DatagramSocket socket = new DatagramSocket();
             BufferedReader console = new BufferedReader(new InputStreamReader(System.in))) {

            InetAddress address = InetAddress.getByName(host);
            System.out.println("UDP Client ready for " + host + ":" + port + " (type 'exit' to quit)");

            while (true) {
                System.out.print("You: ");
                String msg = console.readLine();
                if (msg == null) break;

                byte[] sendData = msg.getBytes();
                DatagramPacket sendPacket = new DatagramPacket(sendData, sendData.length, address, port);
                socket.send(sendPacket);
                if (msg.equalsIgnoreCase("exit")) break;

                byte[] recvBuf = new byte[1024];
                DatagramPacket recvPacket = new DatagramPacket(recvBuf, recvBuf.length);
                socket.receive(recvPacket);
                System.out.println(new String(recvPacket.getData(), 0, recvPacket.getLength()));
            }
        } catch (Exception e) {
            System.err.println("UDP Client error: " + e.getMessage());
        }
    }
}
```

#### Step 7: Compile & Run UDP Programs (Use 2 Terminals)
```bash
# Compile both files inside ~/cn_lab/exp8
javac UDPServer.java UDPClient.java

# Terminal 1 (Start UDP Server):
cd ~/cn_lab/exp8 && java UDPServer

# Terminal 2 (Start UDP Client):
cd ~/cn_lab/exp8 && java UDPClient 127.0.0.1
```

---

## Conclusion
In this experiment, we wrote, compiled, and executed both **TCP** (`ServerSocket`/`Socket`) and **UDP** (`DatagramSocket`/`DatagramPacket`) client-server programs in Java on Linux and verified bidirectional message exchange.

## Outcome
Able to implement Transport Layer client-server applications using TCP and UDP sockets in Java on Linux.
