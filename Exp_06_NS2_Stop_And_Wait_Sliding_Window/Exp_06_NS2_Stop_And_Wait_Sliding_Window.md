# Experiment 6: Simulation of Sliding Window (and Stop-and-Wait) Protocol in NS2

## Aim
To simulate the **Sliding Window Protocol (Go-Back-N)** and **Stop-and-Wait** behavior between two nodes in **NS2** on Linux and observe packet transmission and acknowledgments in **NAM**.

---

## Requirements
- Linux OS (Ubuntu / Debian)
- `ns2` and `nam` (`sudo apt update && sudo apt install -y ns2 nam`)

---

## Brief Theory
- **Sliding Window Protocol:** Allows a sender to transmit multiple packets (**up to Window Size $W$**) without waiting for individual acknowledgments, keeping the link busy (pipelining).
  - In **Go-Back-N**, if a packet is lost or timed out, the sender retransmits from that packet onward.
- **Stop-and-Wait:** A special case of Sliding Window where **Window Size = `1`** (sender waits for an ACK after every single packet).
- In NS2, `Agent/TCP` implements sliding-window flow control using `$tcp set window_ <size>`.

---

## Step-by-Step Procedure

### Step 1: Create a Working Directory and Tcl File
Open a terminal and run:
```bash
mkdir -p ~/cn_lab/exp6
cd ~/cn_lab/exp6
nano exp6_sliding_window.tcl
```

### Step 2: Write the NS2 Script (`exp6_sliding_window.tcl`)
Paste the following code and save (`Ctrl + O`, `Enter`, `Ctrl + X`):

```tcl
# Create the simulator object
set ns [new Simulator]

# Open trace and NAM files
set tf [open out.tr w]
$ns trace-all $tf

set nf [open out.nam w]
$ns namtrace-all $nf

# Define finish procedure
proc finish {} {
    global ns tf nf
    $ns flush-trace
    close $tf
    close $nf
    exec nam out.nam &
    exit 0
}

# Create two nodes (Sender and Receiver)
set node1 [$ns node]
set node2 [$ns node]

$node1 label "Sender"
$node2 label "Receiver"

# Create a duplex link (1 Mb bandwidth, 10 ms delay, DropTail queue)
$ns duplex-link $node1 $node2 1Mb 10ms DropTail
$ns duplex-link-op $node1 $node2 orient right

# Sliding window parameters (change window_size to 1 for Stop-and-Wait)
set window_size 4
set packet_size 500

# Setup TCP agent with sliding window
set tcp [new Agent/TCP]
$tcp set window_ $window_size
$tcp set maxcwnd_ $window_size
$tcp set packetSize_ $packet_size
$ns attach-agent $node1 $tcp

# Setup TCPSink on receiver node
set sink [new Agent/TCPSink]
$ns attach-agent $node2 $sink
$ns connect $tcp $sink

# Attach FTP application over TCP
set ftp [new Application/FTP]
$ftp attach-agent $tcp

# Schedule simulation events
$ns at 0.5 "$ftp start"
$ns at 4.5 "$ftp stop"
$ns at 5.0 "finish"

# Run the simulation
$ns run
```

### Step 3: Run the Simulation
```bash
ns exp6_sliding_window.tcl
```
1. **NAM** opens automatically (`out.nam`).
2. Click **Play (`▶`)** and slow down the step size slider (top-right in NAM) to clearly see **4 packets** sent in a window followed by **ACKs** returning from `Receiver` to `Sender`.
3. **To test Stop-and-Wait:** Edit `set window_size 4` to `set window_size 1`, save, and re-run `ns exp6_sliding_window.tcl`—you will see only **1 packet** in flight at a time.

---

## Conclusion
In this experiment, we simulated the Sliding Window protocol (`window_ = 4`) and Stop-and-Wait (`window_ = 1`) in NS2 using TCP and FTP agents, and observed pipelined packet delivery and ACK feedback in NAM.

## Outcome
Able to simulate and observe Sliding Window and Stop-and-Wait flow-control behavior in NS2 using OTcl and NAM.
