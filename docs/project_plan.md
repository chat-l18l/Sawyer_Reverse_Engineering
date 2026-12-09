# Project Plan: AI-Assisted Reverse Engineering of the Sawyer Robots

| Field | Details |
| --- | --- |
| **Project Title** | AI-Assisted Reverse Engineering of the Sawyer Collaborative Robots |
| **Project Type** | Graduation Project & Applied Research Project |
| **Institution** | Fontys ICT — Research Group High Tech Embedded Software ([HTES](https://www.htesfontysict.nl/)) |
| **Supervisor** | Martin Roa Villescas |
| **Technical Expert** | Edwin van den Oetelaar |
| **Research Group Lector** | Teade Punter (Lector *High Tech Embedded Software* & Leading Lector *Centre of Expertise AI for Society*) |
| **Documentation Language** | English (all project deliverables, logs, code comments, and reports) |

---

## 1. Context & Motivation

Our laboratory owns **two Rethink Robotics Sawyer robots**—7-degree-of-freedom (7-DOF) collaborative robot arms equipped with Series Elastic Actuators (SEAs), per-joint torque sensing, onboard cameras (head and wrist), end-effector servo/gripper interfaces, and an integrated head display.

Mechanically and electrically, both robots are in good condition and were recently verified to boot and operate using their legacy software stack (Intera / ROS 1, as well as an experimental ROS 1–ROS 2 bridge). However, because **Rethink Robotics ceased operations years ago**, official vendor support has disappeared and much of the original technical documentation is no longer available online. Relying indefinitely on a closed, aging ROS 1 / Ubuntu legacy stack—or fragile ROS 1–ROS 2 bridges—severely limits maintainability, security, and integration into modern robotics curricula.

Regaining direct, low-level control over the Sawyer hardware and exposing a **clean, native ROS 2 API** will bring both robots back into active service for robotics education and research at Fontys ICT.

At the same time, a new class of software engineering tools is emerging: **AI-assisted reverse engineering frameworks** that connect Large Language Model (LLM) agents to classic reverse engineering utilities via the Model Context Protocol (MCP), such as the **REA (Reverse Engineer Anything) MCP server** ([`morluto/rea`](https://github.com/morluto/rea)). While AI agents show promise on isolated software binaries, **it remains an open research question how far AI-assisted reverse engineering can get on a real, complex cyber-physical system** combining encrypted storage, archived SDK binaries, real-time fieldbuses (EtherCAT), custom motion controllers, cameras, and servos.

---

## 2. Project Goals & Scope

### 2.1 Dual Objectives

1. **Research & Methodological Goal (Learn by Building & Evaluating):**
   Investigate and systematically evaluate how effectively AI-assisted reverse engineering (specifically AI agents paired with the REA MCP server and classic RE/measurement tools) can recover the architecture, protocols, and low-level actuation/sensor interfaces of the Sawyer robot—documenting every step so colleagues and future students can reproduce the findings.
2. **Engineering Goal (Operational Native ROS 2 Control Stack):**
   Build a modern, maintainable hardware abstraction layer (and, where needed/feasible, custom motion-controller firmware or direct fieldbus master drivers) that exposes the Sawyer's joints, torque sensors, servos/grippers, and cameras through a **native ROS 2 API** (e.g., `ros2_control` and standard ROS 2 sensor/trajectory interfaces), independent of legacy Intera or a ROS 1 bridge.

### 2.2 System Scope

| Layer / Subsystem | In Scope | Out of Initial Scope |
| --- | --- | --- |
| **7-DOF Arm & Motion Control** | Internal EtherCAT bus, CANopen over EtherCAT (CoE) SDO/PDO discovery, joint encoders, SEA torque/force feedback, brakes, bounded position/velocity/torque control, custom controller firmware feasibility. | Certifying human-robot collaborative safety (ISO 10218 / ISO/TS 15066). Legacy cobot safety properties are **not** automatically inherited by new control software. |
| **Peripherals, Cameras & Servos** | Discovery and ROS 2 integration of the head wide-FOV camera, wrist camera (Cognex + lighting), end-effector click-smart / servo / gripper I/O, and basic head/button status interfaces. | Rebuilding proprietary Cognex industrial machine-vision pipelines beyond standard image streaming and camera control. |
| **Software & ROS 2 Stack** | Offline packet/binary decoders, read-only state publishers, real-time hardware interface (`ros2_control`), MoveIt 2 / trajectory execution compatibility, offline student simulation/replay exercises. | Recreating the legacy Intera 5 point-and-click GUI, behaviour-tree authoring suite, or high-level "push-to-interrupt" application logic. |
| **Artifacts & Baseline Assets** | Two physical Sawyer robots (Lab IDs assigned in baseline phase), passive bus captures (`.pcapng`), archived Intera SDK binaries/libraries, and original encrypted system drives (non-destructive inspection only). | Destructive hardware modifications on the primary reference robot before a verified rollback/recovery path exists. |

---

## 3. Research Directions & Candidate Research Questions

Because this initiative accommodates graduation projects and international project participants, students formalize their specific focus, research questions, and scope within four complementary tracks:

### Track A — Low-Level Motor, Servo & Actuator Control
- *Main Question:* How are joint setpoints, operating modes, SEA torque readings, and end-effector servo commands encoded and controlled at the motion-controller and fieldbus level?
- *Sub-questions:*
  - Do the Rethink motion controllers implement standard CiA 402 state machines over CoE, a partial subset, or a proprietary register profile?
  - Which control loops (current, velocity, position, SEA damping) execute locally on the joint controllers versus centrally on the master PC, and what hardware watchdogs/limits remain active without Intera?
  - Can custom open-source firmware be deployed safely on a standalone joint controller with full rollback capability?

### Track B — Higher-Level Communication Protocols & Peripherals
- *Main Question:* What internal network topologies and communication protocols connect the main compute unit to the 7 joint drives, head/wrist cameras, and end-effector I/O, and how can they be driven natively from Linux / ROS 2?
- *Sub-questions:*
  - What is the exact cyclic process data (PDO) layout, cycle timing, endianness, scaling, and unit mapping across all 7 joints?
  - How are the head camera, wrist Cognex camera (including illumination trigger), and gripper/servo buses enumerated, configured, and streamed?

### Track C — Software & Hardware Architecture Recovery
- *Main Question:* How is the original Sawyer control system structured across hardware buses, kernel/userspace drivers, archived SDK components, and real-time loops, and how should the replacement ROS 2 architecture be modelled?
- *Sub-questions:*
  - Which architectural views (e.g., C4 model, Kruchten 4+1, hardware topology, protocol state machines, real-time dataflow diagrams) best capture both the recovered legacy architecture and the clean-room ROS 2 stack?

### Track D — Evaluating AI-Assisted Reverse Engineering (REA Framework)
- *Main Question:* What are the concrete strengths, acceleration factors, failure modes, and limitations of AI-assisted reverse engineering (using the REA MCP server alongside classic tools) on a real cyber-physical robotics target?
- *Sub-questions:*
  - Which tasks benefit most from REA + LLM agents (e.g., archived SDK binary decompilation via Ghidra, symbol/protocol structure recovery, automated `.pcapng` hypothesis generation) versus tasks requiring manual hardware instrumentation?
  - How frequently do AI agents produce plausible-sounding but incorrect protocol/register hypotheses ("hallucinations"), and what verification guardrails prevent unsafe actuation?

---

## 4. Methodology: AI-Assisted Reverse Engineering & REA Integration

A core pillar of this project is pairing **empirical hardware measurement** with **AI-assisted static and dynamic analysis**.

```mermaid
flowchart LR
    subgraph Targets["Target Artifacts & Live Baseline"]
        SDK["Archived SDK & Binaries"]
        REPOS["Open Rethink GitHub Repos"]
        PCAP["EtherCAT & USB/IP Captures (.pcapng)"]
        TELEM["Intera / ROS 1 Ground-Truth Logs"]
    end

    subgraph Tooling["Classic RE & Analysis Backend"]
        GHIDRA["Ghidra / Radare2 / ELF Tools"]
        TSHARK["Wireshark / tshark / Scapy"]
        DIFF["Time-Series Correlation Scripts"]
    end

    subgraph AILayer["AI Agent + MCP Orchestration"]
        REA["REA MCP Server (morluto/rea)"]
        AGENT["AI Coding & RE Agent"]
    end

    subgraph Output["Verified Clean-Room Outputs"]
        REG["Research Register (Evidence-Backed)"]
        ARCH["Recovered Architecture Diagrams"]
        ROS2["Native ROS 2 Hardware Driver & API"]
    end

    SDK --> GHIDRA
    REPOS --> AGENT
    PCAP --> TSHARK
    TELEM --> DIFF
    PCAP --> DIFF

    GHIDRA <--> REA
    TSHARK <--> REA
    REA <--> AGENT
    DIFF <--> AGENT

    AGENT --> REG
    REG --> ARCH
    REG --> ROS2
```

### 4.1 Role of the REA (`Reverse Engineer Anything`) Framework
1. **Local, Privacy-Preserving Orchestration:** The [REA MCP server](https://github.com/morluto/rea) exposes local reverse engineering tools (such as Ghidra headless decompilation, ELF symbol/string extractors, and `.pcap` packet inspection utilities) directly to AI agents via MCP without uploading proprietary binaries to external third-party analysis services.
2. **Static Binary & SDK Triage:** Where vendor documentation is missing, REA enables agents to inspect archived SDK shared libraries/binaries and legacy Rethink open-source repositories ([`RethinkRobotics`](https://github.com/orgs/RethinkRobotics/repositories)) to locate EtherCAT master initialization routines, SDO configuration sequences, PDO struct layouts, and camera/gripper driver calls.
3. **Trace-to-Telemetry Correlation:** Agents assist in writing and iterating over parsers that align passive Wireshark `.pcapng` captures with simultaneous Intera ROS 1 joint-state telemetry (`position`, `velocity`, `effort`).
4. **Structured REA Evaluation Protocol:** Every time REA is used for a reverse engineering task, participants log a brief evaluation entry recording:
   - *Task & input artifact* (e.g., ELF binary, `.pcapng` startup trace);
   - *Tools invoked via REA* and human prompting effort;
   - *Accuracy of hypotheses* when tested against live hardware measurements (True Positive, False Positive / Hallucination, Missed Detail);
   - *Time saved or lost* compared to manual analysis.

### 4.2 Epistemic Rigor & Anti-Hallucination Guardrails
AI agents can infer likely struct layouts rapidly, but **an unverified AI hypothesis must never directly drive a physical actuator**. All knowledge in this project follows the strict status lifecycle tracked in the [Research Register](research_register.md):
- **Reported** → Preliminary observation from prior lab notes or literature.
- **Hypothesis** → Concrete, falsifiable prediction (from human analysis or REA agent output).
- **Open** → Known unknown with no preferred answer yet.
- **Verified** → Confirmed by a traceable artifact or an independent, repeatable control measurement with bounded error (per the [Measurement Plan](measurement_plan.md)).

---

## 5. Phased Execution Plan & Milestones

Progression across phases is **evidence-gated** rather than purely calendar-driven. Below is the structured roadmap (with indicative 20-week graduation timeline mapping):

| Phase | Indicative Weeks | Focus & Activities | Definition of Done (Exit Criteria) |
| --- | --- | --- | --- |
| **Phase 1: Baseline, Inventory & REA Setup** | Weeks 1–3 | Assign fixed Lab IDs (`SAWYER-01`, `SAWYER-02`); pair original encrypted disks; catalogue archived SDKs & Rethink GitHub repos; verify Intera/ROS 1 baseline run on each robot; map physical internal topology (EtherCAT, cameras, end-effector buses); set up local REA MCP server + Ghidra/Wireshark environment. | A second team member can reproduce the Intera reference trajectory on the designated robot; internal bus tap points are documented; REA MCP successfully queries a test binary and `.pcapng` trace. |
| **Phase 2: Bus, Protocol & Binary Discovery** | Weeks 4–7 | Capture startup (CoE/SDO), standstill, and single-joint reference motions via passive tap alongside Intera telemetry (see [Measurement Plan](measurement_plan.md)). Use REA on archived binaries/traces to accelerate PDO/SDO, camera, and servo interface identification. | At least one joint feedback field is verified on an independent control run within pre-registered error bounds, then extended to all 7 joints (positions, velocities, SEA torques) plus camera/servo bus identification. Unknown fields are explicitly marked. |
| **Phase 3: Architecture Recovery & Read-Only HAL** | Weeks 8–10 | Document the recovered legacy system architecture using multi-view diagrams (C4, protocol state machines, bus timing). Implement an offline decoder and a live **read-only** Linux Hardware Abstraction Layer (HAL) for joint states, cameras, and end-effector sensors. | Identical captures produce deterministic joint states; stale or missing packets trigger explicit fault flags; camera frames and joint states can be read passively/natively on Linux without Intera control. |
| **Phase 4: Actuation & Motion Controller Strategy** | Weeks 11–14 | Determine command authority: drive existing motion controllers directly via recovered EtherCAT/CoE state machines **or** develop custom controller firmware (depending on findings for Open Questions `O1`, `O3`, `O4`). Test startup, watchdogs, fault handling, and rollback on a single-joint test setup or hardware-limited single joint first. | Safe enable/disable, communication-loss stop, torque/velocity limits, and rollback to the working reference configuration are proven before multi-axis motion. |
| **Phase 5: Full-Arm & Peripheral Integration** | Weeks 15–17 | Expand bounded actuation joint-by-joint across the 7-DOF arm. Integrate end-effector servo/gripper commands and head/wrist camera drivers into the unified Linux runtime. Compare commanded vs. measured trajectories against the Intera baseline. | Repeatable, bounded multi-axis trajectory execution; verified emergency-stop, brake, and re-enable behavior; operational camera streams and servo/gripper actuation. |
| **Phase 6: Native ROS 2 API & Educational Package** | Weeks 18–19 | Expose the HAL through a clean **ROS 2 API** (`ros2_control` hardware interface, `/joint_states`, `FollowJointTrajectory`, gripper action server, standard `sensor_msgs/Image` camera topics). Create an offline replay exercise and a live lab guide for students. | A student can run the offline exercise without hardware, and an external engineer/student can command a bounded trajectory and read cameras/servos via ROS 2 with zero knowledge of EtherCAT PDO offsets. |
| **Phase 7: REA Evaluation & Final Reporting** | Week 20 | Synthesize quantitative and qualitative findings on REA MCP effectiveness; finalize architectural documentation, reproducible repository artifacts, and graduation thesis/defense. | Complete English documentation set, updated Research Register, benchmark report on AI-assisted RE vs. classic RE, and reproducible ROS 2 codebase. |

---

## 6. Safety, Legal & Engineering Guardrails

1. **Two-Robot Strategy (Reference vs. Development):**
   Keep one Sawyer intact in its verified baseline configuration as the **golden reference** whenever testing active bus commands or hardware changes on the other unit, and ensure every change has a documented rollback path.
2. **Physical Safety During Actuation Tests:**
   - Because legacy Rethink collaborative safety certifications **do not apply** to new drivers or firmware, treat the robot as an **industrial manipulator** during active tests.
   - Always verify a hardware Emergency Stop (E-Stop / Safe Torque Off) within immediate reach, clear the 1 m workspace envelope, enforce strict software velocity/position/current limits, and test single-joint bounded motions before multi-joint trajectories.
3. **Clean-Room & Artifact Handling:**
   - Do not modify or risk corrupting the original encrypted system disks; always work from verified sector images or passive external bus taps if disk inspection is performed.
   - Document recovered protocol specifications (offsets, state transitions, data types) in neutral engineering specification documents ([Research Register](research_register.md)), and write all new ROS 2 / HAL code cleanly from those verified specifications.
4. **Code & Agent Standards:**
   Before committing implementation code (Phase 3+), the team establishes shared coding, testing, and AI-agent rules in the repository so all contributors—human and AI—follow consistent real-time safety and style conventions.

---

## 7. Key Deliverables

1. **Recovered Architecture & Protocol Specification:** Multi-view architectural diagrams (hardware topology, EtherCAT/CoE object & PDO maps, state machines, peripheral/camera interfaces) backed by the [Research Register](research_register.md).
2. **Measurement & Capture Archive:** Reproducible `.pcapng` traces, synchronized Intera ground-truth telemetry logs, and automated offline validation scripts following the [Measurement Plan](measurement_plan.md).
3. **Native ROS 2 Sawyer Stack:** Open, documented Linux Hardware Abstraction Layer and `ros2_control` / ROS 2 peripheral drivers for the 7-DOF arm, torque sensors, servos/grippers, and onboard cameras.
4. **Educational Lab Module:** At least one offline trace-decoding assignment and one ROS 2 robot control tutorial ready for Fontys ICT courses.
5. **AI-Assisted RE Evaluation Report:** Empirical assessment of the REA MCP server (`morluto/rea`) and AI agent workflows on an embedded robotics target.

---

## 8. References

- **REA (Reverse Engineer Anything) MCP Server:** https://github.com/morluto/rea
- **Rethink Robotics Open-Source Repositories (Archive):** https://github.com/orgs/RethinkRobotics/repositories
- **Fontys ICT — Research Group High Tech Embedded Software (HTES):** https://www.htesfontysict.nl/
- **Project Internal Documentation:**
  - [Model Specifications](specifications.md)
  - [Research Register](research_register.md)
  - [Measurement Plan: EtherCAT Alongside Intera](measurement_plan.md)
