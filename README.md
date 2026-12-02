## Program: Syria Tech Harvest — Season 3

<div align="center">
  <img src="./docs/logo/svg/logo-stacked-on-dark.svg" alt="DamascusEye Logo" width="300">
</div>

This project is being developed as part of **Syria Tech Harvest — Season 3**, a free technical training program and national platform for turning local challenges into innovative technical solutions. The program brings together creative youth with owners of real-world challenges to produce prototypes of practical, applicable solutions with sustainable impact.

**Program details:**

- **Activity type:** Challenge-Based Competition
- **Supported and funded by:** United Nations Population Fund (UNFPA Syria)
- **Camp start date:** Tuesday, 27/10/2026
- **Program duration:** Six weeks (Concluding November 30, 2026)
- **Team size:** 2 to 3 members (Team DamascusEye consists of 4 members)
- **Timing:** Intermittent evening sessions
- **Training location:** Damascus — [Digit Center](https://digit-sy.com/en), Kafr Sousa, Carlton Roundabout, after the National Hospital
- **Organizer:** [Digit](https://digit-sy.com/en) — Powered by [Sanad Youth for Development](https://sanadyouth.org)

**Incubation opportunity:** Outstanding teams receive an incubation opportunity inside the [digital fabrication lab (Fab Lab)](https://www.fablabs.io/) at Digit Center, including training on lab equipment, prototype development, technical and entrepreneurial mentoring, technical support for product improvement, and potential connections with partners or investors.

**Competition phases:** Direct problem analysis with problem owners → Research and development → Designing and building a digital prototype → Developing and testing the solution → Presentation before the judging committee.

**Evaluation criteria:** Understanding of the problem, quality of the solution, applicability, and balance of roles within the team.

**Selected community challenges:** This project addresses the following challenges from the Damascus Governorate complaint list: encroachments harming public rights (5,494 complaints), old abandoned vehicles requiring removal (2,257 complaints), unlicensed parking space occupation (1,941 complaints), and accumulated waste (2,383 complaints).

---

## MVP Canvas

The **Minimum Viable Product (MVP)** for DamascusEye is designed as a "Wizard of Oz" pilot—the system appears automated to the end-user, but the core verification and alerting are handled manually by the team. This validates the core assumption: *The Governorate will act on our alerts faster and more often than on manual complaints.*

![MVP Canvas](<docs/share/MVP Canvas — English.jpg>)
*(Image: Tech Harvest Stage 1 → Stage 2 MVP Canvas)*

### MVP Overview
*   **Target User:** The government decision-maker (Decision Support Directorate, Damascus Governorate).
*   **Proposed Solution:** A pilot on a commercial corridor using 3–5 solar-powered ESP32-CAM nodes. These nodes photograph the sidewalk at fixed intervals and relay images via ESP-NOW. A team member manually reviews and scores each image, sending verified alerts to inspectors.
*   **Timeline:** 4 weeks (Appetite).
*   **Cost Estimate:** ~$25–$35 per node (ESP32-CAM, solar panel, 18650 cell, 3D-printed case). Total pilot cost: ~$150–$250 for 5 nodes + gateway.

### Key Features (The "Must" Bucket)
1.  **Solar Edge Nodes:** Captures a sidewalk photo at a fixed interval.
2.  **ESP-NOW Relay:** Transmits from nodes to one gateway, operating through power and network cuts.
3.  **Manual Review & Scoring:** A team member reviews images and assigns an impact score per violation (blocked width, duration, repeats).
4.  **Alerting:** Alerts the Directorate via a weekly hotspot list (WhatsApp + simple dashboard).

### Core Metrics & Success Criteria
*   **Continue (Success):** If ≥60% of verified alerts get an inspector response within 48h, over 2 weeks.
*   **Adjust:** If alerts are opened but not acted on (requires changing alert format, scoring, or channel).
*   **Stop:** If fewer than 20% of alerts lead to any action in 2 weeks.

### Risk Watch: Node Theft
*   **Mitigation:** Mount nodes ≥3m high on facades (with owner consent).
*   **Hardware:** Use tamper-proof screws and a "low-value look."
*   **Monitoring:** Heartbeat signal triggers an alert if a node goes offline.
*   **Cost Cap:** Cheap parts mean a lost node costs under $35.

---

## System Architecture

### Network Architecture
The system utilizes a two-tier ESP32 architecture. Edge nodes communicate wirelessly via ESP-NOW to a central Gateway (Receiver), which then transmits the data over MQTT/WIFI to the server for processing and dashboard visualization.

![Network Architecture](<docs/Network Architecture.JPG>)
*(Image: ESP32 Edge Transmitter -> ESP32 Gateway Receiver -> Server -> Dashboard)*

---

## Project Showcase

### Dashboard & Interface
The web-based dashboard provides a comprehensive overview of network status, detected violations, and pilot decisions. It includes detailed views for images, AI detection results, and violation management.

**Overview & Analytics**
![Dashboard Overview](<software/server/dashboard images/Picture1.png>)

**Images & Detection Gallery**
![Images and Detection](<software/server/dashboard images/Picture2.png>)

**Violation Details & AI Bounding Boxes**
![Violation Details](<software/server/dashboard images/Picture3.png>)

### Hardware & Firmware Design
The physical enclosure and edge node hardware were custom-designed to house the ESP32, sensors, and camera modules. The design was modeled in Tinkercad and prepared for 3D printing using Creality Print.

**3D Enclosure Design (Tinkercad)**
![Tinkercad Design](<hardware/casing-v1.0/tinkercad-splited.JPG>)

**3D Print Preparation & Slicing (Creality Print)**
![3D Print Slicing](<hardware/casing-v1.0/Screenshot 2026-11-25 014738.png>)

---

## Pitch Presentation & Technical Breakdown

Here is a visual overview of the project's system design and hardware architecture as presented to the judging committee.

**Pitch Deck Cover**
![Presentation Cover](<docs/share/Presentation Cover.png>)

**MVP Canvas — Problem & Users**
![MVP Canvas - Problem & Users](<docs/share/MVP Canvas - Problem & Users.png>)

**System Design & Technology Selection**
![System Design](<docs/share/System Design.png>)

**Programming System Interface**
![Dashboard Overview](<docs/share/Programming System Interface.png>)

**Hardware Design & Modularity**
![Hardware Design](<docs/share/Hardware Design.png>)

---

## Technical Architecture (Brief)

- **Edge nodes:** ESP32 + ESP32-CAM + ultrasonic sensor, solar + battery, local change detection to minimize transmissions.
- **Network:** ESP-NOW — direct device-to-device communication, no router or telecom network required.
- **Server:** Microservices (Docker + FastAPI) + YOLO inference + alert rules + permission management and API generation.
- **Dashboard:** Centralized alerts and images, threshold configuration, priority scoring, and remediation tracking.
- **Privacy:** Automatic redaction of faces, license plates, and personal information before display.

---

## Team & Achievements

### The Team in Action
Our team during the Tech Harvest program, working on the MVP prototype.

![Team Photo](<docs/share/team-photo-1.jpg>)

![Team Photo](<docs/share/team-photo-2.jpg>)

### Program Completion Certificates
All core team members successfully completed the **Tech Harvest** program, conducted in partnership with the Damascus Governorate (12/10/2026 to 30/11/2026).

<div align="center">
  <img src="docs\share\Certificate - Yousef Alkurabi.png" alt="Yousef Alkurabi Certificate" width="48%">
  <img src="docs\share\Certificate - Ahmad Deeb.png" alt="Ahmad Deeb Certificate" width="48%">
  <img src="docs\share\Certificate - Ali Shawqal.png" alt="Ali Shawqal Certificate" width="48%">
</div>

### Team Members

| Name | Title | Responsibility | Background | Contact |
|------|-------|----------------|------------|---------|
| Ali Shawqal | **CMO** (Chief Marketing Officer) | Business logic, public face: user interface, outreach, and presentation | B.Sc. Civil Engineer; M.Sc. Urban Planning (Urban Engineering & Sustainable Urban Development); MBA | ali2damas@gmail.com · 0932047725 · [LinkedIn](https://www.linkedin.com/in/ali-shawqal) |
| Ahmad Deeb | **CTO** (Chief Technology Officer) | Technical software: AI/Expert Systems, networking, platform architecture | Civil Engineer; AI Engineer; Master in Networking | ahmaddeebdev@gmail.com · 0984074032 · [LinkedIn](https://www.linkedin.com/in/ahmad-deeb-13699b39a/) |
| Yousef Alkurabi | **CDO** (Chief Design Officer) | 3D modeling and printing, edge hardware enclosure and physical design | Civil Engineer | Korabika1998@outlook.com · 0958210581 · [LinkedIn](https://www.linkedin.com/in/yousef-alkurabi-93779819b) |
| Diaa Al Din Aldebes | **CPO** (Chief Product Officer) | Work interface, operations, and decision-support integration | Civil Engineer | diaa.aldebes@gmail.com · 0931493195 · [LinkedIn](https://www.linkedin.com/in/diaa-al-din-aldebes-000b2a295) |

---

## Program Deliverables

**Status legend:** ✅ Completed · 🕐 In progress · ⬜ Not started

| Phase | Deliverable | Status |
|-------|-------------|--------|
| **Phase 1: Ideation & Research** | Problem definition and justification | ✅ |
| | Stakeholder Map | ✅ |
| | User Personas | ✅ |
| | Initial Feasibility Assessment | ✅ |
| | Value Proposition Canvas | ✅ |
| **Phase 2: Prototyping & MVP** | Prototype plan and specifications | ✅ |
| | Technical designs and schematics | ✅ |
| | Testable working prototype | ✅ |
| | Test results and technical challenges log | ✅ |
| | Improved prototype version | ✅ |
| **Phase 3: Presentation & Demo** | Professional Pitch Deck | ✅ |
| | Live Demo preparation | ✅ |

---

## Timeline & Sprint Progress

**Status legend:** ⬜ Not started · 🕐 In progress · 🔍 Review · ✅ Done

The project starts **November 1, 2026**, and concludes on **November 30, 2026**, organized into **5 one-week sprints** (with the final presentation at the end of week 5 / beginning of week 6).

| Epic | Sprint | Dates | Status |
|------|--------|-------|--------|
| Epic 1: Edge Node Hardware & Firmware | Sprint 1 | Nov 1 – Nov 6, 2026 | ✅ |
| Epic 2: ESP-NOW Network Layer | Sprint 1 | Nov 1 – Nov 6, 2026 | ✅ |
| Epic 8: Repository README & Docs | Sprint 1 | Nov 1 – Nov 6, 2026 | ✅ |
| Epic 3: Backend Platform | Sprint 2 | Nov 7 – Nov 12, 2026 | ✅ |
| Epic 4: Detection Modules (Waste, Encroachment) | Sprint 2 | Nov 7 – Nov 12, 2026 | ✅ |
| Epic 6: Dashboard (alerts list, detail) | Sprint 3 | Nov 13 – Nov 18, 2026 | ✅ |
| Epic 5: Privacy Layer | Sprint 3 | Nov 13 – Nov 18, 2026 | ✅ |
| Epic 6: Dashboard (map, thresholds, priority view) | Sprint 4 | Nov 19 – Nov 24, 2026 | ✅ |
| Epic 7: Deployment & Pilot Scope | Sprint 4 | Nov 19 – Nov 24, 2026 | ✅ |
| Epic 8: Proposal & Demo Video | Sprint 5 | Nov 25 – Nov 30, 2026 | ✅ |

---

## Project Status

🏆 **Program Completed** — Hardware, firmware, network, backend, and dashboard are fully integrated. The final pitch was successfully presented, and all team members received their official certifications from DIGIT Innovation Center.

---

## License

This project is licensed under the **Creative Commons Attribution (CC BY)** license.

You are free to share and adapt the material for any purpose, even commercially, as long as appropriate credit is given to the DamascusEye team.
