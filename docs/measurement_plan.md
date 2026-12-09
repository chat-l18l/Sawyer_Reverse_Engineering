# First Measurement Plan: EtherCAT Alongside Intera

**Primary Research Question (`H2`):** Can we reconstruct the Intera-reported position (and subsequently velocity/torque) of a single joint offline from cyclic EtherCAT process data?

During this experiment, **Intera retains full control** of the robot. The capture is strictly passive and non-intrusive. Note that a field moving in lockstep with a joint trajectory could be either a **commanded setpoint** or **actual sensor feedback**—distinguishing the two requires deliberate test design.

---

## 1. Capture Procedure

1. **Record the Baseline State:**
   Assign a unique Run ID (e.g., `RUN-2026-001`). Record the robot Lab ID (`SAWYER-01` or `SAWYER-02`), Intera/ROS 1 software versions, joint names, active operating mode, and the exact Intera script/procedure driving the trajectory. Verify the physical E-Stop and ensure unobstructed workspace clearance.
2. **Verify the Passive Tap / Capture Point:**
   Run Wireshark/`tshark` on a capture interface that genuinely observes internal EtherCAT traffic (e.g., via a hardware Ethernet tap on the internal EtherCAT link or local capture on the master interface if accessible). Standard NICs can decode raw EtherCAT frames (`0x88A4`), whereas an unused external service port will not automatically mirror internal real-time bus traffic in both directions. Document the tap location, observed traffic directions, timestamp clock source, and packet-drop counters (`0` drops targeted).
3. **Capture Startup and Standstill:**
   Start packet capture **before** system/arm initialization so any mailbox/CoE SDO configuration (`H1`) is recorded alongside the transition into cyclic datagrams (`LRD`/`LWR`/`LRW`). Record missing phases or single-direction visibility explicitly rather than interpolating them afterward.
4. **Log a Distinct Reference Trajectory:**
   Record Intera ROS 1 telemetry timestamps, joint names, `position`, `velocity`, and reported `effort` (torque) with their exact units; log commanded setpoints separately whenever available. Command **one selected joint** through Intera to execute a small, bounded motion featuring:
   - An initial standstill window (for clock and zero-offset alignment);
   - Smooth motion in the positive direction;
   - A pause and direction reversal;
   - Return to standstill.
   Log all other (stationary) joints simultaneously as negative controls.
5. **Record an Independent Control Run:**
   Repeat the procedure on the **same joint** using a **different motion profile** (e.g., different amplitude, speed, and hold durations). Archive raw captures (`.pcapng`), Intera telemetry (`.bag` / `.csv`), and lab notes together under an immutable path or checksummed dataset folder.

---

## 2. From Raw Bytes to a Falsifiable Field Specification

### Discovery on Run 1 (Human + Optional REA Triage)
Use the first run to align clocks and identify candidate byte slices. AI agents connected to the **REA MCP server** (`morluto/rea`) may be used here to cross-reference observed EtherCAT slave addresses, datagram lengths, and SDO indices against archived SDK binaries—or to auto-scan `.pcapng` payloads for fields correlating with the target joint's motion.

Document the synchronization anchor, estimated clock offset, and residual timing uncertainty. For every candidate field, specify:
- EtherCAT datagram index & command (`LRD`, `LWR`, `LRW`);
- Slave / logical address, byte offset, and bit width;
- Direction relative to the master;
- Endianness, signedness, integer/float type;
- Scale factor, zero offset, physical unit, and mapped joint name;
- Exact frame number and telemetry sample index where a colleague can reproduce the comparison.

### Pre-Registered Validation on Run 2 (Control Run)
**Before** running the conversion against the independent control run (`Run 2`), freeze the conversion formula and maximum allowable error threshold. Justify that threshold based on reference encoder resolution and residual timestamp jitter during motion.

Apply the frozen conversion unchanged to `Run 2`:
- Report maximum absolute error and RMS error across standstill and both motion directions;
- Verify sign/direction consistency;
- Compare commanded setpoint vs. measured deflection (especially under gentle external load or acceleration) to determine whether the field represents **setpoint** or **feedback**. If setpoint and feedback cannot yet be separated, keep the field's exact role labeled as a *Hypothesis*.

---

## 3. Recording Results

Write a concise experiment report for each measurement session structured as:
1. **Question & Hypothesis Tested** (e.g., `H1`, `H2`, `O6`)
2. **Setup, Lab ID & Software Versions**
3. **Run IDs, Checksums & File Locations**
4. **Method (including any REA MCP tools/prompts used & evaluation notes)**
5. **Results & Maximum Deviations**
6. **Conclusion & Boundaries**
7. **Next Verification Test**

Finally, update the corresponding row(s) in the [Research Register](research_register.md). Even an incomplete or failed capture is a valid engineering result: record what was missing and what tap/setup change will make the next run conclusive.
