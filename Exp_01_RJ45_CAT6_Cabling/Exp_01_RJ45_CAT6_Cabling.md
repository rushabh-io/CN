# Experiment 1: Study of RJ45 and CAT6 Cabling and Connection Using a Crimping Tool

## Aim
To study **RJ45 connectors** and **CAT6 UTP cable**, prepare an Ethernet patch cable (T568B straight-through) using a **crimping tool**, and verify the connection using a **LAN cable tester** and **Linux**.

---

## Requirements
- **CAT6 UTP Cable** (1–2 meters)
- **RJ45 (8P8C) Connectors** (2 pieces)
- **RJ45 Crimping Tool** (with cutter & stripper)
- **LAN Cable Tester**
- **Two Linux PCs** (or 1 Linux PC + Switch/Router) to test the cable live

---

## Brief Theory
- **CAT6 Cable:** Contains **4 twisted pairs (8 copper wires)** separated by a plastic cross-spline to reduce crosstalk. Supports **1 Gbps** (up to 100 m) and **10 Gbps** (up to 55 m).
- **RJ45 (8P8C):** An 8-position, 8-contact modular plug. Hold the plug with the **clip facing away/down** and **gold pins facing you**: read **Pin 1 to Pin 8 from left to right**.
- **Cable Types:**
  - **Straight-Through (T568B ↔ T568B):** Connects unlike devices (PC ↔ Switch, Switch ↔ Router).
  - **Crossover (T568A ↔ T568B):** Connects like devices (PC ↔ PC, Switch ↔ Switch).

### T568B Pinout Standard (Most Common)
| Pin | Wire Color | Function (100 Mbps) |
| :-: | :--- | :--- |
| **1** | White / Orange | `TX+` |
| **2** | Orange | `TX-` |
| **3** | White / Green | `RX+` |
| **4** | Blue | Unused (used in 1 Gbps) |
| **5** | White / Blue | Unused (used in 1 Gbps) |
| **6** | Green | `RX-` |
| **7** | White / Brown | Unused (used in 1 Gbps) |
| **8** | Brown | Unused (used in 1 Gbps) |

*(For **T568A**, swap Green and Orange pairs: `W/G, G, W/O, B, W/B, O, W/Br, Br`.)*

---

## Step-by-Step Procedure

### Step 1: Cut the Cable
Use the cutter blade on the crimping tool to cut a clean length of CAT6 cable.

### Step 2: Strip the Outer Jacket
1. Insert the cable into the stripping notch about **1 to 1.5 inches (2.5 cm)** from the end.
2. Rotate lightly once to score the outer PVC jacket (do **not** cut the inner wire insulation) and pull off the jacket.
3. Cut the inner plastic cross-spline flush with the outer jacket.

### Step 3: Untwist and Arrange Wires (T568B)
Untwist the pairs only slightly and arrange them flat from **left to right** in T568B order:
`White/Orange → Orange → White/Green → Blue → White/Blue → Green → White/Brown → Brown`

### Step 4: Trim Wires Evenly
Hold the aligned wires firmly and cut them straight across so about **0.5 inches (1.2 cm)** of wire extends beyond the outer jacket.

### Step 5: Insert into RJ45 Connector
1. Hold the RJ45 plug with the **clip facing down** and **gold contacts facing up**.
2. Push all 8 wires cleanly into the 8 slots until every wire tip reaches the front end of the plug.
3. Make sure the **outer jacket goes inside the plug** so the strain-relief tab clamps onto it.
4. Double-check the color order from Pin 1 (left) to Pin 8 (right).

### Step 6: Crimp the Connector
Place the RJ45 plug into the **8P8C** slot of the crimping tool and squeeze the handles firmly until it clicks/bottoms out.

### Step 7: Repeat for the Other End
Repeat **Steps 2–6** on the second end using the same **T568B** order (for a Straight-Through cable).

---

## Testing & Verification

### 1. Hardware Test (LAN Cable Tester)
1. Plug End 1 into the **Master** unit and End 2 into the **Remote** unit.
2. Turn ON the tester.
3. **Pass Condition (Straight-Through):** LEDs `1` through `8` blink in exact order (`1-1, 2-2, ..., 8-8`).
4. If any LED stays off (**open**) or lights out of order (**miswired**), cut the plug and re-crimp.

### 2. Live Verification on Linux
Connect the crimped cable between your Linux PC and a Switch/Router (or another PC) and run:

```bash
# 1. Find your wired Ethernet interface name (e.g., enp0s3 or eth0)
ip -br link show

# 2. Check physical link status (replace enp0s3 with your interface name)
sudo apt install -y ethtool
sudo ethtool enp0s3 | grep -E "Speed|Duplex|Link detected"
```
**Expected Output:**
```text
Speed: 1000Mb/s
Duplex: Full
Link detected: yes
```

*(Optional 2-PC direct test)*: Assign temporary IPs and ping:
```bash
# On PC 1:
sudo ip addr add 192.168.50.1/24 dev enp0s3

# On PC 2:
sudo ip addr add 192.168.50.2/24 dev enp0s3

# From PC 1:
ping -c 4 192.168.50.2
```

---

## Conclusion
In this experiment, we studied the structure of CAT6 UTP cable and RJ45 connectors, terminated a working Ethernet patch cable using the T568B standard and a crimping tool, and verified physical continuity using both a LAN cable tester and Linux networking tools.

## Outcome
Able to prepare straight-through and crossover CAT6 Ethernet cables using an RJ45 crimping tool and verify physical Layer-1 connectivity on Linux.
