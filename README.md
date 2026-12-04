<h1>Hi, I'm Emin Bakhishli</h1>

**Full stack developer from Baku.** I build products end to end, from the database schema to the mobile app in someone's hand, and I ship them to real servers. I study Information Security at Baku Higher Oil School, so every product I build is secure by design. After hours I work on cryptography, machine learning and math.

<p>
  <a href="https://www.eminbaxishli.online/"><img src="https://img.shields.io/badge/Website-eminbaxishli.online-0f172a?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/emin-bakhishli-ba3746378/"><img src="https://img.shields.io/badge/LinkedIn-Emin%20Bakhishli-0a66c2?style=flat-square&logo=linkedin" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/CompTIA-Security%2B-c8202f?style=flat-square" alt="CompTIA Security+">
</p>

## Full stack development

I take an idea from a whiteboard to a deployed product: web console, mobile app, API, database, CI and the Linux box it runs on. Most of my projects below are live, with real users.

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,java,react,nextjs,vite,nodejs,fastapi,spring,postgres,sqlite,firebase,docker,nginx,linux,githubactions&perline=17" alt="Tech stack">
</p>

- **Front end:** React, Next.js, Vite, TypeScript, Tailwind
- **Mobile:** React Native and Expo, Android builds ready for Google Play
- **Back end:** FastAPI, Node.js, Spring Boot, REST, WebSockets, auth and RBAC
- **Data:** PostgreSQL with PostGIS, SQLite, Firebase, Prisma, SQLAlchemy
- **Ops:** Docker Compose, Caddy and nginx, Let's Encrypt, GitHub Actions, self-managed VPS deployments

## Secure by design (SSDLC)

I follow a **Secure Software Development Lifecycle** on everything I ship, not just on security projects:

- **Requirements:** security requirements and misuse cases written next to the user stories
- **Design:** threat modelling with data flow diagrams and STRIDE before any code
- **Implementation:** least privilege, parameterised queries, hashed secrets, rate limits, audit logs
- **Verification:** code review, SAST, dependency and secret scanning in CI, penetration testing of my own apps
- **Release and operations:** hardened servers, TLS everywhere, key rotation, responsible disclosure

Background: six months as a Cybersecurity Specialist and Researcher at **Kapital Bank**, CompTIA Security+, Google Cybersecurity certificate, and two high severity vulnerabilities found and disclosed at Teknofest.

## Cryptography

- Oblivious PRF (RFC 9497 VOPRF on P-256) with DLEQ zero-knowledge proofs, verified byte for byte against the RFC test vectors, used to link fraud data across banks without sharing customer IDs
- Hash collisions and the birthday bound, length extension attacks on naive MACs
- Classical and modern schemes from scratch: OTP, PRG, CPA-secure encryption, Diffie-Hellman, frequency analysis

## Machine learning

- Gradient boosting (XGBoost, LightGBM) for tabular prediction and risk scoring
- Fraud detection with IsolationForest, XGBoost and SHAP explanations, trained with federated learning (Flower)
- Computer vision with YOLO, from leaf disease detection to traffic-signal optimisation
- LLM agents and RAG, with prompt-injection defences in front of them

## Math

I am genuinely into math: discrete mathematics, number theory, probability and the algebra underneath cryptography. I competed in the Kangaroo international maths olympiad and in the national maths and physics olympiads.

## Competitions

I compete a lot, on my own and in teams, and I win often: international finals, national hackathons and startup competitions.

- Huawei ICT Competition: **national winner** in Azerbaijan, one of three students sent on to the international stage, then **3rd place** in the Middle East and Central Asia regional final (Network track)
- Teknofest 2026, Pardus Bug Detection: **2nd place**, two high severity vulnerabilities found and disclosed
- Teknofest 2026, Zero Waste (GEKAP): **5th place** with GÜS-DEDEKTİV
- Teknofest, Technology in Fighting Addiction: **Most Promising award** with ScreenLess, finalist in 2026 and 2027
- Teknofest 2026, Financial Technologies: finalist with two projects, SIGNA and Muhai
- AI in HealthCare Hackaton 2nd place
- Startup World Cup, Georgia: **top ten** with BestByte
- CulTech Hackathon 2026: **3rd place**
- İnsanyönümlü Şəhərlər (Sustainable Cities) Hackathon: **3rd place**
- IWISE 2025: **silver medal** with Agrowise
- AI4Cyber Hackathon, Holberton School: **2nd place**
- AI4Business Hackathon, Holberton School: **3rd place**
- Enactus startup competition: **3rd place**
- Greentech 2: **3rd place**
- Finalist at FICS International, the Cursor Hackathon and GencVizyon

A startup I built reached **23,000 users in its first 15 days**.

## Selected projects

| Project | What it is | Stack |
|---|---|---|
| [**Veritas**](https://github.com/eminroot/veritas) | Milestone-escrow donation platform: money moves only when the work is proven. Live prototype. | FastAPI, React, PostgreSQL + PostGIS |
| [**HarAI**](https://github.com/eminroot/HarAI) and [**CivicWave**](https://github.com/eminroot/civicwave) | Citizens photograph a street problem, Gemini classifies it, the district command center routes and tracks it. | Expo, Node.js, Firebase, Gemini |
| [**Muhai**](https://github.com/eminroot/muhai) | Self-hosted AI accounting OS for Turkish SMEs, OCR invoices and a RAG assistant. Teknofest finalist. | FastAPI, PostgreSQL, React, Docker |
| [**GÜS-DEDEKTİV**](https://github.com/eminroot/gus-dedektiv) | Decides which GEKAP declarations to audit first, with evidence and uncertainty. Teknofest 5th place. | FastAPI, React, ML |
| [**ScreenLess**](https://github.com/eminroot/screenless) | Kids app, parent dashboard and sync hub against screen addiction. Teknofest Most Promising award. | Expo, TypeScript, Node.js, SQLite |
| [**GreenPulse**](https://github.com/eminroot/greenpulse) | Greenhouse monitoring with an app, web panel and an ESP32-CAM + Raspberry Pi leaf node. Deployed. | Expo, Python, ESP32, Raspberry Pi |
| [**SmartTraffic Digital Twin**](https://github.com/eminroot/smarttraffic-digital-twin) | Tests adaptive traffic-light control against fixed timing before it touches a real road. | YOLOv8, Python |
| [**Pardus Erişim**](https://github.com/eminroot/pardus-erisim) and [**Pardus Clicky**](https://github.com/eminroot/pardus-clicky) | Eye and voice control for Pardus Linux, and a voice guide that clicks through the desktop for you. | PySide6, MediaPipe, Vosk, GNOME Shell |
| [**PromptGuard**](https://github.com/eminroot/promptguard) | Defense-in-depth proxy that detects prompt-injection kill chains in front of any LLM. | Python |
| [**Security Toolkit**](https://github.com/eminroot/security-toolkit) | Sixty blue-team and pentest utilities in Python and Bash. | Python, Bash |

