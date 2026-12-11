# Experiment 10: Perform Remote Login Using Telnet Server

## Aim
To install and configure a **Telnet server (`telnetd`)** on Linux and perform interactive remote login and command execution using the **Telnet client**.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `telnetd`, `openbsd-inetd`, `telnet`

---

## Brief Theory
- **Telnet** is an Application Layer protocol running on **TCP Port 23** that provides interactive, text-based remote terminal access.
- Telnet uses `openbsd-inetd` (or `xinetd`) to listen on Port 23 and start `/usr/sbin/in.telnetd` when a client connects.
- **Security Note:** Telnet transmits usernames, passwords, and commands in **plaintext**, so **SSH (Port 22)** is used instead in production.

---

## Step-by-Step Procedure

### Step 1: Install Telnet Server and Client
Open a terminal and run:
```bash
sudo apt update
sudo apt install -y telnetd openbsd-inetd telnet
```

---

### Step 2: Verify and Start the Telnet Service
1. Check that `telnet` is enabled in `/etc/inetd.conf`:
   ```bash
   grep "^telnet" /etc/inetd.conf
   ```
   You should see:
   ```text
   telnet  stream  tcp     nowait  telnetd /usr/sbin/tcpd  /usr/sbin/in.telnetd
   ```
2. Restart `openbsd-inetd` and verify Port `23` is listening:
   ```bash
   sudo systemctl restart openbsd-inetd
   ss -tuln | grep :23
   ```
   *(If `ufw` firewall is enabled for 2-PC testing, run: `sudo ufw allow 23/tcp`.)*

---

### Step 3: Create a Standard User for Telnet Login (Optional)
> **Important:** Direct `root` login via Telnet is blocked by Linux for security. Always log in using a regular Linux user account (your own user or a new test user):

```bash
sudo adduser telnetuser
# Enter a simple password when prompted
```

---

### Step 4: Connect via Telnet Client
Connect to `127.0.0.1` (or replace with the Server PC's IP address):
```bash
telnet 127.0.0.1
```

Log in with `telnetuser` (or your Linux username) and password, then run remote commands:
```text
lab-pc login: telnetuser
Password:

telnetuser@lab-pc:~$ whoami
telnetuser
telnetuser@lab-pc:~$ pwd
/home/telnetuser
telnetuser@lab-pc:~$ ls
telnetuser@lab-pc:~$ hostname
telnetuser@lab-pc:~$ exit
```
*(If a Telnet session ever freezes, press **`Ctrl + ]`** and type `quit`.)*

---

### Step 5: Stop Telnet After Practical (Recommended Security Hygiene)
```bash
sudo systemctl stop openbsd-inetd
```

---

## Conclusion
In this experiment, we installed `telnetd`, `openbsd-inetd`, and the `telnet` client on Linux, verified TCP Port 23 was listening, and successfully performed remote login and command execution across a virtual terminal session.

## Outcome
Able to configure a Telnet server on Linux, establish remote login sessions from a client, and execute remote shell commands.
