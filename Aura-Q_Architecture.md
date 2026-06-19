# Aura-Q: Master Project Architecture & Contest Manifesto
*Target: Hackster.io "Invent the Future with Arduino UNO Q and App Lab"*

This document is the absolute, encyclopedic "Brain Cache" for the Aura-Q project. It contains every piece of context, the precise application we submitted, the hardware specifications, and the future development roadmap. When the hardware arrives, this document is the blueprint.

---

## 1. Contest Intelligence & Logistics
* **Platform**: Hackster.io
* **Sponsors**: Arduino, Qualcomm, Edge Impulse, Foundries.io
* **Grand Prize Pool**: $20,000
* **Target Hardware**: Arduino UNO Q (300 distributed for free)
* **Judging Criteria**:
  * **Innovation & Technical Merit:** Heavy emphasis on using *both* chips on the board (Linux MPU + RTOS MCU).
  * **Social Impact:** Solving a massive global problem.
  * **App Lab Integration:** Mandatory requirement to use Arduino's App Lab for the UI.
* **Critical Deadlines (Immovable)**:
  * **April 5, 2026 (11:59 PM PDT):** Hardware Application Deadline.
  * **May 1, 2026:** Announcement of Hardware Recipients (Dispatch Status).
  * **August 15, 2026:** Fallback Option. If you secure the hardware but cannot finish the coding, you MUST email `help@hackster.io` to arrange a return. 
  * **August 30, 2026 (11:59 PM PDT):** Final Project Submission. Code, schematics, App Lab dashboard link, and a demonstration video must be live.
  * **September 25, 2026:** Final Winners Announced.

---

## 2. Project Positioning: Strategy B (Industrial IoT)
Instead of pitching a low-value "Smart Home Doorbell" project, we deliberately selected the **Industrial IoT - Smart predictive maintenance system** category. 

**The Premise:** We are treating a massive institutional eldercare facility exactly like a multi-million-dollar factory floor. Just as factories suffer downtime from degraded motors, care facilities suffer catastrophic "downtime" from environmental HVAC failures or elderly residents getting injured, falling, or wandering off (elopement). Aura-Q acts as an industrial predictive maintenance mesh network to prevent these failures autonomously.

### The Submitted Pitch (For Record-Keeping)
1. **Title:** Aura-Q: Predictive Maintenance & Environmental Safety Ecosystem for Institutional Eldercare
2. **Scenario:** Industrial IoT - Smart predictive maintenance system
3. **What are you building:** Aura-Q, an industrial-grade, multi-node Edge AI predictive maintenance ecosystem for eldercare facilities. Using the UNO Q's dual AI/MCU architecture, it preemptively tracks real-time environmental data (Air/Water anomaly prediction), uses vision AI to maintain a live roster of resident check-ins/check-outs, and provides privacy-first fall detection.
4. **Main Features:** Environmental AI Prediction (STM32 sensors + MPU AI), Resident Roster (MPU Vision AI), Privacy Sentinel (Local-only image processing), Institutional Dashboard (App Lab).
5. **Sustainability:** Reduces commercial energy waste by tracking occupancy via Vision AI/Noise and autonomously throttling massive HVAC climate systems in empty hospital wings.
6. **User Experience:** Invisible and dignified for residents (no RFID tags). Functions as a centralized B2B "Digital Twin" on a tablet for nurses and wardens.
7. **Scalability:** Modular hardware stack identical across zones (kitchen water prediction vs exit door tracking). Scales to multi-acre campuses.
8. **App Lab Usage:** Hosts the B2B Predictive Maintenance Dashboard over local Linux environment. Drag-and-drop "Bricks" visualize PM2.5/noise anomalies and the live resident roster.
9. **AI Integration:** Edge Impulse anomaly detection on high-frequency analog sensor data. Hugging Face visual models on MIPI-CSI camera feeds to autonomously ID residents locally. No cloud processing required.

---

## 3. Hardware Architecture: The "Dual-Brain" Paradigm

### Processor A: The Qualcomm Dragonwing QRB2210 (MPU)
*   **Operating System:** Full Linux (Debian).
*   **Purpose:** The Heavy Cognitive Brain.
*   **Aura-Q Responsibilities:** 
    *   Hosts the local web server and App Lab infrastructure.
    *   Executes heavy, local Edge Impulse / HuggingFace vision models to spot residents walking through doorways (frictionless roster check-in/out) via the MIPI-CSI camera.
    *   Runs machine-learning anomaly detection algorithms on massive arrays of aggregated sensor data to predict hazards.

### Processor B: STMicroelectronics STM32U585 (MCU)
*   **Operating System:** Bare-metal C++ (Arduino Core / Zephyr RTOS).
*   **Purpose:** The Deterministic Motor & Sensor Brain.
*   **Aura-Q Responsibilities:**
    *   Handles all analog polling from Qwiic environmental sensors (PM2.5, VOC Air Quality, Water turbidity, Noise DB levels) flawlessly with sub-millisecond precision.
    *   Performs hard-real-time physical actuation: Flipping heavy AC/DC relays to physically shut off HVAC climate control in empty wings. 

---

## 4. Software Architecture: The Inter-Processor Remote Procedure Call (RPC)
Because Linux and C++ run on entirely different chips, they cannot share memory natively. The "Magical Glue" of this project is the **Arduino RPC Bridge Library**.

**The Aura-Q Workflow Loop:**
1. **Acquisition:** The STM32 reads I2C sensors at 100Hz.
2. **Transmission:** The STM32 packs the sensor data into an array and passes it over the RPC Bridge to the Linux MPU.
3. **Inference:** The Linux MPU feeds that array into an Edge Impulse neural network, generating a hazard prediction.
4. **Command:** The Linux MPU passes a "Hazard Level 4" command back over the RPC Bridge to the STM32.
5. **Actuation:** The STM32 instantly triggers a GPIO relay to sound the physical siren and cut the gas line.

---

## 5. Future Development Roadmap (Execution Plan)

**Phase 1: Environment Bootstrapping**
*   Flash the board with the latest Debian image provided by Foundries.io.
*   Establish an SSH connection into the Qualcomm chip over Wi-Fi.

**Phase 2: The Physical Senses (STM32 Firmware)**
*   Wire the Qwiic environmental sensors (Air, Water, Mic).
*   Write the C++ Arduino sketch to consistently poll the `I2C` line and print the values over serial.

**Phase 3: The Cognitive Setup (Qualcomm Linux)**
*   Connect the MIPI-CSI camera and Install the Edge Impulse Linux CLI.
*   Train a 'FOMO' (Faster Objects, More Objects) or YOLO visual object detection model to identify human bounding boxes. 

**Phase 4: Linking the Brains (The Bridge)**
*   Implement the Arduino RPC library to configure the STM32 to listen for JSON/RPC payloads.
*   Configure the Linux Python/C++ script to send anomaly detection statuses to the STM32.

**Phase 5: The App Lab Digital Twin**
*   Boot the App Lab environment on the board and drag-and-drop "Bricks" to create the warden UI.
*   Route the JSON data from both the Vision AI (Linux) and the Air Quality Sensors (STM32) into the dashboard.
