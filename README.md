# Victor Hugo

**Full-Stack Software Engineer** — 5+ years building web and mobile products for fintechs and global enterprise platforms.

Currently at **PowerComm**, on a platform used by Globo, B3, Azul, CNN, Dasa, C&A and Embraer — operating in **28+ countries**, reaching **600k+ employees monthly**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-hdgomes/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-website-five-kappa-76.vercel.app)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:victor.hgomes2002@gmail.com)

---

## Featured Projects

Each one has a README that explains how it is built, and most have a live demo.

### [Gestão ERP + CRM](https://github.com/victor-hdgomes/gestao-erp-crm) · [live](https://gestao-erp-crm.vercel.app)

Business management system in production: ERP (financials, sales, services) and CRM
(Kanban) on one auth and one database, with payment collection running end to end
without anyone typing a number in.

**The architectural rule:** the ERP is the single source of financial truth, and the
boundary to everything else is the REST API — *never* the database. The automation
layer runs on a separate VPS and cannot touch the ERP's PostgreSQL, so business rules
(instalment sums, allocation balance, contract status) exist in exactly one place.
What the UI refuses, the API refuses.

```
Vercel (Next.js app)  ·  Supabase (Postgres)  ·  Hostinger VPS (n8n + Evolution API)
                                   │
   customer pays → Mercado Pago webhook → n8n → ERP → WhatsApp confirmation
```

- **A payment becomes revenue only after the backend re-queries Mercado Pago and sees `approved`** — never because a notification arrived or the customer landed on a success URL. The webhook is a hint to go check, not a fact.
- **Two independent anti-replay nets:** HMAC `x-signature` validation plus an `Idempotency-Key` header, and a unique index on `(externalProvider, externalId)` that answers `409`. Either one halts the flow *before* the customer is messaged, so the confirmation sends exactly once.
- **Integration credentials are AES-256-GCM encrypted** under an infrastructure-held master key, stored as `v1.<iv>.<authTag>.<ciphertext>`, never returned whole by the API; the audit log records *that* a secret changed, never its contents.
- **Leona Flow API:** Bearer tokens compared in constant time, 60 req/min, every call recorded with payload, response and retry count. Contract published at `/api/v1/openapi.json`.
- 74 tests in Vitest — unit plus integration against a real PostgreSQL.

`Next.js 16` `TypeScript (strict, no any)` `Prisma 7` `PostgreSQL` `n8n` `Mercado Pago` `Vitest` `dnd-kit`

### [Sala de Jogos](https://github.com/victor-hdgomes/game-night) · [live](https://game-night-plum-delta.vercel.app)
Party games for one phone — plus an online mode where a room code and QR put everyone
on their own device. Full match flow, configurable scoring, and state persisted so a
reload never loses the scoreboard.
`Next.js 16` `TypeScript` `shadcn/ui` `Tailwind v4` `realtime rooms`

### [Shape Tracker](https://github.com/victor-hdgomes/workout)
Multi-user training and diet tracker. Each person builds their own editable plan and
follows weight, bioimpedance and workout progress on charts.
`Next.js 16` `Supabase` `Recharts` `next-intl`

---

## 3D & Motion on the Web

Real-time WebGL in the browser — scroll-driven scenes, physics and GSAP choreography.

### [3D Scrolling Portfolio](https://github.com/victor-hdgomes/scrolling-animation) · [live](https://scrolling-animation-eight.vercel.app)
A three-floor house that assembles itself as the page scrolls: the camera climbs while
the office rotates and each floor slides into place. A paused GSAP timeline is scrubbed
frame by frame from the scroll offset — wrapped in `gsap.context()` so React
StrictMode's double mount doesn't bake displaced values into the animation targets.
`React Three Fiber` `three.js` `GSAP` `Vite` `Tailwind v4`

### [Fizzi](https://github.com/victor-hdgomes/fizzi) · [live](https://fizzi-teal.vercel.app)
A soda can as a real 3D object: it floats, tumbles, sky-dives across the page and
changes flavour, all driven by scroll. One fixed `<Canvas>` serves the entire site
through drei's `View` — a single WebGL context instead of one per section — and each
page section is a Prismic slice pairing its DOM with its own 3D scene.
`React Three Fiber` `three.js` `GSAP + ScrollTrigger` `Next.js` `Zustand` `Prismic`

---

### [MongoDB User Group — talk](https://github.com/victor-hdgomes/palestra-mug-ia) · [deck](https://palestra-mug-ia.vercel.app)
How companies actually use AI today, from the hiring funnel to the revenue line. Given at
**Data & AI in Practice**, MUG Brasília. 56 slides as a self-contained web deck — no slide
tool, just HTML, CSS and JS, with a live raffle built in and every figure carrying its source.
`vanilla JS` `talk` `community`

---

**Also worth a look:** [Simulado AZ-104](https://github.com/victor-hdgomes/az-104) ([live](https://az-104-phi.vercel.app)) — 221-question Azure Administrator practice exam in Brazilian Portuguese, single page, zero dependencies.

---

## What I've Shipped

- Financial systems that processed **BRL 8B+** in transfers in a single semester
- Migrated workloads from Azure Batch to Azure Functions — **~75% faster execution**
- Led a mobile architecture migration (class → function components) on apps with **100k+ downloads**
- Speaker at **Campus Party Brasil 2025** and **Campus Party Goiás 5**

---

## Tech

**Languages & Frameworks**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Data & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Experience

| Company | Role | Period | Scope |
|---------|------|--------|-------|
| **PowerComm** | Full-Stack Engineer | Nov 2025 – present | Global platform, 28+ countries, 600k+ users/month |
| **Frotabank** | Full-Stack Engineer | Jun 2023 – Dec 2025 | BRL 8B+ processed, apps with 100k+ downloads |
| **Code Crafters Company** | Software Engineer / PM | Sep 2021 – Sep 2025 | End-to-end product lifecycle |

## Education & Certifications

- **Postgraduate** — Cross-Platform Mobile App Development (2024)
- **Postgraduate** — Software Engineering (2023)
- **Bachelor's** — Systems Analysis and Development, UCB (2022)
- **Microsoft Certified** — Azure Data Fundamentals (DP-900), 2026 · Azure Fundamentals (AZ-900), 2025

**Languages:** Portuguese (native) · English (fluent) · Spanish (fluent)
