# Experiment 9: File Transfer and Access Using FTP

## Aim
To install and configure the **vsftpd** FTP server on Linux, perform file transfer operations (`put`, `get`, `mkdir`, `rmdir`, `delete`) using the Linux **FTP client**, and apply basic file protection (`chattr`).

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `vsftpd` and `ftp`

---

## Brief Theory
- **FTP (File Transfer Protocol)** transfers files between a client and server over **TCP** using two channels:
  - **Control Connection (`Port 21`):** Sends commands (`USER`, `PASS`, `RETR`, `STOR`) and receives 3-digit status codes (`220`, `230`, `530`).
  - **Data Connection (`Port 20` or Passive port):** Transfers actual file data and directory listings.
- **Transfer Modes:** **`ascii`** (for plain text) and **`binary`** (for images, PDFs, `.bin`, archives).

---

## Step-by-Step Procedure

### Step 1: Install `vsftpd` and `ftp`
Open a terminal and run:
```bash
sudo apt update
sudo apt install -y vsftpd ftp
```

---

### Step 2: Configure `/etc/vsftpd.conf`
1. Back up the original config:
   ```bash
   sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
   ```
2. Open the configuration file:
   ```bash
   sudo nano /etc/vsftpd.conf
   ```
3. Ensure these lines are uncommented/set (remove `#` if present, or add them):
   ```ini
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   ```
   Save and exit `nano` (`Ctrl + O`, `Enter`, `Ctrl + X`).
4. Restart and verify the FTP service:
   ```bash
   sudo systemctl restart vsftpd
   sudo systemctl status vsftpd --no-pager
   ```
   *(If `ufw` firewall is enabled for 2-PC testing, allow FTP: `sudo ufw allow 20,21/tcp`.)*

---

### Step 3: Prepare Test Files
Create a client folder with a sample file to upload, and a server file in your home directory to download:
```bash
# File on server (your home directory)
echo "Hello from FTP Server" > ~/server_file.txt

# Client working directory and upload file
mkdir -p ~/cn_lab/exp9
cd ~/cn_lab/exp9
echo "Hello from FTP Client" > hello.txt
```

---

### Step 4: Connect and Perform FTP Operations
Connect to the local FTP server (`127.0.0.1`, or replace with the Server PC's IP address):
```bash
ftp 127.0.0.1
```
Enter your Linux **username** and **password** when prompted (`230 Login successful.`). Then run these commands inside the `ftp>` prompt:

```text
ftp> pwd                 # Print current remote directory
ftp> ls                  # List files on server
ftp> binary              # Switch to binary mode
ftp> put hello.txt       # Upload hello.txt from ~/cn_lab/exp9 to server home (~/)
ftp> get server_file.txt # Download server_file.txt from server to ~/cn_lab/exp9
ftp> mkdir testdir       # Create a directory on the server
ftp> ls                  # Verify hello.txt and testdir exist on server
ftp> rmdir testdir       # Remove directory on server
ftp> delete hello.txt    # Delete uploaded file on server
ftp> bye                 # Disconnect and exit FTP
```
*(Tip: Inside `ftp>`, you can also use `open <ip>` to connect and `disconnect` to close a session without exiting `ftp`.)*

Verify the downloaded file locally:
```bash
cat ~/cn_lab/exp9/server_file.txt
```

---

### Step 5: Protect a File Against Accidental Deletion (`chattr`)
```bash
# Lock server_file.txt so even root/FTP delete cannot remove it
sudo chattr +i ~/server_file.txt

# To unlock it later:
sudo chattr -i ~/server_file.txt
```

---

## Conclusion
In this experiment, we installed and configured `vsftpd` on Linux (`write_enable=YES`, `anonymous_enable=NO`), connected via the `ftp` CLI client, performed uploads (`put`), downloads (`get`), and directory operations (`mkdir`, `rmdir`, `delete`), and tested file immutability with `chattr`.

## Outcome
Able to install and configure a `vsftpd` FTP server and perform authenticated file and directory operations using FTP on Linux.
