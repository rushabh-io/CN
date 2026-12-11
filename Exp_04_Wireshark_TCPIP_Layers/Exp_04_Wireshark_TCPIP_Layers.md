# Experiment 4: Use Wireshark to Understand the Operation of TCP/IP Layers

## Aim
To install and use **Wireshark** on Linux to capture live packets in promiscuous/non-promiscuous mode, apply display filters, and inspect packet encapsulation across the **TCP/IP layers**.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `wireshark`, `curl`, `dnsutils`, `iputils-ping`

---

## Brief Theory
- **Wireshark** captures live network packets and displays each protocol layer clearly in the **Packet Details** pane:
  1. **Link Layer (`Ethernet II` / `ARP`):** Source & Destination MAC addresses, EtherType (`0x0800` IPv4, `0x0806` ARP).
  2. **Internet Layer (`IPv4` / `ICMP`):** Source & Destination IP, TTL, Protocol (`1`=ICMP, `6`=TCP, `17`=UDP).
  3. **Transport Layer (`TCP` / `UDP`):** Source & Destination ports, TCP flags (`SYN`, `ACK`, `FIN`), sequence/ack numbers.
  4. **Application Layer (`DNS` / `HTTP`):** DNS queries/answers, HTTP `GET` / `200 OK`.
- **Promiscuous Mode:** Captures all traffic visible on the network interface, not just packets addressed to your MAC address.
- **Default Wireshark Colors:** Green = TCP, Light Blue = UDP, Dark Blue = DNS, Black = TCP errors/out-of-order.

---

## Step-by-Step Procedure

### Step 1: Install Wireshark and Fix Capture Permissions (Important!)
Open a terminal and run:
```bash
sudo apt update
sudo apt install -y wireshark curl dnsutils iputils-ping
```
When asked *"Should non-superusers be able to capture packets?"*, choose **`<Yes>`**.

If you don't see network interfaces when opening Wireshark, add your user to the `wireshark` group:
```bash
sudo dpkg-reconfigure wireshark-common    # Select <Yes>
sudo usermod -aG wireshark "$USER"
newgrp wireshark
```

### Step 2: Start Packet Capture
1. Launch Wireshark from terminal:
   ```bash
   wireshark &
   ```
2. *(Optional)* Check **Capture → Options** to verify **Promiscuous Mode** is enabled/disabled as required.
3. Double-click your active network interface (e.g., `eth0`, `enp0s3`, `wlp2s0`, or `lo` for loopback) to begin capturing live packets.

### Step 3: Generate Test Traffic Across TCP/IP Layers
Open another terminal and run these commands while Wireshark is capturing:
```bash
# 1. ICMP (Internet Layer)
ping -c 4 8.8.8.8

# 2. DNS over UDP (Transport + Application Layer)
dig google.com

# 3. HTTP over TCP (Transport 3-Way Handshake + Application Layer)
curl -i http://example.com
```
*(If your lab PC has no internet access, start a quick local HTTP server in a terminal with `python3 -m http.server 8080 &`, run `curl -i http://127.0.0.1:8080` and `ping -c 4 127.0.0.1` while capturing on `lo`, then stop it with `kill %1`.)*

### Step 4: Stop Capture
Click the **Red Square (Stop)** button at the top-left of Wireshark.

### Step 5: Apply Filters & Inspect TCP/IP Layers
Type a filter in the top **Display Filter** bar and press **Enter**:

| Filter | Layer / Protocol | What to Inspect in Packet Details (Middle Pane) |
| :--- | :--- | :--- |
| `arp` | Link Layer | Expand **Ethernet II** (Broadcast MAC `ff:ff:ff:ff:ff:ff`) and **ARP** (Sender/Target IP & MAC). |
| `icmp` | Internet Layer | Expand **IPv4** (Src/Dst IP, `TTL`, `Protocol: ICMP (1)`) and **ICMP** (`Type 8` Request / `Type 0` Reply). |
| `dns` | Transport (UDP) + App | Expand **UDP** (`Dst Port: 53`) and **Domain Name System** (Query & Resolved IP). |
| `http` | Transport (TCP) + App | Right-click an HTTP packet → **Follow → TCP Stream** to view full request/response; also inspect `[SYN]`, `[SYN, ACK]`, `[ACK]` above it in `tcp.port == 80`. |

---

## Conclusion
In this experiment, we installed Wireshark on Linux, captured live network packets, applied protocol display filters (`arp`, `icmp`, `dns`, `http`), and inspected the encapsulation of headers across the Link, Internet, Transport, and Application layers of the TCP/IP model.

## Outcome
Able to capture and filter live network traffic using Wireshark on Linux and analyze protocol headers across all TCP/IP layers for network troubleshooting.
