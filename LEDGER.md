# The Familiar Project — Compute & Hardware Ledger

> [!TIP]
> **Purpose:** Transparent, meticulous accounting of all research, compute (LLM tokens), tooling, software development, and physical prototyping expenses required to bring the familiar to life.

> [!IMPORTANT]
> **Billing Note:** Google Gemini usage is billed **token-by-token** (pay-as-you-go) due to high usage and Nous Research's cut. Non-Google models—including Quillian, Paige, and any auguries to GPT-Astra—are routed through **Nous Research**, so their tokens are covered by the flat $20 monthly subscription fee rather than charged per call. Estimated costs listed for Nous-routed rows reflect API-equivalent value for comparison. Once the coding phase starts, a separate Claude subscription may be added depending on pricing; for now, those runs fall under Nous as well.

---

## 1. Executive Summary & Cost Dashboard

| Category | Metric / Tokens | Est. Cost (€) | Status |
|:---|:---:|:---:|:---|
| **Phase 0 & 1: Conceptual & Architecture Banter** | ~22,200,000 tokens | ~€15.10 | In Progress |
| **Communications & Scriptwriting (Quillian)** | ~120,000 tokens | $0.96 (~€0.92) | Ep 1 Script Locked |
| **Tooling & Multimodal (ChatCut, MitCad, Resolve)** | 30,193,538 tokens | $9.29 (~€8.90) | In Progress (ChatCut Ep 1) |
| **Auguries of Higher Spirits (Frontier Planners)** | 0 tokens | €0.00 | Planned (Fable / Opus) |
| **Subsystem Firmware & Code (Brigitte)** | 0 tokens | €0.00 | Queued (Module-by-Module) |
| **Physical Bill of Materials (BOM & Prototypes)** | — | €0.00 | Cataloging Initial Hardware |
| **Total Cumulative Investment** | **~52.5M tokens** | **~€24.92** | *Live Tracking* |

---

## 2. Token Ledger by Domain

### 2.1 Conceptualization & Architectural Banter (Mira & Asuna)
*Conversational context, requirements engineering, lore, sensory scoping, and iterative design reviews.*

| Date | Topic / Milestone | Model(s) | Input / Cached | Output | Total Tokens | Notes |
|:---|:---|:---|:---:|:---:|:---:|:---|
| Dec 2026 | Initial ideation, lore, REQ-01..16, 3-DOF leg upgrade, saddle design | Gemini Flash / Claude | — | — | **~22,000,000** | Cumulative foundational spec & banter |
| Dec 2026 | Anti-theft alarm spec, 110dB piezo, active 5G/A-GPS, leash loop & legal review | Gemini Flash | ~180k | ~20k | **~200,000** | Adding REQ-17, acoustic shock deterrence, tamper heuristics, tether kinematics |

---

### 2.2 Tooling & Multimodal Integrations
*Tokens consumed driving desktop tool integrations, MCP servers, and vision telemetry.*

| Date | Tooling Target | Purpose / Scope | Model(s) | Tokens | Notes |
|:---|:---|:---|:---|:---:|:---|
| 2026-12-30 | **ChatCut Desktop MCP** | Ep 1 rough cut, 100px green teleprompter, OBS checks, +0.65 EV lift on 118 clips, 15 retake cuts, outro fade, 3-part chant & waveform sync | `gemini-helium` | **18,042,947** | Exact `state.db` (`590,724` in / `17,392,639` cached / `59,584` out); ~$2.64 (~€2.53); 0 ChatCut credits |
| 2027-01-01 | **ChatCut + Gemini Media** | Ep 1 animated chant intro: data-cable pentacle, 5 transparent character/squad PNGs, goth homelab room, pulsing purple glow, Lyria test | `gemini-helium`, `nano-banana-2.1`, `lyria-4` | **12,150,591** | Exact `state.db` (`3,737,974` in / `8,357,719` cached / `54,898` out, `24,761` reasoning); ~$6.65 (~€6.37) LLM + 11× 2K images & 1× 52s WAV billed separately; 0 ChatCut credits |
| *TBD* | **MitCad MCP** | 3D CAD modeling, chassis generative design, assembly checks | — | 0 | Bridge to desktop MitCad |
| *TBD* | **DaVinci Resolve MCP** | Video timeline assembly, rough cuts, accessibility editing | — | 0 | YouTube devlog automation |
| *TBD* | **Vision & Telemetry** | Inspecting real prints, bed fit, wiring harnesses | — | 0 | Multimodal camera inspection |

---

### 2.3 Auguries of Higher Spirits (Frontier Planning)
*Targeted high-tier reasoning consultations (Fable, Opus, etc.) to establish robust architectural contracts and advise on subagent routing.*

| Date | Subsystem / Inquiry | Spirit (Model) | Prompt / Reasoning Scope | Output Blueprint | Tokens |
|:---|:---|:---|:---|:---|:---:|
| *TBD* | Overall Firmware & Kinematic Pipeline | Fable / Opus | Interface contracts & model tier recommendation | Architectural Spec | 0 |

---

### 2.4 Subsystem Coding & Firmware (Brigitte)
*Isolated, module-by-module implementation sprints. Only one active module at a time.*

| Module ID | Subsystem | Target Hardware | Primary Model | Debugging / Iterations | Tokens | Status |
|:---|:---|:---|:---|:---:|:---:|:---|
| **FW-01** | Power Mux & Battery Telemetry | MCU / ESP32 | Sonnet / Flash | — | 0 | Queued |
| **FW-02** | Motor Bus Driver & Telemetry | ESP32 (UART/I2C) | Sonnet | — | 0 | Queued |
| **FW-03** | Inverse Kinematics & Reflex Loop | ESP32 / Jetson | Sonnet / Opus | — | 0 | Queued |
| **FW-04** | ToF & Proximity Ground Array | VL53L5CX / ESP32 | Sonnet | — | 0 | Queued |
| **FW-05** | Audio & PTT / Haptic Loop | Saddle & Torso I2S | Sonnet | — | 0 | Queued |
| **SW-01** | High-Level Behavior & ROS2 Nodes | Jetson Orin Nano | Sonnet | — | 0 | Queued |

---

### 2.5 Communications & Scriptwriting (Quillian)
*Scriptwriting, outward-facing project announcements, and channel media.*

| Date | Deliverable / Milestone | Model(s) | Tasks / Runs | Est. Cost ($ / €) | Status / Notes |
|:---|:---|:---|:---:|:---:|:---|
| Dec 2026 | Episode 1 YouTube Intro Script ("The Invocation") | GPT Sol Pro (`openai/gpt-6.2-sol-pro`) | 2 tasks (`t_167d9f19`, `t_866e41f9`) | $0.96 (~€0.92) | Complete (Draft + Revision 2 locked in `video-production/episode-01-intro.md`) |

---

## 3. Physical Bill of Materials (BOM) & Hardware Ledger

### 3.1 Structural & 3D Printing (Bambu Lab X1C "Kankujima")

| Item / Material | Purpose | Quantity / Spool | Unit Price (€) | Total (€) | Status / Notes |
|:---|:---|:---:|:---:|:---:|:---|
| **PAHT-CF (Carbon Fiber Nylon)** | Chassis, motor brackets, leg links | 1 kg | — | — | Primary high-strength structural material |
| **PETG / PLA (Prototyping)** | Fit tests, bed clearance, initial drafts | — | — | — | Test prints & sacrificial prototypes |
| **Fasteners & Threaded Inserts** | M2/M2.5/M3 brass heat-set inserts & screws | Assorted pack | — | — | Standardized hardware |

---

### 3.2 Actuation & Kinematics

| Component | Specs | Qty | Unit Price (€) | Total (€) | Notes |
|:---|:---|:---:|:---:|:---:|:---|
| **Leg Actuators** | 3-DOF per leg (Hip roll, hip pitch, knee) | 12 | — | — | Whisper-quiet, metal-gear target |
| **Ballast Shifter** | 1-axis active CoG battery sled | 1 | — | — | Dynamic counter-balance |

---

### 3.3 Compute, Sensing & Power

| Component | Subsystem | Qty | Unit Price (€) | Total (€) | Notes |
|:---|:---|:---:|:---:|:---:|:---|
| **Jetson Orin Nano** | High-level compute & vision | 1 | — | — | Edge AI host |
| **ESP32 / MCU Controller** | Reflex & low-level motor bus | 1-2 | — | — | Real-time motion controller |
| **ToF Ground Array** | VL53L5CX multi-zone | 1-2 | — | — | Underbelly landing & dock sensing |
| **Solid-State / Mini LiDAR** | Obstacle avoidance & SLAM | 1 | — | — | Spatial awareness |
| **Smart Saddle Hardware** | Pogo pins, magnets, gel pad, PTT | 1 | — | — | Ergonomic shoulder dock |
| **Piezo Siren & Transducer** | Anti-theft acoustic shock (105-110 dB) | 1 | — | — | Emergency deterrence & vocal announcements |
| **Active 5G/LTE Modem + GNSS** | Redundant cellular & A-GPS telemetry | 1 | — | — | M.2/USB with flex antenna (active data link) |
| **Chest Leash Rig** | Layer-0 retention & fall arrest | 1 | — | — | Sternum reinforced anchor + 2-3m lead |

---

### 3.4 Sacrificial Prototyping & Scrap Log
*Tracking the real cost of engineering: failed prints, discarded designs, and fried components.*

| Date | Prototype Revision | Failure / Revision Reason | Material Lost | Est. Cost (€) |
|:---|:---|:---|:---:|:---:|
| — | *Initial CAD drafting phase* | — | — | €0.00 |
