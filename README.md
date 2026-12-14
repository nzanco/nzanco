## Nikolaj Sankov

Informatik B.Sc. student at **TU Berlin**. I design and ship full-stack web applications
that real businesses run on — mostly **Next.js, TypeScript, PostgreSQL** and **Prisma**,
deployed on Vercel.


---

### Selected work

#### XStudio — booking platform for a Berlin barber studio
**[xstudio-zyron.vercel.app](https://xstudio-zyron.vercel.app)** · solo project · 305 commits

A production booking system, built end to end:

- Multilingual public site and booking flow (**DE / EN / RU**) with localized routing
- Customer account area and a full admin application — calendar, appointments,
  customers, barbers, services, settings
- Authentication and role authorization (Clerk + Prisma)
- Transactional email through a persisted **notification outbox with a retry worker**
- Durable **Clerk webhook processing**, replayable after failure
- Correct `Europe/Berlin` timezone handling across booking, calendar and admin
- Unit, database-backed, stress, security and browser test suites

`Next.js App Router` `TypeScript` `PostgreSQL` `Prisma` `Clerk` `Resend` `Playwright` `Docker`

---

#### Gorodex — directory of Russian-speaking service providers in Germany
**[gorodex.de](https://gorodex.de)** · live in production · with [@alexzanco](https://github.com/alexzanco) · 287 of my own commits

Berlin-first, SEO-driven directory of lawyers, doctors and tax advisors, with a
provider self-serve onboarding pipeline and an editorial blog/content system.

- Next.js App Router application in a **Turborepo monorepo**
- Provider claim and verification flow with OTP and document upload
- Curation tooling with duplicate detection and match grading
- Editorial content system with structured taxonomy
- Architecture documentation and written PRDs; **zero-warning ESLint policy**

`Next.js` `TypeScript` `Turborepo` `pnpm` `PostgreSQL` `Prisma` `MinIO` `Docker` `Vitest`

---

#### Neuronka — learning platform for the coding school I co-run
**[neuronka.de](https://www.neuronka.de)** · [platform](https://neuronka-platform-web.vercel.app) · with [@alexzanco](https://github.com/alexzanco) · 157 of my own commits

A browser-based lesson runner and homework surface replacing the printed worksheet.
Piloted with the autumn 2026 cohort.

- **Pyodide runtime** running Python in the browser, with an AST and
  namespace-based assertion engine for automatic exercise checking
- **17 task formats** built against a versioned capability manifest and
  JSON-Schema lesson-bundle contract
- Learner runner, progress summary and a teacher board
- MakeCode tracks for Minecraft Education (ages 8–10) and Arcade → Python (10–12)

`Next.js` `TypeScript` `Pyodide` `Python` `JSON Schema` `pnpm workspaces`

---

#### Multi-tenant booking platform for beauty businesses — in development
private repository · solo · 320+ commits · not yet deployed

Each business gets its own admin panel, calendar, staff and service setup, client
records and a themed public website with online booking. Clients book as guests, get a
confirmation email and manage their appointment through a private link. German and
English throughout, with a focus on tenant isolation and booking integrity.

- **Tenant isolation in the database:** every business table carries a business ID with
  PostgreSQL row-level security, and all queries run through one tenant transaction helper
- **Booking engine that cannot double-book:** availability is computed from staff
  schedules, locations, resources and processing time; appointments change only through
  booking commands
- **Host-based routing:** one app serves the admin (`app.`) and a themed site per
  business (`<slug>.`), with role-based access for five roles
- **One action wrapper for every mutation:** Zod validation, permission check, tenant
  transaction and audit entry
- **Strict time and money:** Temporal with per-location time zones and an injected
  clock; prices in integer minor units
- About **4,000 automated tests** (unit, integration, database, security) plus
  Playwright browser journeys

`Next.js` `React 19` `TypeScript` `PostgreSQL` `Drizzle` `Better Auth` `next-intl` `Zod` `Playwright` `Docker`

---

#### C&L Facility Management — client website
**[cl-fm-website2.vercel.app](https://cl-fm-website2.vercel.app)** · solo project · 189 commits

Bilingual (DE/EN) marketing site for a facility management company serving
Berlin and Brandenburg — custom design, SEO, and contact/enquiry forms.

`Next.js` `TypeScript` `i18n` `SEO`

---

### A note on my repositories

Most of my work lives in **private client repositories**, worked through pull requests
with written descriptions. The code isn't public because it belongs to
running businesses, but I'm glad to walk through any of it, or through specific pull
requests, on request.

---

### Also here

- **[Real-time person tracking](https://github.com/nzanco/Real-Time-Person-Tracking-and-Gate-Crossing-Detection)** — gate-crossing detection with YOLO and a custom tracker (Python)
- **[MakeCode Arcade](https://github.com/nzanco/makecode-arcade-ru-tutorials)** and **[Minecraft](https://github.com/nzanco/makecode-minecraft-ru-tasks)** translations — Russian lesson content loaded by the Neuronka platform

---

### Background

Alongside my studies I completed **1.425 teaching units** at Tel-Ran.de Berlin in
programming fundamentals, Java/Web/Mobile development, and **QA / test automation**
(Selenium WebDriver, PageObject, JUnit & TestNG, Maven, Jenkins, Jira).

📍 Berlin, Germany · 💼 open to Werkstudent roles
