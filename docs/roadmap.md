# Execution Roadmap & Immediate Tasks

Work order in this project is governed by **verifiable engineering evidence** rather than assumptions. The legacy Intera setup serves as our ground-truth reference throughout reverse engineering. Decoding a feedback signal offline proves read observability—it does **not** yet prove safe closed-loop control of that joint.

For the full graduation context, research questions, and AI-assisted reverse engineering methodology (`morluto/rea`), see the [Project Plan](project_plan.md).

## Phase Overview

| Phase | Core Work | Done When |
| --- | --- | --- |
| **1. Reference, Inventory & REA Setup** | Document the working Intera/ROS 1 baseline, assign Lab IDs, inventory per-joint/camera/servo hardware & archived SDKs, and configure the local REA MCP + Ghidra/Wireshark environment. | A second engineer/student can repeat the reference run, point out exact hardware/software versions, and run an initial REA query on archived artifacts. |
| **2. Bus, Telemetry & Binary Discovery** | Record startup (CoE/SDO), standstill, and bounded motions; correlate EtherCAT `.pcapng` traces with Intera telemetry and REA binary findings; identify camera and end-effector servo interfaces. | At least one feedback field is validated on an independent control run, then expanded across joints and peripherals. Unknown fields remain explicitly marked as unknown. |
| **3. Architecture & Read-Only HAL** | Model recovered legacy architecture (multi-view diagrams). Build an offline decoder followed by a live **read-only** Linux Hardware Abstraction Layer for joint states, torque feedback, and cameras. | Replaying the same capture yields identical joint states; missing or stale feedback raises explicit faults; live state and camera feeds can be read without Intera. |
| **4. Motion Controller & Actuation Strategy** | Decide based on verified findings (`O1`, `O3`, `O4`) between commanding existing drive firmware over EtherCAT vs. custom controller firmware. Document sampling, control loops, limits, and E-Stop behavior on a single-joint test setup first. | Startup, missing-feedback faults, communication loss, torque/velocity limits, and full rollback to reference state are proven before moving the arm under custom control. |
| **5. Full-Arm & Servo/Camera Integration** | Verify bounded actuation on one joint, then expand joint-by-joint across all 7 axes plus end-effector servos/grippers and head/wrist cameras. Compare commanded vs. measured motion against Intera. | A documented bounded multi-axis trajectory is repeatable; E-Stop, braking, and re-enabling behave deterministically; cameras and servos operate concurrently. |
| **6. Native ROS 2 API & Education** | Define the public ROS 2 contract (`ros2_control`, `/joint_states`, trajectory & gripper actions, camera topics, diagnostics). Deliver an offline student exercise and a live ROS 2 usage example. | A student can complete the offline exercise without hardware, and another engineer can execute the reference trajectory and read sensors via ROS 2 without knowing PDO byte offsets. |
| **7. REA Evaluation & Thesis Synthesis** | Consolidate empirical metrics on REA MCP strengths, failure modes, and acceleration vs. manual RE; finalize architectural diagrams and graduation/research deliverables. | All findings in the [Research Register](research_register.md) are backed by reproducible artifacts and the final REA benchmark report is complete. |

---

## Immediate Next Tasks Checklist

- [ ] Assign permanent Lab IDs (`SAWYER-01`, `SAWYER-02`) to both robots, pair their original encrypted system disks to those IDs, and inventory the archived Intera SDK files (**R4**, **R5**).
- [ ] Verify current Intera / ROS 1 versions, joint telemetry, camera feeds, and gripper/servo responses on each robot; record the procedure and reference log per unit (**R1**, **O5**, **O6**).
- [ ] Set up the local **REA MCP server** ([`morluto/rea`](https://github.com/morluto/rea)) alongside Ghidra and Wireshark/`tshark`, and perform an initial static triage of archived SDK binaries and Rethink GitHub repositories (**H3**, **O7**).
- [ ] Sketch the physical internal bus topology showing compute unit, EtherCAT chain, joint controller identifiers, cameras, end-effector I/O, and the passive tap point (**R2**, **R3**, **O6**).
- [ ] Verify packet visibility and clock timing at the tap point, then execute the two capture runs defined in the [Measurement Plan](measurement_plan.md) (**H1**, **H2**).
- [ ] Have a second team member apply the pre-registered field conversion to the independent control run and update the [Research Register](research_register.md).

**Implementation Phase Agreement:** All human and AI contributions follow [AGENTS.md](../AGENTS.md) (English-only policy, Conventional Commits, epistemic & REA guardrails, safety rules, and layered HAL architecture). Before merging Phase 3+ runtime code, language-specific linter and toolchain rules will be appended to Section 7 of [AGENTS.md](../AGENTS.md).
