# Experiment 7: Perform Network Discovery Using Discovery Tools (Nmap)

## Aim
To install and use **Nmap** on Linux to discover active hosts, scan open TCP/UDP ports, detect service versions and operating systems, and export scan results.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `nmap`, `iproute2`, `python3`

> **Note:** Only scan `127.0.0.1` (localhost) or your authorized lab network.

---

## Step-by-Step Procedure

### Step 1: Install Nmap
Open a terminal and run:
```bash
sudo apt update
sudo apt install -y nmap iproute2 python3
```
Verify installation:
```bash
nmap --version
```

---

### Step 2: Find Your Local Network Subnet
Run:
```bash
ip -br addr show
```
Suppose your active interface (`enp0s3` or `wlp2s0`) shows `192.168.1.10/24`. Your local subnet is **`192.168.1.0/24`**.

*(Optional — start a local test web server so you always have a guaranteed open port `8080` on `127.0.0.1` even without internet/LAN hosts):*
```bash
python3 -m http.server 8080 >/dev/null 2>&1 &
```

---

### Step 3: Perform Nmap Discovery Scans

Create a folder to store your scan output:
```bash
mkdir -p ~/cn_lab/exp7
cd ~/cn_lab/exp7
```

1. **Host Discovery (Ping Scan — find active devices on your LAN):**
   ```bash
   sudo nmap -sn 192.168.1.0/24
   ```
   *(Replace `192.168.1.0/24` with your actual subnet from Step 2.)*

2. **Port Scanning (find open ports on a host):**
   ```bash
   # Scan common ports on localhost (or replace 127.0.0.1 with target IP)
   nmap -p 21,22,23,80,443,8080 127.0.0.1

   # Scan all 65,535 ports
   nmap -p 1-65535 127.0.0.1
   ```

3. **Service and Version Detection (`-sV`):**
   ```bash
   nmap -sV -p 8080 127.0.0.1
   ```
   Shows the exact running service (e.g., `SimpleHTTPServer 0.6 (Python 3.x)`).

4. **Operating System Detection (`-O`):**
   ```bash
   sudo nmap -O 127.0.0.1
   ```

5. **Save Scan Results to XML / Normal Text File:**
   ```bash
   nmap -sV -p 8080 -oX scan_results.xml -oN scan_results.txt 127.0.0.1
   cat scan_results.txt
   ```

*(If you started the Python test server in Step 2, stop it when done)*:
```bash
kill %1
```

---

### Optional: MRTG Traffic Monitoring Reference
If your lab also demonstrates **MRTG (Multi Router Traffic Grapher)** with an SNMP-enabled device:
```bash
sudo apt install -y mrtg
sudo cfgmaker public@192.168.1.1 > /etc/mrtg.cfg
sudo indexmaker /etc/mrtg.cfg > /var/www/html/mrtg/index.html
```

---

## Conclusion
In this experiment, we installed and used Nmap on Linux to discover live hosts (`-sn`), scan open ports (`-p`), identify service versions (`-sV`) and operating systems (`-O`), and export structured scan reports.

## Outcome
Able to perform authorized network discovery, port scanning, and service/OS enumeration using Nmap on Linux.
