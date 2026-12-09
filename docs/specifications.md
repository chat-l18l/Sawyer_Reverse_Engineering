# Sawyer: Model & Hardware Specifications

**Status: Reported.** These specifications originate from the team's baseline overview of the original Rethink Robotics Sawyer. They have not yet been cross-verified against the specific hardware revisions inside our two laboratory units (see the [Research Register](research_register.md)).

| Property | Reported Specification |
| --- | --- |
| **Total Mass** | 19 kg (42 lb) |
| **Rated Payload** | 4 kg (8.8 lb) |
| **Degrees of Freedom (DOF)** | 7 revolute joints (`right_j0` through `right_j6`) |
| **Reach** | 1,000 mm (1 m) |
| **Actuation** | Series Elastic Actuators (SEAs) with Harmonic Drive gearing and optical encoders per joint |
| **Force / Torque Sensing** | Built-in high-resolution force/torque measurement in every joint (exact numerical resolution not specified in vendor summary; to be verified via bus captures) |
| **Repeatability** | Not listed ("N/A" in the baseline vendor overview) |
| **Internal Motion Bus** | EtherCAT connecting main controller compute unit to internal joint/peripheral controllers (`R3`) |
| **Vision / Cameras** | 1. **Head Camera:** Wide field-of-view camera integrated in the display head.<br>2. **Wrist Camera:** Integrated Cognex industrial camera in the wrist with built-in illumination for close-range precision tasks. |
| **End-Effector & Servos** | End-effector tool plate ("ClickSmart" / cuff I/O) supporting electric grippers, servos, pneumatic/digital I/O, and cuff interaction buttons |
| **User Interface Hardware** | Backlit head LCD screen, navigator buttons on arm/cuff, status light ring |
| **Enclosure** | Reported as sealed against dust and splashing water (unlike the earlier Baxter model); no formal IP rating stated in the summary |
| **Expected Mechanical Lifespan** | 30,000 operating hours (model design expectation, not an estimate of remaining life on our two lab units) |

## Historical Product Context

The baseline overview lists **Intera** as the proprietary control software stack (built around an internal ROS 1 architecture), which originally received vendor updates roughly every four months. The historical list price was **US$ 29,000**, marketed across North America, Europe, China, and Japan before Rethink Robotics ceased operations.
