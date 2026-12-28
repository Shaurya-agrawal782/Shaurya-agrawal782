<p align="center">
  <img src="./assets/header.svg" alt="Shaurya Agrawal — Software Developer" />
</p>

<p align="center">
  <a href="https://shaurya-portfolio-5cw4.onrender.com/">Portfolio</a>
  &nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/shaurya-agrawal-13a4b532b">LinkedIn</a>
  &nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="https://relayflow-woad.vercel.app">RelayFlow</a>
  &nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="mailto:shauryagrawq@gmail.com">shauryagrawq@gmail.com</a>
</p>

---

I'm a software developer and computer science student in Bhopal, currently working contract at Apisomi where I build client-facing React and Next.js applications. Outside of client work, I spend most of my time on backend infrastructure, distributed workflows, and type-safe web systems.

Lately I've been focused on [RelayFlow](https://github.com/Shaurya-agrawal782/RelayFlow), a distributed webhook and DAG execution engine I built to test idempotency, Lua rate limiting, and circuit breakers under load. I'm preparing for GSoC open-source contributions and open to full-stack or backend engineering roles.

## Projects

### [RelayFlow](https://github.com/Shaurya-agrawal782/RelayFlow)
*Distributed webhook and DAG workflow execution engine* — [Live Workbench](https://relayflow-woad.vercel.app) · [Benchmarks](https://github.com/Shaurya-agrawal782/RelayFlow/blob/main/benchmarks/RESULTS.md) · [CI](https://github.com/Shaurya-agrawal782/RelayFlow/actions/workflows/ci.yml)

A `pnpm` TypeScript monorepo (`Fastify`, `BullMQ`, `Redis Lua`, `PostgreSQL`, `Prisma`, `Next.js`, `React Flow`) exploring reliable event orchestration. Workflow authoring rejects cycles via Kahn's algorithm; workers enforce Redis + Postgres idempotency keys, per-host token-bucket throttling, sliding-window circuit breakers (`CLOSED` → `OPEN` → `HALF_OPEN`), partial DLQ replay from the failed node, outbound SSRF/HMAC-SHA256 guards, and WebSocket execution waterfalls.

Verified with 51 Vitest unit and integration tests across 11 suites and Dockerized `k6` load tests (519 req/s idempotency storm with 0 DB duplicates across 1,000 requests; 9,137 jobs/min across 4 workers at 0.00% failure; 933 ms circuit trip to 14.5 s recovery).

### [CivicTrust AI](https://github.com/Shaurya-agrawal782/CivicTrust-AI)
*Citizen grievance classification and routing platform* — [Live](https://civictrust-app.onrender.com)

Built three role-based portals (citizen, department, admin) over 25+ REST endpoints with React 19, Node.js, Express, and MongoDB. Combines a Leaflet hotspot map, QR-zone intake, Recharts analytics, and Gemini 1.5 Flash routing backed by deterministic keyword fallback so intake keeps running during AI downtime.

### [IQAC Management System](https://github.com/Shaurya-agrawal782/IQAC)
*Institutional accreditation and reporting suite* — [Live](https://iqac-rho.vercel.app)

Architected four role-based interfaces (IQAC admin, HOD, faculty, student) backed by 9 REST modules, 50+ endpoints, and 18 Mongoose schemas with JWT and RBAC. Integrates Mistral natural-language search, student risk prediction, and automated PDFKit/ExcelJS reporting for NAAC/NBA documentation.

Also shipped: [ChoicePilot](https://github.com/Shaurya-agrawal782/ChoicePilot) (TypeScript engineering counselling & route comparison tool · [Live](https://choice-pilot.vercel.app)) and [DisasterConnect](https://github.com/Shaurya-agrawal782/DisasterConnect) (crowd safety heatmap & dispatch platform · [Live](https://disaster-connect-iota.vercel.app)).

## Experience

**Apisomi** — Software Developer (Contract), *Aug 2026 – Present (Remote)*  
Building client-facing web interfaces across three projects in a 7-member engineering team, owning features from requirement breakdown through production deployment and debugging across React, Next.js, REST APIs, and the data layer.

**Apisomi** — Web Development Intern, *Jul 2026 – Oct 2026 (Remote)*  
Built the official website for Craving Digital and shipped an enterprise client web application (NDA) using React, Next.js, and TypeScript with focus on API integration, page speed, and SEO.

## Stack

| Area | Tools |
| :--- | :--- |
| Languages | TypeScript, JavaScript (ES6+), Java, SQL, Lua |
| Frontend | React 18/19, Next.js 15, React Flow, Tailwind CSS, Framer Motion, GSAP |
| Backend & Data | Node.js, Fastify, Express.js, BullMQ, Redis, PostgreSQL, Prisma, MongoDB, WebSockets |
| Testing & Infra | Vitest, Jest, React Testing Library, k6, Docker, GitHub Actions, pnpm, Linux |

## Background

- **Education:** B.Tech in Computer Science & Engineering (AI/ML), Technocrats Institute of Technology, Bhopal (2024–2028, 8.33 CGPA).
- **Competitions & Teaching:** 3x hackathon winner (including MLH Hack Days 2.0 and runner-up at BGI National-Level Hackathon) and 6x finalist; Best UI/UX Award at LNCT Battle of Build; CodeChef 3★ across 46 rated contests (100-day streak); taught Java fundamentals to 20+ students at TIT Coding Club.
- **Certifications:** Microsoft Azure Fundamentals (AZ-900), Microsoft Generative AI Essentials, Google Gemini Student Developer, Red Hat Linux Fundamentals.

---

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Shaurya-agrawal782&theme=github_dark" height="190" alt="GitHub Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Shaurya-agrawal782&theme=github_dark" height="190" alt="Top Languages" />
</p>
