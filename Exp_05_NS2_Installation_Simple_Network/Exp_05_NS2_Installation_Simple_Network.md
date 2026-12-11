# Experiment 5: Installation of NS2 and Creation of a Simple Wired Network

## Aim
To install **Network Simulator 2 (NS2)** and **NAM (Network Animator)** on Linux and write an OTcl program to create and simulate a 4-node wired network topology with UDP/CBR traffic.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `ns2` and `nam`

---

## Brief Theory
- **NS2 (Network Simulator 2)** is an open-source, discrete-event simulator used to simulate wired and wireless networks without physical hardware.
- **Languages Used:** **C++** (fast backend packet simulation) and **OTcl** (simple frontend scripts to define nodes, links, agents, and event schedules).
- **NAM (Network Animator):** Visualizes the simulated topology, packet flow, and queue drops saved in `.nam` files.

---

## Step-by-Step Procedure

### Step 1: Install NS2 and NAM on Linux
Open a terminal and run:
```bash
sudo apt update
sudo apt install -y ns2 nam
```
Verify installation:
```bash
which ns nam
```

---

### Step 2: Create a Working Directory and Simulation File
Create a dedicated folder and open a new file named `exp5_wired.tcl`:
```bash
mkdir -p ~/cn_lab/exp5
cd ~/cn_lab/exp5
nano exp5_wired.tcl
```

---

### Step 3: Write the NS2 OTcl Script (`exp5_wired.tcl`)
Paste the following code into `exp5_wired.tcl` (save in `nano` using `Ctrl + O`, `Enter`, then `Ctrl + X`):

```tcl
# Create a simulator object
set ns [new Simulator]

# Define colors for data flows
$ns color 1 Blue
$ns color 2 Red

# Open trace and NAM output files
set tf [open out.tr w]
$ns trace-all $tf

set nf [open out.nam w]
$ns namtrace-all $nf

# Define 'finish' procedure
proc finish {} {
    global ns tf nf
    $ns flush-trace
    close $tf
    close $nf
    exec nam out.nam &
    exit 0
}

# Create four nodes
set n0 [$ns node]
set n1 [$ns node]
set n2 [$ns node]
set n3 [$ns node]

# Create duplex links between nodes
$ns duplex-link $n0 $n2 1Mb 10ms DropTail
$ns duplex-link $n1 $n2 1Mb 10ms DropTail
$ns duplex-link $n3 $n2 1Mb 10ms SFQ

# Set layout orientation for NAM
$ns duplex-link-op $n0 $n2 orient right-down
$ns duplex-link-op $n1 $n2 orient right-up
$ns duplex-link-op $n2 $n3 orient right

# Monitor the queue between node 2 and node 3
$ns duplex-link-op $n2 $n3 queuePos 0.5

# Setup UDP agent + CBR traffic on n0 (Blue, class 1)
set udp0 [new Agent/UDP]
$udp0 set class_ 1
$ns attach-agent $n0 $udp0

set cbr0 [new Application/Traffic/CBR]
$cbr0 set packetSize_ 500
$cbr0 set interval_ 0.005
$cbr0 attach-agent $udp0

# Setup UDP agent + CBR traffic on n1 (Red, class 2)
set udp1 [new Agent/UDP]
$udp1 set class_ 2
$ns attach-agent $n1 $udp1

set cbr1 [new Application/Traffic/CBR]
$cbr1 set packetSize_ 500
$cbr1 set interval_ 0.005
$cbr1 attach-agent $udp1

# Setup Null sink on n3 and connect both sources
set null0 [new Agent/Null]
$ns attach-agent $n3 $null0

$ns connect $udp0 $null0
$ns connect $udp1 $null0

# Schedule events
$ns at 0.5 "$cbr0 start"
$ns at 1.0 "$cbr1 start"
$ns at 4.0 "$cbr1 stop"
$ns at 4.5 "$cbr0 stop"
$ns at 5.0 "finish"

# Run the simulation
$ns run
```

*(Alternatively, create the file directly without opening `nano` using `cat << 'EOF' > exp5_wired.tcl ... EOF`.)*

---

### Step 4: Run the Simulation
Run the script from inside `~/cn_lab/exp5`:
```bash
ns exp5_wired.tcl
```
1. This generates **`out.nam`** and **`out.tr`** in the current directory and automatically launches the **NAM** window.
2. Click the **Play (`▶`)** button in NAM to watch Blue packets from `n0` and Red packets from `n1` travel through `n2` to `n3`.
3. Inspect the text trace log in terminal:
   ```bash
   head -n 15 out.tr
   ```

---

## Conclusion
In this experiment, we successfully installed NS2 and NAM on Linux, wrote an OTcl script creating a 4-node wired topology with `DropTail`/`SFQ` links and two UDP/CBR flows, and visualized packet transmission and queueing in NAM.

## Outcome
Able to install NS2 on Linux, create wired network topologies using OTcl, attach UDP/CBR agents, and visualize simulation results in NAM.
