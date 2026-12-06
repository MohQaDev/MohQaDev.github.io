<style>
/* Print layout for static/MohammadAlQadi_CV.pdf (A4). Works with any Markdown-to-PDF tool that keeps raw HTML. */
@page { size: A4; margin: 10.5mm 12.5mm 10.5mm 12.5mm; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: "Segoe UI", "Noto Sans", "Helvetica Neue", Arial, sans-serif; font-size: 9.3pt; line-height: 1.34; color: #1d1d1f; margin: 0; padding: 0; max-width: none; }
a { color: #1a5fb4; text-decoration: none; }
h1 { font-size: 19.5pt; font-weight: 600; margin: 0 0 1pt 0; padding: 0; border: 0; color: #0f2b46; letter-spacing: 0.2pt; }
h1 + p { margin: 0 0 4.5pt 0; color: #444; font-size: 8.9pt; }
h2 { font-size: 10pt; font-weight: 700; text-transform: uppercase; letter-spacing: 0.9pt; color: #0f2b46; border: 0; border-bottom: 1.2px solid #0f2b46; margin: 7pt 0 2.5pt 0; padding: 0 0 1pt 0; break-after: avoid; page-break-after: avoid; }
h3 { display: flex; justify-content: space-between; align-items: baseline; gap: 8pt; font-size: 9.6pt; font-weight: 600; margin: 4.5pt 0 1pt 0; padding: 0; border: 0; break-after: avoid; page-break-after: avoid; }
h3 .when { font-weight: 400; font-style: italic; color: #555; font-size: 8.6pt; white-space: nowrap; }
p { margin: 0 0 2pt 0; }
ul { margin: 0 0 2pt 0; padding-left: 12pt; }
ul ul { margin-top: 1pt; padding-left: 11pt; }
li { margin: 0 0 1.2pt 0; }
li:not(:has(ul)) { break-inside: avoid; page-break-inside: avoid; }
li > p { margin: 0; }
code { font-family: "Cascadia Mono", Consolas, "DejaVu Sans Mono", monospace; font-size: 8.1pt; background: #f1f3f5; border-radius: 2px; padding: 0 2px; }
strong { font-weight: 600; }
.role { margin: 0 0 1.5pt 0; color: #333; font-style: italic; }
hr { display: none; }
</style>

# Mohammad Ayman Ghazi Al Qadi

Amman, Jordan · +962-79-767-8128 · [mohqa.dev@outlook.com](mailto:mohqa.dev@outlook.com) · [LinkedIn](https://www.linkedin.com/in/mohammad-al-qadi-a96643261) · [GitHub](https://github.com/MohQaDev) · [Portfolio: MohQaDev.github.io](https://MohQaDev.github.io/) · Age 22

Final-year Computer Science student (PSUT, ABET-accredited) and Digital Transformation Intern at UNRWA Headquarters. I build full-stack, cloud, and AI engineering systems end to end — from schema design to deployment — across Flutter, Node.js, PostgreSQL, Azure, Power Platform, GitHub Actions, and containerized RAG/agentic pipelines. A fast learner who picks up new stacks quickly and contributes from day one.

## Education

### Princess Sumaya University of Technology (PSUT) — B.Sc. Computer Science (ABET-accredited) <span class="when">Sep 2022 – expected Sep 2026 · Amman, Jordan</span>

Coursework: Data Analysis, Software Engineering, Operating Systems, Data Structures, Algorithms, AI, Software Development.

### Al-Rowad International Schools — IGCSE & A-Level (Tawjihi equivalency) <span class="when">Graduated 2022 · Riyadh, Saudi Arabia</span>

A-Levels in Physics, Mathematics, and Computer Science — Grade **A**; equated average **94.4%** (Jordanian Ministry of Education).

## Experience

### UNRWA Headquarters — Digital Transformation Intern <span class="when">Aug 2026 – Present · Amman, Jordan</span>

- **Serverless GitHub Enterprise platform — zero servers, zero databases, zero npm dependencies.** With dedicated server, database, and hosting support out of reach for an intern, designed and built a three-repository platform entirely from native GitHub building blocks: **Pages** (static HTML/JavaScript front ends), **Issues** (asynchronous request mailbox), **Actions** on self-hosted Linux runners (Node.js 20 built-ins only) as compute, **branch-locked environments and secrets** for credential isolation, and **Git** for configuration and audit history.
  - **Shared sign-in service:** OAuth + PKCE through a GitHub App with no backend and no client secret in the browser. Each tab seals its authorization code to a mailbox public key with **ECIES** (ECDH P-256, HKDF-SHA256, AES-256-GCM); a branch-locked workflow decrypts it, rejects requests older than 10 minutes, exchanges the code for an 8-hour user token (real-user check, refresh tokens discarded), and seals the reply to the tab's ephemeral key. Every dashboard runs on the user's own token, making the issue author a tamper-proof identity.
  - **Multi-approver ("AND") deployment approval gate:** One organization-wide dashboard for every pending approval, fixing GitHub's single-reviewer "OR" environments without chaining environments. A service-account required reviewer blocks bypass; pipelines open requests via a reusable composite action; a central JSON approvers config defines per-pipeline reviewers and teams with optional strict ordering. Enforces one-person-one-slot and turn order, then approves, rejects, or expires the waiting deployment via the API, keeping labeled bot-comment state as a full audit trail. Admin flow re-verifies the admin role, validates config on push, auto-grants/revokes approver access, and checks `performed_via_github_app` so pipelines can never forge votes or settings.
  - **Per-user Copilot usage & budget dashboard:** Self-service view of each developer's current-month Copilot credits (total and per model) against their personal USD budget, without exposing billing credentials or anyone else's data: read-only enterprise-billing GitHub App in a locked environment, identity bound to the issue author (10-second per-user cooldown), replies end-to-end encrypted (AES-256-GCM wrapped with a non-exportable per-tab **RSA-OAEP-2048** key), answered requests auto-deleted, strict Content Security Policy.
  - **Hardening across all three:** scripts pinned to `main` by commit SHA, only unedited `github-actions[bot]` comments trusted, self-cleaning ephemeral issues beside a durable approval audit trail, and self-diagnosing secret and token health errors.
- **AutoDoc — containerized AI documentation & diagramming suite:** Conceived and engineered a local-first, single-command (`compose up` on Podman/Docker, persistent volumes) AI platform that turns source codebases into finished technical documentation and Azure-standard diagrams.
  - **Local indexing, RAG & parallel generation:** Ingests `.zip` archives or pulls repositories directly from **Azure DevOps**, chunks and indexes code locally with **FastEmbed** embeddings and **Qdrant** vector search (minimizing token costs while keeping indexing on-device), and runs parallel multi-document generation (snippet-grounded or full-codebase agentic reads) across a customizable **12-document catalog** (Overview, Architecture, Setup, Config, API Reference, Data Model, Dependencies, Workflows, Security, Runbook, and OpenAPI specs).
  - **Quality gates, redaction & model routing:** Supports per-document model routing across **GitHub Copilot**, **Anthropic-compatible APIs**, and local **GGUF** models; enforces page targets with iterative top-up passes, automatically rewrites outputs failing structural checks (title, contents, required sections, length), and redacts detected secrets/tokens to `<REDACTED>`.
  - **Diagram Studio, Document Tools & Backstage publishing:** Generates Microsoft **Azure-icon** architecture, sequence, data-model, environment, and timeline diagrams plus editable **`.drawio`**, PNG, and SVG files (**Kroki**, **Kroki-Mermaid**, **WeasyPrint**, custom `.mjs` scripts); includes zero-AI-cost HTML/PDF rebuilds and AI revision tools, outputs repo-ready `docs/` and dated Markdown/HTML/PDF libraries, and auto-generates **Backstage** `catalog-info.yaml`, `mkdocs.yml`, and **TechDocs** workflows.
- **KFW Reports (Power Apps):** Rebuilt and **deployed** a new version of the app tracking business progress goals across UNRWA's Education and Health departments — custom screens, views, and features on **Dataverse**, with **SharePoint** attachments.
- **e-UNRWA platform:** Contributing to ongoing development with React Native, PostgreSQL, Dataverse, Logic Apps, Dynamics 365, and Power Automate.

### NestJS Backend Trainee <span class="when">Dec 2023 · during university</span>

- Built backend and frontend features (business logic, APIs) with a NestJS instructor for a privacy-focused, developer-friendly social media app and a **Shopify-integrated** shopping app for an online client.
- Self-studied and applied **NoSQL** (document and key-value stores): schema design, querying, and backend integration.

## Projects

### JoBlood — Open-Source Blood Bank System · Flutter & Backend Developer <span class="when">Final-year project · [Portfolio](https://MohQaDev.github.io/projects/joblood/)</span>

- **Full-stack**, multi-role system digitizing the whole donation lifecycle — donor scheduling, staff-recorded donations, lab storage monitoring, and admin oversight — for four roles (Donor, Lab Staff, Lab Manager, Admin).
- **Flutter/Dart front end** for mobile, web, and desktop: role-based navigation, 4-step scheduling wizard, live temperature graphs (`CustomPainter`), live Arabic/English toggle — all on `ValueNotifier` with no external state-management packages; Firebase Auth (phone OTP) and push notifications.
- **Stateless REST API (Shelf/Dart)** with 30+ endpoints (auth, users, labs, donations, blood units, temperature logs, scheduling) over a **PostgreSQL** schema of 10+ tables enforcing unique bookings, auto-calculated blood expiry, and blacklist checks; containerized with **Docker**.

### ISS Dashboard — Mobile SOC for Linux · Flutter Developer <span class="when">Information security project · [Portfolio](https://MohQaDev.github.io/projects/iss/)</span>

- Turns a phone into a live **Security Operations Center** for a Linux server. One Flutter codebase (Android + Linux desktop) ships as **host** (on the server) or **client** (over SSH) via a `CmdRunner` abstraction (`LocalRunner` / `SshRunner` on `dartssh2`) — **zero conditional UI logic**.
- Eight panels: live RX/TX traffic from `/proc/net/dev` with hour/day/month rollups, streaming `journalctl -f`, Fail2Ban jail control, UFW/iptables firewall, systemd services, Lynis audits + Nmap scans, an interactive terminal, and a **ransomware detector** that scores open files by Shannon entropy and kills suspect processes in one tap; `IndexedStack` keeps streams alive across tabs.

## Skills

- **AI & LLM engineering:** Agentic & parallel multi-document pipelines, Retrieval-Augmented Generation (RAG), code chunking, local embeddings (**FastEmbed**) & vector search (**Qdrant**), multi-provider model routing (GitHub Copilot, Anthropic-compatible APIs, local **GGUF** models), iterative quality-gate & auto-rewrite loops, automated secret redaction, spec-to-diagram synthesis (**Kroki**, **Mermaid**, **Draw.io**), and **Backstage TechDocs** automation.
- **Languages:** Dart, JavaScript / Node.js, SQL, C++, Power Fx, HTML/CSS; working knowledge of Java and C# / .NET (coursework and self-study). Primary depth: Dart/Flutter and Node.js.
- **Frameworks & data:** Flutter, Shelf, NestJS, React Native, PostgreSQL, NoSQL, Qdrant.
- **Cloud & platforms:** GitHub Enterprise (Actions, Pages, Apps, OAuth/PKCE), Azure & Azure DevOps, AWS, Power Apps, Power Automate, Logic Apps, Dynamics 365, Dataverse, SharePoint, Backstage, Firebase, Docker / Podman, Git, Figma.
- **Security & systems:** Linux daily driver (command line, processes, server operations); Web Crypto (ECDH/ECIES, AES-GCM, RSA-OAEP); SSH, Fail2Ban, UFW/iptables.

## Certifications & Courses

- **AWS Cloud Practitioner Training** — Jordanian Ministry of Digital Affairs: cloud fundamentals and architecture at scale; now sitting the **official AWS Cloud Practitioner exam** · [Certificate](https://MohQaDev.github.io/AWS_CloudPractitioner_Certificate.pdf)
- **AWS Basic Cloud Computing** (how AWS delivers services at scale) · **AWS Basic AI** (neural networks, evolving algorithms) · **Bookkeeping Basics** (Coursera) · **ISACA session:** AI & Digital Transformation

## Achievements & Languages

- **ACM Coding Marathon** — Amman, May 2024 (university competition): ranked **19 / 28**.
- **Arabic** — native · **English** — fluent (academic & professional)
