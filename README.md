<p align="center">
  <img src="./assets/banner.svg" alt="Shaurya Agrawal — Software Developer" />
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

Software developer and CS undergraduate in Bhopal, building client-facing React and Next.js products at Apisomi alongside backend and distributed systems projects.

Most of my engineering time goes into reliable infrastructure — queues, idempotency, rate limiting, and type-safe monorepos — and I'm actively preparing for GSoC open-source work alongside full-stack and systems roles.

## Projects

### [RelayFlow](https://github.com/Shaurya-agrawal782/RelayFlow)
*Distributed webhook and DAG workflow execution engine* — [Live Workbench](https://relayflow-woad.vercel.app) · [Benchmarks](https://github.com/Shaurya-agrawal782/RelayFlow/blob/main/benchmarks/RESULTS.md) · [CI](https://github.com/Shaurya-agrawal782/RelayFlow/actions/workflows/ci.yml)

A `pnpm` TypeScript monorepo (`Fastify`, `BullMQ`, `Redis Lua`, `PostgreSQL`, `Prisma`, `Next.js`, `React Flow`) built to test reliable event delivery under load:

- Validates workflow graphs with Kahn's cycle detection and drives branch/join progression through atomic Redis Lua scripts.
- Enforces Redis + Postgres idempotency (`0` duplicates across a `1,000`-request `k6` storm at `519 req/s`), per-host token-bucket throttling, and sliding-window circuit breakers (`933 ms` trip to `14.6 s` recovery).
- Ships with partial DLQ replay from the failed node, SSRF and HMAC-SHA256 webhook verification, WebSocket trace waterfalls, and 51 Vitest tests across 11 suites in CI (`9,137 jobs/min` across 4 workers at `0.00%` failure).

<p align="center">
  <a href="https://relayflow-woad.vercel.app"><img src="https://raw.githubusercontent.com/Shaurya-agrawal782/RelayFlow/main/docs/assets/dag-studio.png" alt="RelayFlow DAG Studio — orders.ingest workflow with Kahn cycle guard" /></a>
  <br />
  <sub>DAG Studio — live Kahn cycle check, delivery policies, and node inspector (<a href="https://relayflow-woad.vercel.app">open workbench</a>)</sub>
</p>

<details>
  <summary>More workbench views: execution trace waterfall &amp; chaos simulator</summary>
  <br />
  <table>
    <tr>
      <td width="50%" valign="top"><a href="https://relayflow-woad.vercel.app"><img src="https://raw.githubusercontent.com/Shaurya-agrawal782/RelayFlow/main/docs/assets/trace-waterfall.png" alt="RelayFlow Execution Trace Waterfall" /></a></td>
      <td width="50%" valign="top"><a href="https://relayflow-woad.vercel.app"><img src="https://raw.githubusercontent.com/Shaurya-agrawal782/RelayFlow/main/docs/assets/chaos-simulator.png" alt="RelayFlow Chaos Simulator and Circuit Breaker Telemetry" /></a></td>
    </tr>
    <tr>
      <td align="center"><sub>Trace waterfall &amp; HMAC-SHA256 attempt inspector</sub></td>
      <td align="center"><sub>Chaos simulator &amp; circuit breaker state transitions</sub></td>
    </tr>
  </table>
</details>

### [CivicTrust AI](https://github.com/Shaurya-agrawal782/CivicTrust-AI)
*Citizen grievance classification and routing platform* — [Live](https://civictrust-app.onrender.com)

- Built three role-based portals (`citizen`, `department`, `admin`) over 25+ REST endpoints with React 19, Node.js, Express, and MongoDB.
- Combines Leaflet hotspot mapping, QR-zone intake, Recharts analytics, and Gemini 1.5 Flash routing backed by deterministic keyword fallback so intake never blocks during AI downtime.

### [IQAC Management System](https://github.com/Shaurya-agrawal782/IQAC)
*Institutional accreditation and reporting suite* — [Live](https://iqac-rho.vercel.app)

- Architected four role-based interfaces (`IQAC admin`, `HOD`, `faculty`, `student`) across 9 REST modules, 50+ endpoints, and 18 Mongoose schemas with JWT and RBAC.
- Integrates Mistral natural-language search, student risk prediction, and automated PDFKit/ExcelJS reporting for NAAC/NBA documentation.

| Also shipped | Stack | Links |
| :--- | :--- | :--- |
| **ChoicePilot** — Explainable engineering counselling & route comparison | `TypeScript` · `Next.js` · `React` | [Live](https://choice-pilot.vercel.app) · [Code](https://github.com/Shaurya-agrawal782/ChoicePilot) |
| **DisasterConnect** — Event crowd safety heatmap & emergency dispatch | `JavaScript` · `Node.js` · `MongoDB` | [Live](https://disaster-connect-iota.vercel.app) · [Code](https://github.com/Shaurya-agrawal782/DisasterConnect) |

## Experience

**Apisomi** — Software Developer (Contract), *Aug 2026 – Present (Remote)*
- Building client-facing web interfaces across three projects in a 7-member engineering team, owning features from requirements through production deployment.
- Wiring responsive React and Next.js interfaces to REST APIs and debugging end to end across browser, API, and data layers.

**Apisomi** — Web Development Intern, *Jul 2026 – Oct 2026 (Remote)*
- Built the official website for Craving Digital and delivered an enterprise client web application (under NDA) with React, Next.js, and TypeScript.
- Focused on clean API integration, page speed, SEO, and production rollouts.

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
