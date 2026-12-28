<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:161b22,100:1f6feb&height=200&section=header&text=Shaurya%20Agrawal&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20%26%20Distributed%20Systems%20Engineer%20%7C%20Open-Source%20%26%20GSoC%20Aspirant&descSize=15&descColor=c9d1d9&descAlignY=61&animation=fadeIn" alt="Shaurya Agrawal Header Banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=720&lines=Software+Developer+%40+Apisomi+%28React+%C2%B7+Next.js+%C2%B7+TypeScript%29;Built+RelayFlow+%E2%80%94+Distributed+DAG+%26+Webhook+Engine;3x+Hackathon+Winner+%C2%B7+CodeChef+3%E2%98%85+%C2%B7+Azure+AZ-900+Certified" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shaurya-agrawal-13a4b532b" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://shaurya-portfolio-5cw4.onrender.com/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://relayflow-woad.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/RelayFlow%20Live-1F6FEB?style=for-the-badge&logo=vercel&logoColor=white" alt="RelayFlow Live" />
  </a>
  <a href="mailto:shauryagrawq@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/CodeChef-3%E2%98%85%20(46%20Contests)-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef 3 Star" />
  <img src="https://komarev.com/ghpvc/?username=Shaurya-agrawal782&label=Profile%20Views&color=1F6FEB&style=for-the-badge" alt="Profile Views" />
</p>

---

## Engineering Profile & Open-Source Readiness

I am a **Full-Stack & Distributed Systems Engineer** and **B.Tech CSE (AI/ML)** undergraduate at **TIT Bhopal** (`CGPA: 8.33/10`), currently building production client applications as a **Software Developer (Contract) at Apisomi**. I focus on **type-safe monorepos, fault-tolerant backend infrastructure, clean UI architecture, and automated testing**.

| Engineering Pillar | Concrete Evidence in Production & Code |
| :--- | :--- |
| **Systems & Algorithms** | Designed **RelayFlow** using Kahn's DAG cycle detection, atomic Redis Lua token buckets, sliding-window circuit breakers, idempotent ingestion, and partial DLQ replay |
| **Testing, CI & Benchmarks** | Ships with **GitHub Actions CI**, **51 Vitest unit + integration tests** across 11 suites, Jest/RTL, and **`k6` load/chaos benchmarks** (`0.00%` fail rate at `519 req/s`) |
| **Production Team Delivery** | Delivering client-facing React, Next.js & TypeScript products in a **7-member engineering team at Apisomi** — from spec breakdown to SEO, debugging, and deployment |
| **Mentorship & Grit** | **Java Instructor** at TIT Coding Club (`20+` students), **CodeChef 3★** (`46` rated contests, `100-day` streak), **3x Hackathon Winner**, and **6x Finalist** |

---

## Flagship Engineering Spotlight

### RelayFlow — Distributed Webhook & DAG Workflow Execution Engine · [`Live Workbench`](https://relayflow-woad.vercel.app) · [`GitHub`](https://github.com/Shaurya-agrawal782/RelayFlow) · [`Benchmarks`](https://github.com/Shaurya-agrawal782/RelayFlow/blob/main/benchmarks/RESULTS.md)

[![RelayFlow CI](https://github.com/Shaurya-agrawal782/RelayFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/Shaurya-agrawal782/RelayFlow/actions/workflows/ci.yml)

`TypeScript 5.8 Monorepo` · `Fastify 5` · `BullMQ` · `Redis 7 (Lua)` · `PostgreSQL 16 (Prisma 6)` · `Next.js 15` · `React Flow` · `WebSockets` · `Docker`

RelayFlow bridges raw fire-and-forget webhook queues and heavyweight enterprise orchestrators in a unified `pnpm` monorepo (`apps/web`, `apps/api`, `apps/worker`, `packages/shared`, `packages/db`):

- **Zero-Duplicate Atomic Ingestion:** Redis fast-path (`rf:idem:res:{workflowId}:{key}`) paired with PostgreSQL composite unique constraints (`@@unique([workflowId, idempotencyKey])`, `P2002` recovery) and deterministic BullMQ `jobId`s eliminate race duplicates under ingestion storms.
- **DAG Validation & Redis Lua Execution:** Authoring enforces **Kahn's algorithm cycle rejection (`400 INVALID_DAG`)**; runtime progression runs atomic Redis Lua state transitions (`completeRelayFlowNode`), skipped-branch propagation, and distributed per-host token-bucket throttling (`tokenBucket.lua`).
- **Circuit Breakers, DLQ Partial Replay & Reconciler:** Implements sliding-window per-host circuit breakers (`CLOSED → OPEN → HALF_OPEN`), Full-Jitter exponential backoff, strict partial replay from `failedNodeKey` (never re-running upstream nodes), and a Redis NX-locked stuck-run reconciler sweeper.
- **Defense-in-Depth Security & Live Telemetry:** Outbound **SSRF shield** (`redirect: 'manual'`, private IP/DNS-rebinding protection), **HMAC-SHA256** signed payloads (`X-RelayFlow-Sig`), `scrypt` + `HS256` JWT + SHA-256 scoped API tokens (`rf_tok_*` with RBAC), and real-time **WebSocket Trace Waterfalls**.

| Verified `k6` & Reliability Metric | Measured Result (`benchmarks/RESULTS.md`) |
| :--- | :--- |
| **Idempotency Storm (`40` VUs, `1,000` reqs / `10` keys)** | **`519.23 req/s`** · `p95 121.97 ms` · `10` created · `990` deduplicated · **`0` DB duplicates** |
| **Multi-Worker Scale-Out (`4` workers, `40` slots)** | **`4,568 runs/min` (`9,137 jobs/min`)** · **`0.00%` error rate** across `3,786` requests |
| **Circuit Breaker Trip & Auto-Recovery** | Tripped **`OPEN` in `933 ms`** under `100%` fault injection → recovered **`CLOSED` in `14,561 ms`** |
| **Automated Test & CI Coverage** | **`51` Vitest unit & integration tests** across **`11` suites** + GitHub Actions CI + production smoke harness |

---

## Selected Full-Stack & AI Platforms

### CivicTrust AI — Smart Citizen Grievance Platform · [`Live`](https://civictrust-app.onrender.com) · [`GitHub`](https://github.com/Shaurya-agrawal782/CivicTrust-AI)
`React 19` · `Node.js` · `Express.js` · `MongoDB` · `Gemini 1.5 Flash` · `Leaflet` · `Recharts` · `JWT`

- Built **3 role-based dashboards** (`citizen`, `department`, `admin`) over **25+ REST endpoints** and **5 modules** on a shared component library.
- Engineered a Leaflet hotspot map command centre, Recharts analytics, QR-zone intake, and **Gemini 1.5 Flash** classification/routing with deterministic keyword fallback so AI downtime never blocks intake.

### IQAC Management System — Accreditation & Reporting Platform · [`Live`](https://iqac-rho.vercel.app) · [`GitHub`](https://github.com/Shaurya-agrawal782/IQAC)
`React 18` · `Node.js` · `Express.js` · `MongoDB` · `Mistral LLM` · `JWT` · `RBAC` · `PDFKit` · `ExcelJS`

- Architected **4 distinct role-based interfaces** (`IQAC admin`, `HOD`, `faculty`, `student`) backed by **9 REST route modules**, **50+ endpoints**, and **18 Mongoose schemas** with JWT & RBAC.
- Added **Mistral LLM** natural-language search, student risk prediction, and automated PDF/Excel report generation for NAAC/NBA accreditation evidence.

| Additional Shipped Projects | Stack | Links |
| :--- | :--- | :--- |
| **ChoicePilot** — Explainable engineering counselling & route-comparison atlas | `TypeScript` · `React` · `Next.js` | [`Live`](https://choice-pilot.vercel.app) · [`GitHub`](https://github.com/Shaurya-agrawal782/ChoicePilot) |
| **DisasterConnect** — Real-time event crowd heatmap & emergency coordination platform | `JavaScript` · `Node.js` · `MongoDB` | [`Live`](https://disaster-connect-iota.vercel.app) · [`GitHub`](https://github.com/Shaurya-agrawal782/DisasterConnect) |

---

## Work Experience

### Software Developer (Contract) · Apisomi
*Remote · Aug 2026 – Present*

- Build client-facing web interfaces across **3 projects** as part of a **7-member engineering team**, owning features from requirement breakdown through production deployment.
- Develop responsive, component-driven UIs in **React** and **Next.js**, wiring them to REST APIs and shared application state across the stack.
- Translate design requirements into production-ready screens and debug issues end to end across the browser, API, and data layers.

### Web Development Intern · Apisomi
*Remote · Jul 2026 – Oct 2026*

- Built the official website for **Craving Digital**, translating design requirements into a responsive, user-focused web experience.
- Delivered a client-facing website for a **large enterprise client (under NDA)**, implementing responsive UI and functional requirements end to end.
- Used **React / Next.js** and **TypeScript** to integrate APIs, optimize page speed and SEO, and deploy production-ready apps with the team.

---

## Technical Arsenal

| Domain | Technologies & Engineering Practices |
| :--- | :--- |
| **Languages & Core CS** | `TypeScript` · `JavaScript (ES6+)` · `Java` · `SQL` · `Lua` · `Data Structures & Algorithms` · `OO Design` |
| **Frontend & UI Systems** | `React.js (18/19)` · `Next.js (15)` · `React Flow` · `Tailwind CSS` · `Bootstrap` · `GSAP` · `Framer Motion` · `HTML5/CSS3` |
| **Backend & Distributed Infra** | `Node.js` · `Fastify` · `Express.js` · `BullMQ` · `Redis` · `WebSockets` · `REST APIs` · `JWT` · `RBAC` · `HMAC-SHA256` · `SSRF Defense` |
| **Databases & AI Integration** | `PostgreSQL` · `Prisma` · `MongoDB` · `Mongoose` · `Gemini API` · `Mistral (Ollama)` · `Sentiment Analysis` |
| **Testing, CI & DevOps** | `Vitest` · `Jest` · `React Testing Library` · `k6` · `Docker` · `GitHub Actions` · `pnpm Monorepos` · `Git` · `Vercel` · `Render` |

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,java,postgres,redis,mongodb,mysql,prisma,lua" alt="Languages, Databases and Caching" /><br />
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,nodejs,express,fastify,vitest,jest,vite" alt="Frameworks and Testing" /><br />
  <img src="https://skillicons.dev/icons?i=docker,githubactions,linux,azure,git,github,postman,vercel,vscode" alt="DevOps, Cloud and Tooling" />
</p>

---

## Honors, Leadership & Certifications

- **3x Hackathon Winner** *(including **Winner — MLH Hack Days 2.0** solo MVP & **Runner-up — BGI National-Level Hackathon**, INR 12,000 prize)*
- **Best UI/UX Award** — *LNCT Battle of Build Hackathon*
- **6x Hackathon & Tech Contest Finalist** *(including **IdeaForge & IdeaThon** top selection among 200+ participants)*
- **CodeChef 3★** — Active competitive programmer across **46 rated contests** with a **100-day daily problem-solving streak**
- **Java Instructor · Coding Club, TIT** — Mentored **20+ students** in Java fundamentals and problem-solving

| Certifications & Education | Issuer / Institution | Year |
| :--- | :--- | :--- |
| **Microsoft Azure Fundamentals (AZ-900)** | Microsoft | 2026 |
| **Career Essentials in Generative AI** | Microsoft | 2025 |
| **Google Gemini Student Developer** | Google | 2025 |
| **Red Hat Linux Fundamentals** | Red Hat | 2025 |
| **B.Tech in CSE (AI/ML Specialization) · CGPA: 8.33 / 10** | Technocrats Institute of Technology (TIT), Bhopal | 2024 – 2028 |

---

## GitHub Engineering Metrics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Shaurya-agrawal782&theme=github_dark" alt="Shaurya Agrawal GitHub Profile Summary" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Shaurya-agrawal782&theme=github_dark" height="200" alt="Shaurya Agrawal GitHub Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Shaurya-agrawal782&theme=github_dark" height="200" alt="Most Commit Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Shaurya-agrawal782&theme=github-dark&hide_border=true" height="190" alt="Shaurya Agrawal GitHub Streak" />
</p>

---

<h3 align="center">Open to GSoC, Open-Source Collaborations & Full-Stack / Systems Roles</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shaurya-agrawal-13a4b532b" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Shaurya%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://shaurya-portfolio-5cw4.onrender.com/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit%20Site-6D28D9?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://github.com/Shaurya-agrawal782/RelayFlow" target="_blank">
    <img src="https://img.shields.io/badge/Flagship%20Project-RelayFlow-1F6FEB?style=for-the-badge&logo=github&logoColor=white" alt="RelayFlow" />
  </a>
  <a href="mailto:shauryagrawq@gmail.com">
    <img src="https://img.shields.io/badge/Email-shauryagrawq%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,45:161b22,100:0d1117&height=100&section=footer" alt="Footer Wave" />
</p>
