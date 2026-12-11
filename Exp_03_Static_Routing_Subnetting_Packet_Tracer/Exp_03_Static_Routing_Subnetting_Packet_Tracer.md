# Experiment 3: Static Routing, IP Addressing & Subnetting Using Cisco Packet Tracer

## Aim
To build a 3-router, 3-switch, 6-PC network topology in **Cisco Packet Tracer** on Linux, configure IP addressing and subnet masks, configure **static routing** on all routers, and verify end-to-end connectivity.

---

## Requirements
- **Linux OS** with **Cisco Packet Tracer** installed

### Launch Packet Tracer on Linux
Open a terminal and run:
```bash
packettracer &
```

---

## Network Topology & IP Addressing Plan

> **Important Note:** Each router link must be in its **own separate subnet**. Using **2911 routers** gives 3 built-in GigabitEthernet ports (`Gi0/0`, `Gi0/1`, `Gi0/2`) so no extra hardware modules are needed.

```text
  LAN 1: 192.168.1.0/24           192.168.4.0/24            LAN 2: 192.168.2.0/24           192.168.5.0/24            LAN 3: 192.168.3.0/24

  [PC1] .10                                                 [PC3] .10                                                 [PC5] .10
     |                                                         |                                                         |
  [Switch S1]---(Gi0/0) [R1] (Gi0/1)=======(Gi0/0) [R2] (Gi0/1)=======(Gi0/0) [R3] (Gi0/1)---[Switch S3]
     |                  2911                        | (Gi0/2)                  2911              |
  [PC2] .11                                    [Switch S2]                                    [PC6] .11
                                                  /    \
                                           [PC3] .10  [PC4] .11
```

### Subnet & IP Address Table

| Subnet | Network Address | Subnet Mask | Purpose |
| :--- | :--- | :--- | :--- |
| **Subnet 1** | `192.168.1.0` | `255.255.255.0` | LAN 1 (`S1`, `PC1`, `PC2`, `R1 Gi0/0`) |
| **Subnet 2** | `192.168.2.0` | `255.255.255.0` | LAN 2 (`S2`, `PC3`, `PC4`, `R2 Gi0/2`) |
| **Subnet 3** | `192.168.3.0` | `255.255.255.0` | LAN 3 (`S3`, `PC5`, `PC6`, `R3 Gi0/1`) |
| **Link 1** | `192.168.4.0` | `255.255.255.0` | WAN Link (`R1 Gi0/1` ↔ `R2 Gi0/0`) |
| **Link 2** | `192.168.5.0` | `255.255.255.0` | WAN Link (`R2 Gi0/1` ↔ `R3 Gi0/0`) |

### Device IP Configuration
- **PC1:** `192.168.1.10` | Mask: `255.255.255.0` | Gateway: `192.168.1.1`
- **PC2:** `192.168.1.11` | Mask: `255.255.255.0` | Gateway: `192.168.1.1`
- **PC3:** `192.168.2.10` | Mask: `255.255.255.0` | Gateway: `192.168.2.1`
- **PC4:** `192.168.2.11` | Mask: `255.255.255.0` | Gateway: `192.168.2.1`
- **PC5:** `192.168.3.10` | Mask: `255.255.255.0` | Gateway: `192.168.3.1`
- **PC6:** `192.168.3.11` | Mask: `255.255.255.0` | Gateway: `192.168.3.1`

---

## Step-by-Step Procedure

### Step 1: Place and Connect Devices
1. Open Cisco Packet Tracer.
2. Drag **3 Routers (2911)** onto the workspace and rename them `R1`, `R2`, `R3`.
3. Drag **3 Switches (2960)** and rename them `S1`, `S2`, `S3`.
4. Drag **6 PCs** (`PC1` to `PC6`).
5. Connect using **Copper Straight-Through** cables:
   - `PC1 (Fa0)` ↔ `S1 (Fa0/1)` and `PC2 (Fa0)` ↔ `S1 (Fa0/2)`
   - `S1 (Fa0/24)` ↔ `R1 (Gi0/0)`
   - `PC3 (Fa0)` ↔ `S2 (Fa0/1)` and `PC4 (Fa0)` ↔ `S2 (Fa0/2)`
   - `S2 (Fa0/24)` ↔ `R2 (Gi0/2)`
   - `PC5 (Fa0)` ↔ `S3 (Fa0/1)` and `PC6 (Fa0)` ↔ `S3 (Fa0/2)`
   - `S3 (Fa0/24)` ↔ `R3 (Gi0/1)`
6. Connect routers using **Copper Cross-Over** cables:
   - `R1 (Gi0/1)` ↔ `R2 (Gi0/0)`
   - `R2 (Gi0/1)` ↔ `R3 (Gi0/0)`

---

### Step 2: Configure IP Addresses on All 6 PCs
Click each PC → **Desktop** tab → **IP Configuration** → select **Static** and enter its IP, Subnet Mask (`255.255.255.0`), and Default Gateway from the list above.

---

### Step 3: Configure Router `R1`
Click `R1` → **CLI** tab (type `no` if prompted for initial configuration dialog), then enter:

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R1

R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 192.168.4.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# ip route 192.168.2.0 255.255.255.0 192.168.4.2
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.4.2
R1(config)# ip route 192.168.5.0 255.255.255.0 192.168.4.2
R1(config)# end
R1# write memory
```

---

### Step 4: Configure Router `R2`
Click `R2` → **CLI** tab:

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R2

R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 192.168.4.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address 192.168.5.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface GigabitEthernet0/2
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.4.1
R2(config)# ip route 192.168.3.0 255.255.255.0 192.168.5.2
R2(config)# end
R2# write memory
```

---

### Step 5: Configure Router `R3`
Click `R3` → **CLI** tab:

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R3

R3(config)# interface GigabitEthernet0/0
R3(config-if)# ip address 192.168.5.2 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit

R3(config)# interface GigabitEthernet0/1
R3(config-if)# ip address 192.168.3.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit

R3(config)# ip route 192.168.1.0 255.255.255.0 192.168.5.1
R3(config)# ip route 192.168.2.0 255.255.255.0 192.168.5.1
R3(config)# ip route 192.168.4.0 255.255.255.0 192.168.5.1
R3(config)# end
R3# write memory
```

---

## Verification

1. **Check Routing Tables on Each Router (`R1`, `R2`, `R3`):**
   ```ios
   show ip route
   ```
   Confirm `C` (Connected) routes and `S` (Static) routes are listed.
2. **Ping Test from `PC1` (`192.168.1.10`) to `PC5` (`192.168.3.10`):**
   Click `PC1` → **Desktop → Command Prompt**:
   ```cmd
   ping 192.168.3.10
   ```
   *(The first packet may time out due to ARP; packets 2–4 will reply with `TTL=125`.)*
3. **Trace Route from `PC1` to `PC5`:**
   ```cmd
   tracert 192.168.3.10
   ```
   Shows hops: `192.168.1.1` → `192.168.4.2` → `192.168.5.2` → `192.168.3.10`.

---

## Conclusion
In this experiment, we built a 3-router network topology in Cisco Packet Tracer, assigned non-overlapping subnetted IP addresses and masks, configured static routes across `R1`, `R2`, and `R3`, and verified end-to-end connectivity across all subnets using `show ip route`, `ping`, and `tracert`.

## Outcome
Able to design IP addressing schemes with proper subnetting/masking, configure static routing on routers in Cisco Packet Tracer, and verify multi-hop network connectivity.
