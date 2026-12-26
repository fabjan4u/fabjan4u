<div align="center">

# Hi there, I'm Fabian Cras 👋
### Teacher-Researcher | Cybersecurity, Systems Hardening & OT/ICS Security
**mboRijnland & Centrum voor Innovatief Vakmanschap (CIV) Smart Technology**  
*Dutch Innovation Park, Zoetermeer*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fabian_Cras-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/fabian-cras/)
[![GitHub](https://img.shields.io/badge/GitHub-fabjan4u-181717?style=for-the-badge&logo=github)](https://github.com/fabjan4u)
[![CIV Smart Technology](https://img.shields.io/badge/CIV-Smart_Technology-0078D4?style=for-the-badge)](https://civ-smarttechnology.nl)

---

> *"Als docent is het niet mijn taak om kopietjes van mezelf te maken — het doel is studenten opleiden die zelfstandig, nieuwsgierig en creatief complexe technische uitdagingen oplossen."*

---

</div>

## 👨‍🏫 About Me & My Work

I am an ICT educator and teacher-researcher (*docent-onderzoeker*) at **CIV Smart Technology** and **mboRijnland**, based at Leiden and the **Dutch Innovation Park** in Zoetermeer. 

My journey into technology wasn't traditional: starting as an automotive technician, working in defense, and moving through system and application management before discovering my true passion in education. This hands-on, practical background shapes how I teach and build: **no theoretical fluff, but real hardware, real networks, and real security challenges.**

Today, I focus on bridging the gap between vocational education (MBO), applied sciences (HBO), and the tech industry by creating real-world living labs and open-source tooling:

- 🌉 **OT/ICS Security & "Hack the Bridge":** Guiding students in the **Cyber Security Living Lab (CSyLL)** using physical scale models (e.g., the Botlek bridge with Siemens PLCs) to run authentic Red Team vs. Blue Team scenarios, bridging Information Technology (IT) and Operational Technology (OT).
- 🛡️ **System Hardening & CIS Benchmarks:** Designing and maintaining automated baseline audit tools and modular lab curriculum for Windows Server 2025 and Windows 11 endpoint security.
- 🤖 **AI & Smart Industry Research:** Investigating practical AI applications in education, developing learning pathways for AI literacy, and exploring LLM-assisted security analysis and automated remediation.
- 🤝 **Community & Ecosystem:** Collaborating closely with industry partners (such as Siemens), The Hague University of Applied Sciences (HHS), and regional tech communities to empower the next generation of cybersecurity craftsmen.

---

## 🛠️ Educational & Technical Toolkit

| Domain | Focus & Tools |
| :--- | :--- |
| **Systems & Tooling (Rust)** | Rust (Tokio Async, Ratatui TUI, Crossterm, PKCE OAuth, Cross-Platform Binaries) |
| **Cybersecurity & Hardening** | CIS Benchmarks L1/L2, Windows Server 2025, Windows 11 Hardening, SecEdit, Audit Logging, UAC, BitLocker |
| **OT & Industrial Control (ICS)**| Siemens S7 PLCs, Snap7, SCADA/PLC simulation, Industrial Telemetry, Blue Team SOC defense |
| **Automation & Scripting** | PowerShell 5.1/7+ (Hardening modules), Python (SOC & Telemetry), Bash, Shell scripting |
| **Infrastructure & Labs** | VMware ESXi / Workstation, Proxmox, Active Directory, Docker, Docker Compose, Linux (Debian, Ubuntu) |
| **Applied AI & Telemetry** | OpenAI API integrations, Structured LLM JSON extraction, Telemetry anomaly detection, AI in Education |
| **Didactics & Collaboration** | Living Labs (CSyLL), Red Team / Blue Team simulations, Continuous learning tracks (MBO - HBO) |

---

## 🚀 Featured Open Source & Educational Projects

### 📻 [Sub-1K Radio (`sub1k`)](https://github.com/fabjan4u/sub1k)
> **Terminal player & crate-digging engine in Rust to rescue indie artists from Spotify's <1000 stream demonetization threshold.**  
> Built with Rust, Tokio, Ratatui (TUI), and the Spotify Web API (PKCE OAuth):
> - **Underdog Discovery ("Crate Digger"):** Digs up truly obscure indie tracks using popularity filters (`popularity <= 3`), hipster tags, and continuous auto-replenishment.
> - **Smart Boost Mode:** Delivers legitimate, fraud-safe stream credits (40–60s randomized jitter) to dozens of underground artists while scanning music.
> - **DJ-Style Crossfade:** Smooth volume fade-outs and fade-ins for seamless transitions between tracks.
> - **Impact Tracking & Connect Control:** Persistently records rescued songs locally (`rescued_stats.json`) and controls active Spotify Connect players with zero latency.
> - **Cross-Platform:** Ships with automated GitHub Actions CI/CD releasing optimized binaries for Linux, macOS, and Windows.

### 🔒 [CIS Windows Server 2025 & 11 Hardening Suite](https://github.com/fabjan4u/cis-hardening-suite)
> **Automated CIS Benchmark compliance, baseline auditing, and security reporting engine.**
> Built for systems administrators, educators, and students to audit and harden server environments:
> - Full automated audit against CIS Level 1 and Level 2 baselines.
> - Detailed reporting on password policies, UAC, SMBv1/v2 deprecation, and advanced audit logs.
> - Clear remediation guidance designed to turn complex security baselines into teachable moments.

### 🌉 [OT/ICS Threat & SOC Simulator ("Hack the Bridge")](https://github.com/fabjan4u/hack-the-bridge-soc)
> **Industrial Control Systems (ICS) Blue Team monitoring dashboard and PLC simulation environment.**
> Built as the digital backbone for the *Hack the Bridge* project in the Cyber Security Living Lab:
> - Real-time state telemetry from physical & simulated Siemens PLCs (RUN, STOP, ERROR, Speed, Temp).
> - Live incident intake API for student sensor scripts and defensive alerting.
> - Provides an accessible entry point for students to master Operational Technology security.

### 🕵️‍♂️ [Anonymous WebRTC P2P Chat](https://github.com/fabjan4u/anonieme-chat)
> **A hardened, anonymous, zero-application-log Peer-to-Peer chat application.**
> Built with WebRTC, React, and Node.js. Upgraded with ephemeral key exchange and transport-layer hardening:
> - **Ephemeral ECDH (P-256) + HKDF Signaling:** Uses the Web Crypto API (per-room salted PBKDF2 + ECDH P-256 + AES-GCM) to encrypt signaling and hide room IDs before leaving the browser.
> - **Strict IP-Leak Prevention:** Public STUN servers are stripped out; WebRTC is forced into `relay` mode with configurable self-hosted `coturn` HMAC credentials (`/turn-config`).
> - **DTLS-Fingerprint SAS Verification:** Short Authentication Strings computed from both peers' actual WebRTC DTLS certificates allow users to detect active MITM attacks.
> - **WebSocket & Room Hardening:** Per-socket token-bucket rate limiting, 64 KB payload caps, strict 2-peer room cap, and zero application logging.
> - **Live Demo:** Test the live application at [anonieme-chat.onrender.com](https://anonieme-chat.onrender.com)

### 🛑 [Vergeet Mij! (AVG/GDPR)](https://github.com/fabjan4u/vergeet-mij)
> **100% Client-side GDPR / AVG data deletion, access, and objection request generator.**
> Empowers citizens and consumers to exercise their fundamental digital privacy rights under European law (Art. 17, 15, and 21 GDPR):
> - **100% Client-Side Privacy:** Zero telemetry, no cloud servers, and no tracking. All personal details strictly remain in the user's local browser.
> - **Direct DPO Directory:** Pre-loaded with official Data Protection Officer contacts for 35+ major Dutch and international companies (plus custom entries).
> - **Statutory 30-Day Calendar Deadlines:** One-click generation of `.ics` calendar appointments and Google Calendar links with direct links to the *Autoriteit Persoonsgegevens* (AP) for non-compliance enforcement.
> - **One-Click Execution:** Instant dispatch via `mailto:`, clipboard export, and `.txt` download.
> - **Live Application:** [fabjan4u.github.io/vergeet-mij](https://fabjan4u.github.io/vergeet-mij/)

### 🌳 [SchaduwRadar / CoolWalk (Hittegolf Routeplanner)](https://github.com/fabjan4u/SchaduwRadar)
> **Real-time solar geometry and shade pedestrian route planner for urban heatwaves.**
> Protects vulnerable citizens, pedestrians, and pets against dangerous 55°C+ urban asphalt and heat stress:
> - **Solar Physics & Shade Routing:** Computes exact NOAA sun azimuth and elevation to calculate street-level building and tree shade.
> - **Green Urban Corridors:** Integrates OpenStreetMap, Overpass API, and OSRM to guide walkers through public parks, tree-lined corridors, and shaded street sides (up to 90% shade and ~20°C cooler ground).
> - **Dog Paw Safety & Thermal Buffer:** Monitors pavement temperature and models asphalt thermal mass retention to prevent pet paw burns (7-second rule).
> - **Zero Commercial APIs:** 100% open-data driven using OpenStreetMap, Overpass, and Open-Meteo.
> - **Live Application:** [fabjan4u.github.io/SchaduwRadar](https://fabjan4u.github.io/SchaduwRadar/)

---

## 📊 Activity & Analytics

<div align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=fabjan4u&show_icons=true&theme=dark&hide_border=true&count_private=true" alt="Fabian's GitHub Stats" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=fabjan4u&layout=compact&theme=dark&hide_border=true" alt="Top Languages" />
</div>

---

<div align="center">
  <sub>Bridging craftsmanship, cybersecurity, and open-source education. Always open for knowledge sharing and collaboration!</sub>
</div>
