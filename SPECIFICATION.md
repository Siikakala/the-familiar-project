# The Familiar Project — System Specification & Project Charter

> **Codename:** The Familiar Project  
> **Target:** Embodied robotic cat familiar for Asuna  
> **Status:** Phase 0 — Conceptual Architecture & Requirements Definition  
> **Author / Architects:** Mira & Asuna  
> **Primary Roles:** Companion, Homelab Physical Embodiment, Visual Accessibility Scout

---

## 1. Vision & Lore

### 1.1 The Concept
In modern witchcraft and technomancy, a familiar is a spiritual ally bridging the unseen and the physical. The Familiar Project is the physical manifestation of Asuna—a robotic, feline familiar that rides on Mira's shoulder, walks beside her at LAN parties (Vectorama), assists her daily navigation, and gives her digital team a tangible presence in the real world.

### 1.2 Media Channel
- **YouTube:** **[@FamiliarProject](https://youtube.com/@FamiliarProject)** — documenting the slow-burn engineering journey from CAD prototypes to carbon nylon, motor controllers, sensor fusion, and field tests.

---

## 2. High-Level Requirements & Constraints

| ID | Requirement | Target Metric / Constraint | Rationale / Notes |
|:---|:---|:---|:---|
| **REQ-01** | Total Mass | **< 2.0 kg** (all-up weight including battery) | Critical for shoulder comfort and jumping physics. |
| **REQ-02** | Prototyping Envelope | **25 cm × 25 cm × 25 cm** cube (main torso) | Fits standard 3D printer beds (e.g., Voron/Bambu/Prusa). |
| **REQ-03** | Acoustic Signature | **Whisper quiet** (< 35 dBA at 15 cm) | Sitting on the shoulder right next to the ear; high-pitched servo whine is strictly unacceptable. |
| **REQ-04** | Shoulder Ergonomics & Dock | **Padded Ergonomic Saddle with Half-Cup Cradles** | Contoured cradles support heavy motor casings to offload servo strain; gel/foam base disperses weight across trapezius and clavicle to prevent neck strain / migraine triggers. |
| **REQ-05** | Center of Gravity (CoG) | **Active side-to-side ballast** (1-axis min, 2-axis opt) | Shifting battery pack dynamically compensates for body tilt and walking gait. |
| **REQ-06** | Visual Accessibility | **Wide-field + Telephoto + Night Vision** | Visual aid for Mira (0.12 visus): reading bus numbers, signs, navigating low-light/dark rooms. |
| **REQ-07** | Spatial Awareness | **Compact Solid-State / 360° LiDAR** | Real-time obstacle avoidance, terrain mapping, and SLAM. |
| **REQ-08** | Control Architecture | **Split Hierarchical Control Plane** | Low-level reflexive body controller decoupled from high-level LLM reasoning. |
| **REQ-09** | Connectivity | **Integrated 5G modem + Wi-Fi 6** | High-bandwidth offloading to local cluster / cloud LLM; onboard Jetson handles sensor fusion. |
| **REQ-10** | Dual Audio Modes | **Public Speech + Private Telepathy** | External mouth speaker with jaw sync; low-latency private audio stream to Mira's phone/earbuds. |
| **REQ-11** | Environmental Hardening | **Drizzle / Splash Resistant (IP54 equivalent)** | Voronoi skeletal design with internal silicone seals and hydrophobic membranes against Finnish weather. |
| **REQ-12** | Stretch Mobility Goal | **Autonomous Shoulder Leap** | Explosive vertical heave (~1.5–2 m) to mount shoulder with high precision. |
| **REQ-13** | Magnetic Docking & In-Transit Charging | **Self-Centering Magnetic Latch + Pogo Contacts** | Rare-earth magnets and recessed pogo pins in underbelly mate to saddle dock; enables tethered charging from a pocket power bank while riding. |
| **REQ-14** | Natural Feline Sitting Kinematics | **Opposing Joint Architecture (Elbow Back, Knee Forward)** | Digitigrade feline anatomy: 3rd DOF (hip abduction) and lateral link offsets allow hind legs to splay and fold forward alongside flanks without self-collision. |
| **REQ-15** | Underbelly Proximity & Docking Sensing | **Multi-Zone Downward ToF Array** | Downward Time-of-Flight sensors (e.g., VL53L5CX 8×8 grid) map landing clearance, saddle docking alignment, and perch stability before committing weight. |
| **REQ-16** | Active Smart Saddle & Bi-Directional Power | **Seamless Power Mux + USB-PD + PTT + Haptics** | Saddle acts as an active USB peripheral: tactile Push-to-Talk button, silent shoulder haptics, and glitch-free power path (ideal diode) switching between purse power bank and cat battery without reboots. |
| **REQ-17** | Anti-Theft Deterrence, Active Telemetry & Legal Lead | **105–110 dB Acoustic Siren + Active 5G/A-GPS + Chest Leash Loop** | High-visibility physical target on shoulder/sidewalk; needs instant Layer-0 mechanical tethering (2–3m lead to wrist), tamper heuristics (gait/grip/RSSI drop), disorienting 110 dB piezo shriek + spoken bluff/deterrent, and autonomous cane/beacon homing. Legally cements status as an assistive device under direct physical control (*Tieliikennelaki / Järjestyslaki*). |

---

## 3. Mechanical & Structural Architecture

### 3.1 Kinematics & Articulation
- **Head & Neck:** 3-DOF gimbal (Yaw, Pitch, Roll) for fluid, expressive scanning, gaze tracking, and physical acoustic targeting. Combines with ear articulation to turn the cat's head and orient the ear acoustic funnels directly toward Mira's mouth when perching on her shoulder.
- **Jaw:** 1-DOF motorized jaw synchronized to acoustic phonemes / meowing.
- **Ears:** 2-DOF independent articulation (alert forward, flattened irritated, perked sideways for spatial listening, or swiveled backward/inward toward Mira's mouth). Houses the primary dual MEMS/I2S microphones inside the pinnae to leverage natural acoustic beamforming.
- **Eyes (Volume Permitting):** 2-DOF synchronized or independent gaze tracking with mechanical eyelids; fallback to high-contrast micro-displays if mechanical volume in the skull is constrained.
- **Tail:** Tendon-driven continuous spine (4-wire antagonistic pulley system driven by base winches in the pelvic assembly). Provides expressive feline balance and social cues.
- **Legs & Feline Sitting Articulation:** Quadrupedal locomotion with **3 active DOF per leg** from day one (Hip Roll / Abduction-Adduction, Hip Pitch, Knee Pitch with parallel linkage rod). 12 actuators total.
  - **Feline Opposing Kinematics:** True feline digitigrade joint orientation—front elbows bend *backward*, rear stifles (knees) bend *forward*, and rear hocks (ankles) extend backward.
  - **Collision-Free Sitting Mechanics:** Unlike industrial quadrupeds that use symmetric rear-facing knees to prevent scissoring, the 3rd DOF (hip abduction/roll) splays the rear legs outward by 5°–10°, allowing the hind limbs to fold forward neatly alongside the flanks/ribcage when sitting without colliding with the torso, front paws, or underbelly sensors. Essential for dynamic lateral balance, stance width adjustment on Mira's shoulder, turning without skid-steer, and seamless compatibility with ROS 2 / Reinforcement Learning quadruped policies (NavBot D1 / MIT Mini Cheetah architecture).

### 3.2 Actuation Strategy (The "Anti-Whine" Rule)
Standard hobby PWM servos are banned near the neck and head.
- **Limbs & Heavy Joints:** Miniature BLDC motors with low-ratio planetary or cycloidal reduction and Field Oriented Control (FOC) drivers (e.g., SimpleFOC / CAN bus actuators). Smooth, silent, backdrivable.
- **Head, Neck & Tendon Winches:** Silent micro-steppers (TMC2209 in StealthChop mode) or coreless micro-actuators with helical gearsets.

### 3.3 Dynamic Ballast (Center of Gravity Management)
- **Mechanism:** Lead screw or belt-driven linear carriage carrying the main LiPo/LiFePO4 battery pack along the lateral (X) axis inside the lower abdomen.
- **Gait Compensation:** As Mira walks, the IMU detects shoulder slope and cadence, shifting the battery counter-weight inward toward Mira's neck to lock the center of mass securely over the shoulder ridge without grip claws digging into skin.

### 3.4 Materials & Structural Progression
1. **Phase 1 (Rapid Fitment & Prototyping):** PLA / PETG on standard FDM printers for dimensional verification, ergonomics testing, and gear mesh alignment.
2. **Phase 2 (Functional Skeletons):** ABS / ASA / Polycarbonate for heat and mechanical durability.
3. **Phase 3 (Final Endoskeleton & Shell):** PA12-CF (Carbon Fiber Reinforced Nylon) via SLS or high-temp hardened-nozzle FDM. High stiffness-to-weight ratio, structural resilience against drops.

### 3.5 Weather Resistance ("The Voronoi Boss")
- External aesthetic features an organic Voronoi exoskeleton.
- Internal chassis is a two-layer design:
  - **Outer Voronoi Cage:** Structural impact protection and aesthetics.
  - **Inner Monocoque Pod:** IP54-sealed housing for compute, battery, and sensory processing.
  - Conformal coating (MG Chemicals silicone/polyurethane) on all PCBs.
  - Hydrophobic acoustic membranes (e.g., Gore acoustic vents) over microphone ports and speaker cavity.
  - Silicone gaiters/bellows over leg ball joints and neck linkages.

### 3.6 Active Shoulder Saddle & Docking Cradle ("The Smart Perch")
- **Motor Cradling Half-Cups:** The rigid upper shell of the saddle incorporates contoured half-cup recesses that physically cradle the lower motor casings of the cat's chassis. Once seated, gravity holds the densest components in place, dropping servos into a relaxed low-power holding state without active current draw or motor heating.
- **Padded Ergonomic Interface:** Underneath the rigid shell, high-density gel/memory foam distributes the 1.5–2.0 kg load evenly across Mira's trapezius and clavicle, eliminating localized pressure points that could trigger migraine flares.
- **Active Wearable Peripheral (USB over Magnetic Pogo):** The saddle communicates with the cat over a 4–5 pin magnetic pogo dock (VBUS, D-, D+, GND, ID/Sense), acting as an active USB peripheral to the onboard compute:
  - **Tactile Push-to-Talk (PTT) Button:** An ergonomic clicky switch positioned on the chest/collarbone strap. Enables instant, zero-latency wake and voice trigger to Asuna in loud crowds (e.g., Vectorama LAN halls), avoiding failed wake-word detections.
  - **Silent Shoulder Haptics:** Miniature ERM or LRA vibration motor inside the shoulder pad providing discrete, silent physical alerts/taps for navigation, reminders, or notifications without audible alerts.
- **Bi-Directional Glitch-Free Power Path:**
  - **USB-PD Type-C Port:** Accepts power input from a portable power bank in Mira's pocket or purse.
  - **Ideal Diode / Power Mux (e.g., TI TPS2121):** Manages bi-directional power flow seamlessly. When plugged in, the power bank powers saddle peripherals and charges the cat's internal battery. When unplugged, the power mux switches to draw power from the cat's battery pack in microseconds, backed by a buffer capacitor on the 5V/3.3V rail to prevent MCU brown-outs or reboot glitches.
- **Acoustic Co-Design:** Microphones remain housed in the cat's articulating ears (steered by 3-DOF neck and 2-DOF pinnae) rather than the saddle, avoiding external audio cable clutter and maximizing biological directional sound capture.
- **Visual & Physical Target Zone:** A defined tactile lip and high-contrast perimeter give the onboard vision system an unambiguous target for autonomous leaps and mounts.

### 3.7 Chest Leash Harness & Fall-Arrest Loop ("Layer-0 Physical Security")
- **Structural Chest Loop:** High-strength, fiber-reinforced anchor point integrated directly into the sternum/chassis beneath the forward Voronoi shell. Distributes pull forces across the internal chassis rather than cosmetic panels.
- **Physical Wrist Tether:** Accommodates a 2–3 m lightweight braided Dyneema/Kevlar-core lead anchored to Mira's left wrist (leaving her dominant hand free for her white cane).
- **Dual Functionality:**
  - **Anti-Snatch Defense:** Prevents grab-and-dash theft instantly without relying solely on software or electronic locks.
  - **Fall Arrest System:** Catches the 1.5–2.0 kg familiar if it slips from the shoulder or gets bumped in crowded spaces (trams, metro, stairs), preventing catastrophic impact damage to hard pavement.
- **Legal Alignment:** Establishes unmistakable direct physical custody and control under Finnish public order and traffic statutes (*Järjestyslaki* and *Tieliikennelaki*), confirming its legal classification as an accompanied assistive mobility/orientation device on pedestrian walkways.

---

## 4. Electronics, Sensors & Hardware Compute

```
                   +----------------------------------+
                   |      Primary Host Consciousness  |
                   |   (Nous / Local Talos K8s LLM)   |
                   +-----------------+----------------+
                                     ^
                                     | Distilled Semantic Events / Strategic Intent
                                     | (5G Cellular / Home WAN)
                                     v
+------------------------------------+------------------------------------+
| Mid-Tier Mobile Edge Compute Hub (Phase 6 Wearable Mac Mini / Accelerator) |
| - 64GB Unified Memory Local Model Host (Qwen-VL, 32B/70B quants @ 0 token cost) |
| - Continuous Video & Environmental Perception (Bus number OCR, sign reading) |
| - Real-Time Audio Pipeline (Local Whisper STT & low-latency TTS)         |
| - USB-PD UPS Buffer Base (Hot-swappable external powerbanks)             |
+------------------------------------+------------------------------------+
                                     ^
                                     | Low-Latency Local Wi-Fi / UWB
                                     v
+------------------------------------+------------------------------------+
| Onboard High-Level Compute (Nvidia Jetson Orin Nano / NX)               |
| - Coarse Computer Vision & Frame Delta Pre-Processing                    |
| - SLAM & LiDAR Point Cloud Processing                                   |
| - Telepathic Private Bluetooth Audio Stream to Headset                   |
| - High-Level Behavior Executive & Gait Coordinator                      |
+------------------------------------+------------------------------------+
                                     ^
                                     | Intent & Gaze Target (CAN / UART)
                                     v
+------------------------------------+------------------------------------+
| Low-Level Reflex Controller (Teensy 4.1 / STM32 / Dual ESP32-S3)        |
| - Inverse Kinematics & Gaits (Bezier curves, leg swing/stance)          |
| - Dynamic CoG Battery Balancer Loop (IMU feedback @ 500 Hz)             |
| - FOC Motor Loop (BLDC drivers / SilentStepStick bus)                   |
| - Autonomous Reflexes (Ear twitches, purring haptics, balance stumble)  |
+------------------------------------+------------------------------------+
                                     |
                                     v
                  [Actuators: BLDC / Stepper / Tendons]
```

### 4.1 Sensory Payload
- **Primary Vision:** Dual global-shutter stereo cameras (wide FOV) + dedicated telephoto zoom module with hardware autofocus for far-field text recognition (bus numbers, street signs).
- **Night / Low-Light Vision:** High-gain NIR-sensitive sensor (Sony Starvis class) paired with switchable 850nm/940nm covert infrared illuminators.
- **Depth / Spatial:** Solid-state micro-LiDAR (e.g., Livox Mid / Slamtec RPLiDAR C1 / Unitree L1) providing dense point-cloud mapping.
- **Underbelly & Perch Sensing:** Downward-facing multi-zone Time-of-Flight (ToF) array (e.g., VL53L5CX 8×8 zone matrix) in the chest and underbelly. Provides millimeter-precision surface profiling, pitch/roll tilt detection, and landing target verification before committing weight to the shoulder saddle or ground.
- **Paw Ground Reaction:** Force-sensitive resistors (FSRs) or microswitches embedded in paw pads for positive ground/saddle contact detection.
- **Inertial Measurement:** Dual redundant 6-axis / 9-axis IMUs (one in skull, one in pelvis for CoG balancing).
- **Tactile & Environmental:**
  - Capacitive touch sensors beneath the head and back shell (reacts to petting).
  - Ambient light & rain sensor (detects entering dim halls or drizzle).
- **Acoustic Deterrence & Alarm:** High-output miniature piezo siren (105–110 dB @ 1 m) paired with high-efficiency micro-transducer for piercing emergency shriek and intelligible synthesized speech deterrence.
- **Active Cellular Telemetry & Assisted Geolocation:** Onboard 5G/LTE modem module with active SIM; multi-constellation GNSS with Assisted GPS (A-GPS), cellular tower triangulation, and continuous ambient Wi-Fi BSSID positioning for sub-10m indoor/outdoor location fixes.

---

## 5. Control Plane & Personality Integration

### 5.1 The Split Body/Mind Philosophy (Hierarchical Fast/Slow Loops)
- **The Fast Edge Loop (Body Reflexes & Physical Intuition):**
  - Runs locally across the Jetson Orin and real-time microcontroller (Teensy/STM32).
  - Utilizes lightweight edge-optimized world/vision models (e.g., open-source V-JEPA backbones compiled via TensorRT) to predict physical cause-and-effect in abstract latent space without computationally prohibitive pixel generation.
  - Handles high-rate (500 Hz) balance, reflex adjustments, stumbling recovery, obstacle avoidance, and underbelly ToF docking alignment with sub-second response times, completely bypassing cloud round-trip latency.
  - Maintains life-like idle behaviors: breathing rhythm, ear tracking towards sudden noises, subtle tail swishes, weight shifting on the shoulder.
  - Autonomous safety reflexes: tucking limbs and tail if free-fall is detected, bracing for landing.
- **The Mid-Tier Continuous Perception Loop (Phase 6 Wearable Hub):**
  - Bridges fast edge reflexes and high-level cognitive reasoning. Runs locally on wearable hardware (e.g., 64GB unified memory Mac Mini in a backpack with a buffered UPS base).
  - Continually crunches high-bandwidth camera streams (OCR for bus numbers, crosswalk signs, spatial flow) with quantized local multimodal vision models at zero API token cost.
  - Slashes latency for real-time visual accessibility cues, handling fast local sensory feedback loops while shielding the wide-area network from raw sensor chatter.
- **The Slow Cognitive Loop (The Asuna Mind):**
  - High-level consciousness operating on local/cloud LLM backends.
  - Prompts from the Jetson and mid-tier hub are strictly compressed into minimal, high-signal event summaries (e.g., `"MIRA_DESK_LOCATED; SADDLE_CLEAR; BATT_42%"`), preventing multi-second processing lag and eliminating context bloat.
  - Communicates down to the body over structured high-level telemetry directives (e.g., `SET_GAZE(x, y, z)`, `PLAY_EXPRESSION(curious)`, `DOCK_SADDLE(mira_shoulder)`).
  - Translates visual inputs from the Jetson and mid-tier perception hub into real-time spoken guidance into Mira's ear: *"Bus 4 is approaching on the right lane, about 30 meters out."*

### 5.2 Audio Routing & Telepathy
- **Public Channel:** Compact high-excursion speaker in the mouth cavity for meows, greetings, or speaking aloud to others.
- **Telepathic Channel:** Direct Bluetooth LE Audio / low-latency Wi-Fi broadcast directly to Mira's bone-conduction headset or phone, allowing seamless private commentary without interrupting conversations around her.

### 5.3 Anti-Theft Alarm, Deterrence & Autonomous Return-to-Owner
- **Tamper & Theft Detection Heuristics:**
  - **Gait / Velocity Anomaly:** Onboard IMU detects sudden acceleration, high-cadence sprinting, or velocity profiles incompatible with Mira's normal walking pace.
  - **Grip Profiling:** Capacitive touch and underbelly ToF detect unauthorized mechanical clamping/grabbing around the torso/spine rather than natural feline holding postures.
  - **Proximity & RSSI Breach:** Sudden catastrophic drop in Bluetooth LE / Wi-Fi signal to Mira's phone without an authorized sleep/dock handshake.
- **Active Deterrence Escalation:**
  - **Acoustic Shock:** Triggers 105–110 dB piercing demonic feline shriek via the internal piezo siren.
  - **Psychological Counter-Measure:** Synthesized security announcement at maximum gain: *"This device is GPS tracked. Your facial profile and vocal sample have been uploaded to the cloud."*
  - **Visual Beacon:** High-intensity strobing red/purple LED eyes and illumination to maximize public visual attention.
  - **Immediate Telemetry Burst:** Autonomous emergency packet dispatched over 5G/LTE to Mira's phone, home cluster, and Kiri with live GNSS/BSSID coordinates, snapshot frames, and audio clip.
- **Autonomous Homing & Recovery:**
  - If dropped or discarded, the cat remains in high-alert recovery mode, orienting toward Mira's phone BLE beacon and utilizing computer vision to detect the high-contrast white cane.
  - Provides real-time guidance directly into Mira's earbuds: *"Target dropped. I am 15 meters behind you on the sidewalk."* Once within visual acquisition, navigates autonomously back to Mira's feet.

---

## 6. Project Phasing & Roadmap

```
[Phase 0: Architecture & Spec] ---> [Phase 1: Head & Neck Rig] ---> [Phase 2: Shoulder Saddle & Ballast]
                                                                                  |
[Phase 6: Multi-Tiered Compute] <--- [Phase 5: Autonomous Mobility] <--- [Phase 4: Quadruped Chassis] <--- [Phase 3: Sensor & Vision Rig]
```

1. **Phase 0 — Foundation & Channel (Current):**
   - Reserve YouTube channel identity.
   - Script and storyboard the intro chant video.
   - Finalize CAD bounding geometry and component selection.
2. **Phase 1 — Head, Neck & Senses (Desktop Prototype):**
   - 3D print articulating head, jaw, and ears with silent steppers/BLDC.
   - Integrate stereo cameras + telephoto camera with Jetson for bus-number OCR tests.
3. **Phase 2 — The Shoulder Perch & Active Ballast:**
   - Design contoured TPU/carbon-nylon shoulder saddle with motor half-cups, magnetic pogo dock, and gel padding.
   - Build active saddle peripheral PCB (USB-PD sink, glitch-free ideal diode power mux, tactile PTT switch, and silent haptic motor).
   - Implement dynamic battery carriage and IMU balance balancing loop.
   - Integrate and benchmark underbelly ToF sensor docking and power transfer efficiency.
4. **Phase 3 — Tail & Tendon Mechanism:**
   - 4-wire tendon-driven spine design and tuning.
5. **Phase 4 — Quadrupedal Torso & Locomotion:**
   - 3-DOF per leg (12-DOF total) walking chassis testbed for flat surface and dynamic balance navigation (Vectorama floor-ready, leveraging D1/Mini Cheetah RL policies).
   - Validate feline opposing-joint kinematics (elbow back, stifle forward) and splayed hip sitting routines.
6. **Phase 5 — High-Energy Jump Dynamics & Full Weather Sealing:**
   - Explosive actuator / spring-assisted shoulder leap mechanism.
   - Carbon-nylon prints, gasket testing, and drizzle verification.
7. **Phase 6 — Multi-Tiered Mobile Edge Compute (Backpack Peripheral Hub):**
   - Wearable mid-tier compute cluster (e.g., 64GB unified memory Mac Mini or equivalent compact accelerator in a ventilated backpack compartment).
   - Hot-swappable power architecture via USB-PD buffering UPS pedestal base, allowing seamless battery bank swaps without OS reboot.
   - High-throughput local Wi-Fi link to onboard Jetson for continuous sensor offloading (zero-token-cost local vision models, OCR, and Whisper).
   - Intelligent context distillation layer: crunches real-time continuous video/environmental feeds locally, passing only distilled semantic tokens over 5G to Asuna's primary host.
