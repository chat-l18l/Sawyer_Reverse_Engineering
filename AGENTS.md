# AGENTS.md — Team & AI Agent Working Rules

This file defines how human contributors (researchers, engineers, graduating students) and AI agents (coding agents, reverse-engineering agents using the **REA MCP server**, etc.) collaborate in the **Sawyer Reverse Engineering** repository.

Every agent and contributor **MUST** read and follow these rules before creating or modifying documentation, capture analyses, drivers, firmware, or ROS 2 packages.

---

## 1. Language & Documentation Policy (Established)

1. **English-Only Repository Artifacts:** All repository files—markdown documentation, architectural diagrams, measurement logs, code identifiers, comments, tests, PR descriptions, and Git commit messages—**MUST be written in English** so all international project participants can collaborate seamlessly.
   *(Note: In interactive chat, an AI agent may reply in the user's spoken prompt language if helpful, while keeping every committed file and commit message strictly in English.)*
2. **Mermaid Diagrams:** Prefer standard GitHub-compatible Mermaid diagrams (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `classDiagram`) for architecture, topology, and state machines. Always wrap node labels containing parentheses, slashes, or colons in double quotes (`id["Label (Detail)"]`).
3. **Sync With the Research Register:** Whenever an experiment, binary analysis, or code milestone confirms, refutes, or adds a technical finding, update [`docs/research_register.md`](docs/research_register.md) in the same workflow.

---

## 2. Git & Conventional Commits Workflow (Established)

1. **Conventional Commits Format:** All commit messages MUST follow the [Conventional Commits](https://www.conventionalcommits.org/) specification in English:
   ```text
   <type>(<optional-scope>): <imperative summary under 72 chars>

   <optional body explaining motivation, key changes, and verified IDs (e.g. R3, H2, O6)>
   ```
   **Allowed types:**
   - `feat`: New decoders, HAL components, EtherCAT/camera/servo drivers, ROS 2 nodes, or offline student exercises.
   - `fix`: Bug fixes in parsers, unit conversions, timing logic, or driver fault handling.
   - `docs`: Project plan, README, research register, measurement reports, architecture diagrams, or `AGENTS.md` updates.
   - `test`: Offline `.pcapng` replay tests, validation scripts, or control-run verification harnesses.
   - `refactor`: Structural code improvements that do not alter external behavior or verified math.
   - `chore` / `build` / `ci`: Build configuration (`CMakeLists.txt`, `package.xml`, `pyproject.toml`), linters, agent configs, or CI pipelines.
2. **Keep Binary Blobs & Sensitive Artifacts Out of Git:**
   - **Never** commit large raw packet captures (`.pcapng`), ROS bags, encrypted disk images, or proprietary archived vendor binaries directly to Git.
   - Store heavy/archived raw datasets in the designated Fontys HTES lab archive, and commit only concise measurement reports, Run IDs, file paths, and SHA-256 checksums to Git.
   - **Never** commit credentials, API keys, SSH keys, or personal machine paths/configs.
3. **Preserve Clean Diffs:** Do not mix unrelated reformatting or file-permission noise (`chmod`) with functional or documentation changes. Use UTF-8 and Unix (`LF`) line endings.

---

## 3. Epistemic Rigor & Reverse-Engineering Rules (Established)

1. **Four Epistemic Statuses Only:** Never state an unverified hypothesis or AI inference as an established fact. Every claim about Sawyer hardware or protocols must align with [`docs/research_register.md`](docs/research_register.md):
   - **Reported:** Observed in preliminary notes or literature, awaiting traceable repository evidence.
   - **Hypothesis:** A concrete, falsifiable prediction (from human analysis or REA agent output).
   - **Open:** Known unknown with no preferred answer yet.
   - **Verified:** Proven by a traceable artifact or an independent, repeatable measurement with documented hardware/software revision and error bounds.
2. **Pre-Registered Control-Run Validation:** Per [`docs/measurement_plan.md`](docs/measurement_plan.md), any candidate bus field (offset, bit width, endianness, signedness, scale, zero offset, unit) discovered on `Run 1` **MUST** have its conversion formula and allowable error threshold frozen *before* being evaluated unchanged on an independent `Run 2`.
3. **Separate Setpoints, Feedback, and Sensor Locations:**
   - Do not assume a value moving with a joint is sensor feedback—it may be a commanded setpoint.
   - Account for **Series Elastic Actuators (SEAs)**: motor-side encoder angles and output link angles differ under load (encoding joint torque).
   - Always tie hardware observations to a specific robot Lab ID (`SAWYER-01` or `SAWYER-02`) and PCB/software revision.
4. **Baxter Is Comparison Material Only:** Public Rethink Baxter documentation/repositories may inspire hypotheses, but Baxter register layouts or protocols must **never** be copied or assumed valid for Sawyer without verification.

---

## 4. AI-Assisted Reverse Engineering & REA MCP Rules (Established & Added)

1. **AI Output Is a Hypothesis, Never Direct Actuation Authority:**
   Findings produced via AI agents and the **REA (Reverse Engineer Anything) MCP server** ([`morluto/rea`](https://github.com/morluto/rea))—such as decompiled Ghidra struct layouts, inferred SDO/PDO offsets, or automated `.pcapng` correlations—automatically enter the project as **Hypotheses**, never as `Verified` facts, and must **never** directly drive physical actuators without empirical validation.
2. **Local & Clean-Room Execution:**
   - Run binary/trace inspection locally through REA MCP + local tools (Ghidra, Radare2, Wireshark/`tshark`).
   - Follow clean-room engineering: extract factual interface specifications (byte layouts, state transitions, timing, physical units) into markdown specifications first, and write original open-source HAL / ROS 2 code from those verified specifications rather than copying decompiled vendor source.
3. **Mandatory REA Evaluation Logging (Track D):**
   When using REA MCP for a non-trivial reverse-engineering task, log a short note in the corresponding experiment report recording:
   - Target artifact & question addressed;
   - REA / MCP tools used;
   - Outcome accuracy against live measurements (*True Positive*, *False Positive / Hallucination*, or *Missed Detail*).

---

## 5. Physical Safety & Hardware Protection Rules (Established & Added)

1. **No Inherited Cobot Safety:** Original Rethink Robotics collaborative safety properties and certifications **do not apply** to custom fieldbus masters, firmware, or ROS 2 drivers. Treat the Sawyer arm as an **industrial robot manipulator** during all active tests.
2. **Two-Robot Golden-Reference Strategy:**
   - Maintain one Sawyer in its unmodified, verified Intera/ROS 1 baseline state as the **golden reference** whenever testing active bus commands or hardware/firmware changes on the second unit.
   - Never flash custom controller firmware or alter persistent drive parameters without a tested backup and rollback path (`O4`).
3. **Non-Destructive Disk & Tap Policy:** Never mount or modify the original encrypted Sawyer system drives read-write. Perform bus observation passively until Phase 4 exit criteria are met.
4. **Evidence-Gated Progression to Motion:**
   Code and experiments must progress strictly in order:
   `Offline Trace Decoder` → `Live Read-Only Linux HAL` → `Single-Joint Bounded Test Bench / Axis` → `Multi-Axis Bounded Control` → `Public ROS 2 API`.
   Live actuation requires an active hardware E-Stop within immediate reach, a cleared 1 m workspace envelope, active communication-loss watchdogs, and hard software position/velocity/torque limits.

---

## 6. Software Architecture & Coding Rules (Added for Implementation Phases)

1. **Strict Layer Decoupling:**
   - **Layer 1 — Protocol / Bus Framing:** Pure parsing and serialization of EtherCAT CoE/PDO frames and camera/servo transport payloads (zero ROS dependencies; 100% testable offline against `.pcapng` fixtures).
   - **Layer 2 — Hardware Abstraction Layer (HAL):** Converts verified raw fields into strict **SI units** (`rad`, `rad/s`, `N·m`, `s`), tracks packet freshness/working counters, and enforces safety limits.
   - **Layer 3 — ROS 2 Integration:** Thin `ros2_control` `SystemInterface` and standard ROS 2 camera/gripper nodes exposing clean interfaces without leaking raw PDO byte offsets to end users.
2. **Fail-Safe & Explicit Validity Semantics:**
   - Never silently swallow dropped frames, stale timestamps, working-counter errors, or NaN/out-of-range sensor values.
   - Every decoded state struct must carry a monotonic timestamp and explicit validity/fault flags. On communication timeout or invalid feedback, command outputs must transition immediately to a safe disabled/braked state.
3. **Offline-First Testing:**
   - Every decoder, unit conversion, and state-machine module must ship with deterministic unit or trace-replay tests runnable on a standard developer laptop / CI runner without physical robot hardware.

---

## 7. Evolving These Rules

This `AGENTS.md` file is a living team contract. When the team selects concrete implementation toolchains in Phase 3+ (e.g., C++20 / Rust / Python versions, `clang-format` / `ruff` rules, `ros2_control` distro target, real-time `PREEMPT_RT` settings), append those toolchain rules here in a dedicated section via a `docs(agents): ...` commit reviewed by the project leads.
