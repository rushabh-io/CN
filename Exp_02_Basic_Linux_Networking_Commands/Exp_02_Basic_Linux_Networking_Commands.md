# Experiment 2: Basic Networking Commands in Linux

## Aim
To execute and understand basic Linux networking commands (`ping`, `traceroute`, `nslookup`, `netstat`, `arp`, `rarp`, `ip`, `ifconfig`, `dig`, and `route`) for checking connectivity, DNS resolution, interfaces, and routing tables.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- Terminal access

### Step 0: Install Required Packages (Run Once to Avoid "Command Not Found" Errors)
```bash
sudo apt update
sudo apt install -y iputils-ping traceroute dnsutils net-tools iproute2
```

---

## Step-by-Step Execution in Linux Terminal

Open a terminal (`Ctrl + Alt + T`) and run each command below:

### 1. `ping` — Check Host Reachability & Latency
Sends ICMP Echo Request packets to a host (`-c 4` stops after 4 packets):
```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```
**Output check:** Look for `4 packets transmitted, 4 received, 0% packet loss` and `time=... ms`.

---

### 2. `traceroute` (Linux equivalent of Windows `tracert`) — Trace Packet Path
Displays each router hop between your PC and the destination:
```bash
traceroute google.com
```
*(If hops show `* * *`, the router blocks ICMP/UDP probes; use `traceroute -n 8.8.8.8` for faster numeric output.)*

---

### 3. `nslookup` — Query DNS Records
Resolves a domain name to its IP address using DNS:
```bash
nslookup google.com
```
To query MX (mail) records:
```bash
nslookup -type=MX gmail.com
```

---

### 4. `dig` — Detailed DNS Lookup
Provides complete DNS query/answer details (header status, TTL, query time):
```bash
dig google.com
dig +short google.com
```

---

### 5. `netstat` — View Network Connections & Open Ports
Displays listening ports and active TCP/UDP connections:
```bash
# View all listening TCP/UDP ports (numeric)
netstat -tuln

# View all active connections
netstat -a
```
*(Modern Linux alternative: `ss -tuln`.)*

---

### 6. `arp` — View & Manage ARP Table (IP → MAC)
Shows the IP-to-MAC address mapping on your local LAN:
```bash
arp -a
```
To delete an ARP entry (requires `sudo`):
```bash
sudo arp -d <ip_address>
```
*(Modern Linux alternative: `ip neigh show`.)*

---

### 7. `rarp` — Reverse ARP (MAC → IP)
Historically used by diskless systems to request an IP address from a MAC address.
- **Note for Modern Linux:** Kernel RARP support was removed in Linux 2.4+ and replaced by **DHCP**, so `rarp -a` returns `command not found` on Ubuntu/Debian.
- **Check modern MAC-to-IP mappings instead:**
```bash
ip neigh show
```

---

### 8. `ip` — Modern Interface & Route Management
Replaces legacy `ifconfig` and `route`:
```bash
# Show all network interfaces and IP addresses
ip addr show

# Short readable summary
ip -br addr show

# Show routing table
ip route show
```

---

### 9. `ifconfig` — Legacy Interface Configuration
Displays network interfaces, IP addresses, subnet masks, and MAC addresses:
```bash
ifconfig
```
To bring an interface up or down (replace `enp0s3` with your actual interface name from `ifconfig`):
```bash
sudo ifconfig enp0s3 up
```

---

### 10. `route` — View & Manage IP Routing Table
Displays the kernel IP routing table numerically (`-n`):
```bash
route -n
```
To add a default gateway temporarily (replace `<gateway_ip>` with your actual router IP, e.g., `192.168.1.1`):
```bash
sudo route add default gw <gateway_ip>
```

---

## Conclusion
In this experiment, we executed core Linux networking commands (`ping`, `traceroute`, `nslookup`, `dig`, `netstat`, `arp`, `ip`, `ifconfig`, and `route`) and understood how they test connectivity, inspect interfaces, resolve DNS names, and view routing and ARP tables.

## Outcome
Able to use standard Linux CLI networking commands to inspect interfaces, check reachability, trace routes, resolve DNS queries, and troubleshoot basic network issues.
