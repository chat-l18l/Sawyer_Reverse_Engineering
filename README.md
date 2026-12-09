# AI-Assisted Reverse Engineering of the Sawyer Robots

We are reverse engineering and building a **native ROS 2 hardware control stack** for the **Rethink Robotics Sawyer** 7-axis collaborative robot arm—retaining its industrial mechanics, Series Elastic Actuators (SEAs), torque sensors, onboard cameras, and end-effector servo/gripper hardware while eliminating reliance on the defunct vendor's closed legacy software.

At the same time, this project investigates **how far modern AI-assisted reverse engineering tools—specifically AI agents integrated with classic reverse engineering tools via the [REA (Reverse Engineer Anything) MCP server](https://github.com/morluto/rea)—can go on a real, complex cyber-physical system**.

![The Rethink Robotics Sawyer robot arm in an industrial setup](docs/images/sawyer.jpg)

*Sawyer in an industrial setup. Photo: [HAHN Group via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Der_kollaborative_Roboter_Sawyer_von_Rethink_Robotics_beim_Einsatz_in_der_Industrie.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), resized.*

---

## Why This Project?

Rethink Robotics ceased operations years ago, leaving almost no official online documentation or vendor support. Our lab owns **two mechanically sound Sawyer robots** that still boot and were recently verified operating under their legacy **Intera / ROS 1** stack (as well as an experimental ROS 1–ROS 2 bridge). However, maintaining education and research on frozen legacy OS images and ROS 1 bridges is unsustainable.

This project pursues **two tightly coupled goals**:

1. **Researching AI-Assisted Reverse Engineering (Learn & Evaluate by Building):**
   Combine empirical fieldbus instrumentation (Wireshark/EtherCAT taps) with AI agents orchestrating Ghidra, binary analyzers, and packet decoders via the **REA MCP framework** ([`morluto/rea`](https://github.com/morluto/rea)). Every step is logged reproducibly to evaluate the concrete strengths, acceleration, and limitations of AI-assisted RE on real robotics hardware.
2. **Delivering Operational Native ROS 2 Robots for Education:**
   Expose the Sawyer's 7-DOF motion controllers, per-joint torque feedback, head & wrist cameras, and end-effector servos/grippers through a clean, modern **ROS 2 API** (`ros2_control` + standard ROS 2 interfaces) so students and researchers can program the robots without knowing internal EtherCAT byte offsets or depending on Intera / ROS 1.

---

## System & Reverse-Engineering Block Diagram

The diagram below illustrates both the **Sawyer hardware subsystems**, our **target native ROS 2 control architecture**, and how the **AI-assisted reverse engineering pipeline (REA + passive bus measurement)** informs the clean-room driver implementation.

```mermaid
flowchart TB
    subgraph ROS2App["ROS 2 User & Education Layer"]
        EDU["Student Labs, MoveIt 2 & User Nodes"]
        API["Native ROS 2 API (/joint_states, FollowJointTrajectory, Gripper & Camera Topics)"]
        EDU <--> API
    end

    subgraph TargetStack["New Linux Control & Hardware Abstraction Stack (Target)"]
        ROS2CTRL["ros2_control Hardware Interface & Peripheral Drivers"]
        ECMASTER["Real-Time EtherCAT Master & Safety Watchdog"]
        CAMDRV["Linux Camera & Vision Drivers (V4L2 / GigE / USB)"]
        API <--> ROS2CTRL
        ROS2CTRL <--> ECMASTER
        ROS2CTRL <--> CAMDRV
    end

    subgraph SawyerHW["Sawyer Physical Hardware (2x Lab Units)"]
        direction LR
        JOINTS["7x Joint Motion Controllers + SEAs (Harmonic Drives, Encoders, Torque Sensors)"]
        SERVOS["End-Effector ClickSmart I/O, Servos & Electric Gripper"]
        CAMS["Onboard Vision: Head Wide-FOV Camera + Wrist Cognex Camera & Light"]
        SAFETY["Hardware E-Stop, Brakes & Power Stage"]
    end

    subgraph REPipeline["AI-Assisted Reverse Engineering & Verification Pipeline"]
        direction TB
        INTERA["Legacy Intera / ROS 1 Reference Stack (Ground Truth)"]
        TAP["Passive Bus Tap (.pcapng) & Archived SDK / Binaries"]
        REA["REA MCP Server (morluto/rea) + Ghidra & Wireshark/tshark"]
        AI["AI Agent + Human Verification -> Research Register"]

        INTERA -. "Drives reference trajectories" .-> JOINTS
        TAP -. "Captures EtherCAT CoE/PDO & binaries" .-> REA
        REA <--> AI
    end

    ECMASTER <== "Internal EtherCAT Bus (CoE / SDO / Cyclic PDO)" ==> JOINTS
    ECMASTER <== "Fieldbus / Tool I/O" ==> SERVOS
    CAMDRV <== "Internal Video & Trigger Links" ==> CAMS
    SAFETY -. "Safe Torque Off / Brake Control" .-> JOINTS

    JOINTS -. "Passive tap during baseline runs" .-> TAP
    AI == "Verified protocol & architecture specs" ==> TargetStack
```

---

## Project Context, Team & Graduation Scope

| Role | Name / Affiliation |
| --- | --- |
| **Research Group** | Fontys ICT — **High Tech Embedded Software ([HTES](https://www.htesfontysict.nl/))** |
| **Project Type** | Graduation Project & Applied Engineering Research |
| **Supervisor** | **Martin Roa Villescas** (Engineer & Researcher, HTES) |
| **Technical Expert** | **Edwin van den Oetelaar** (Engineer & Researcher, HTES) |
| **Lector** | **Teade Punter** — Lector *High Tech Embedded Software* (data engineering, digital twins, AI for smart systems, robotics, and cyber-physical cybersecurity) & Leading Lector *Centre of Expertise AI for Society* (AI development and ELSA: ethical, legal, and societal aspects) |
| **Language Policy** | **English** — all documentation, experiments, schemas, and code are maintained in English for international students and researchers |

### Open Graduation & Research Directions
Students and contributors can tailor their formal research questions around four interconnected directions (detailed in the [Project Plan](docs/project_plan.md)):
- **Low-level motor & actuator control:** Reverse engineering motion-controller state machines (e.g., CiA 402 vs. custom CoE profiles), SEA torque readings, servo commands, and custom firmware feasibility.
- **Higher-level communication protocols:** Recovering cyclic EtherCAT PDO layouts, SDO startup sequences, and internal camera/gripper communication buses.
- **Architecture recovery & modelling:** Reconstructing the Sawyer's hardware/software architecture across multiple architectural views and diagrams.
- **Evaluating AI-assisted RE (`REA`):** Measuring the real-world capabilities, speedups, hallucination risks, and limitations of the REA MCP server on an embedded robotics system.

---

## Hardware Highlights & Scope Boundaries

<img src="docs/images/sawyer.webp" alt="The red Sawyer robot arm with a gripper and eyes on its head display" width="300">

Originally designed as a collaborative robot (*cobot*), Sawyer features **7 degrees of freedom**, a **1 m reach**, and a **4 kg payload** (see [Model Specifications](docs/specifications.md)):
- **Series Elastic Actuators (SEAs):** Every joint combines a Harmonic Drive, optical encoders, and an elastic element providing built-in force/torque sensing.
- **Cameras & End-Effector Servos:** Includes a wide-angle camera in the head, an industrial Cognex camera with integrated illumination in the wrist, a head display, and end-effector interfaces for servos and grippers.

**Scope & Safety Boundary:** Our work spans from physical sensors, cameras, servos, and motion controllers up to the native ROS 2 API. Reading raw joint torque feedback is *in scope*; high-level application behaviors (such as interpreting a human push to pause a task) and the legacy Intera 5 point-and-click behaviour-tree GUI are *out of initial scope*. Crucially, **cobot safety properties of the original vendor system are not automatically inherited by new drivers or firmware**—all live actuation follows strict industrial safety procedures.

---

## Current Baseline & First Milestone

- **Two Working Units:** Both Sawyer robots are mechanically healthy, boot cleanly, and have been observed running under ROS 1 / Intera. Establishing a logged, repeatable baseline trajectory per robot ID (`SAWYER-01`, `SAWYER-02`) is our immediate kickoff step.
- **Archived Assets:** We hold archived Intera SDK packages as well as the original encrypted system drives of both robots. Intera remains our **ground-truth measurement reference** while passively tapping internal buses.
- **First Technical Milestone:** Time-align a passive EtherCAT capture (`.pcapng`) against simultaneous Intera joint telemetry and validate at least **one decoded joint feedback field** on an independent second control run with documented unit, sign, and bounded error.

---

## Documentation Index

| If you want to know … | Start here |
| --- | --- |
| Full project context, graduation tracks, REA methodology, safety rules, and 20-week plan | [Project Plan](docs/project_plan.md) |
| What is reported, hypothesized, open, or verified—and what evidence is needed next | [Research Register](docs/research_register.md) |
| How to execute the first passive EtherCAT + Intera capture and validate candidate fields | [Measurement Plan: EtherCAT Alongside Intera](docs/measurement_plan.md) |
| Phase-by-phase exit criteria and the immediate action checklist | [Execution Roadmap & Immediate Tasks](docs/roadmap.md) |
| Hardware properties of the 7-DOF arm, SEAs, cameras, and servos | [Model & Hardware Specifications](docs/specifications.md) |
| Team & AI agent rules (English policy, Conventional Commits, safety, REA guardrails, architecture) | [AGENTS.md](AGENTS.md) |

**New to the project?** Start by reading the [Project Plan](docs/project_plan.md) and the [Research Register](docs/research_register.md). Our first student assignment can be executed completely offline: reconstruct a single joint's feedback signal from a recorded bus capture and validate your result against the Intera ground-truth log.

---

## External References

- **REA (Reverse Engineer Anything) MCP Server:** https://github.com/morluto/rea
- **Rethink Robotics Open-Source Repositories:** https://github.com/orgs/RethinkRobotics/repositories
- **Fontys ICT — High Tech Embedded Software (HTES):** https://www.htesfontysict.nl/
