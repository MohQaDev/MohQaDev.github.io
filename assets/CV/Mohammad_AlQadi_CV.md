<style>
/* Print layout for static/MohammadAlQadi_CV.pdf (A4). Works with any Markdown-to-PDF tool that keeps raw HTML. */
@page { size: A4; margin: 13.5mm 15mm 13.5mm 15mm; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: "Segoe UI", "Noto Sans", "Helvetica Neue", Arial, sans-serif; font-size: 9.55pt; line-height: 1.44; color: #1d1d1f; margin: 0; padding: 0; max-width: none; }
a { color: #1a5fb4; text-decoration: none; }
h1 { font-size: 20.5pt; font-weight: 700; margin: 0 0 2.5pt 0; padding: 0; border: 0; color: #0f2b46; letter-spacing: 0.15pt; }
h1 + p { margin: 0 0 7.5pt 0; color: #4a5568; font-size: 8.8pt; }
h2 { font-size: 10.1pt; font-weight: 700; text-transform: uppercase; letter-spacing: 1.15pt; color: #0f2b46; border: 0; border-bottom: 1.2px solid #0f2b46; margin: 12pt 0 5pt 0; padding: 0 0 1.6pt 0; break-after: avoid; page-break-after: avoid; }
h3 { display: flex; justify-content: space-between; align-items: baseline; gap: 10pt; font-size: 9.9pt; font-weight: 600; margin: 7pt 0 2.2pt 0; padding: 0; border: 0; break-after: avoid; page-break-after: avoid; }
h3 .when { font-weight: 400; font-style: italic; color: #5a6472; font-size: 8.7pt; white-space: nowrap; }
p { margin: 0 0 3.2pt 0; }
ul { margin: 0 0 3.8pt 0; padding-left: 13.5pt; }
ul ul { margin-top: 2.2pt; margin-bottom: 2.8pt; padding-left: 12pt; }
li { margin: 0 0 2.9pt 0; }
li:not(:has(ul)) { break-inside: avoid; page-break-inside: avoid; }
li > p { margin: 0; }
code { font-family: "Cascadia Mono", Consolas, "DejaVu Sans Mono", monospace; font-size: 8.3pt; background: #f1f4f8; border-radius: 2px; padding: 0 2.5px; }
strong { font-weight: 600; color: #111827; }
hr { display: none; }
</style>

# Mohammad Ayman Ghazi Al Qadi

Amman, Jordan · +962-79-767-8128 · [mohqa.dev@outlook.com](mailto:mohqa.dev@outlook.com) · [LinkedIn](https://www.linkedin.com/in/mohammad-al-qadi-a96643261) · [GitHub](https://github.com/MohQaDev) · [MohQaDev.github.io](https://MohQaDev.github.io/) · Age 22

Final-year Computer Science student (PSUT, ABET-accredited) and Digital Transformation Intern at UNRWA Headquarters. I build full-stack, cloud, and AI engineering systems end to end — turning tight infrastructure limits into zero-server enterprise platforms, local-first RAG tools, and cross-platform apps across Flutter, Node.js, PostgreSQL, Azure, and GitHub Enterprise.

## Education

### Princess Sumaya University of Technology (PSUT) — B.Sc. Computer Science (ABET-accredited) <span class="when">Sep 2022 – expected Sep 2026 · Amman, Jordan</span>

Coursework: Software Engineering, Operating Systems, Data Structures & Algorithms, Data Analysis, AI.

### Al-Rowad International Schools — IGCSE & A-Level (Tawjihi equivalency) <span class="when">Graduated 2022 · Riyadh, Saudi Arabia</span>

A-Levels in Physics, Mathematics, and Computer Science (Grade **A**); **94.4%** equated average (Jordanian Ministry of Education).

## Experience

### UNRWA Headquarters — Digital Transformation Intern <span class="when">Aug 2026 – Present · Amman, Jordan</span>

- **Zero-Server GitHub Enterprise Platform:** Worked around intern hosting restrictions by turning native GitHub primitives (**Pages**, **Issues**, **Actions** on self-hosted Linux runners, **branch-locked environments**, and **Git**) into a three-repo platform with **zero servers, zero databases, and zero npm dependencies** (Node.js 20 built-ins only), hardened with commit-SHA script pinning and bot-only trust:
  - **Shared Serverless Sign-In:** Engineered an OAuth + PKCE broker with no backend or browser-held secrets — sealing auth exchanges over Issues with ephemeral **ECIES** encryption (ECDH P-256, HKDF-SHA256, AES-256-GCM) to mint 8-hour user tokens and establish tamper-proof identity across dashboards.
  - **Multi-Approver ("AND") Deployment Gate:** Built an org-wide approval dashboard solving GitHub's single-reviewer ("OR") limitation without chaining environments — enforcing ordered/unordered multi-person and team approvals, anti-forgery verification, automated access sync, and a durable audit trail.
  - **Per-User Copilot Usage & Budget Dashboard:** Shipped self-service monthly AI credit and personal budget tracking backed by a locked enterprise-billing GitHub App, requester-bound identity, end-to-end **RSA-OAEP + AES-GCM** encrypted replies, strict CSP, and self-cleaning issues.
- **AutoDoc — Local-First AI Documentation & Diagramming Suite:** Conceived and built a single-command containerized platform (`compose up` on Podman/Docker) that turns codebases (`.zip` or direct **Azure DevOps** pull) into finished Markdown, HTML, and PDF documentation with Microsoft **Azure-standard** diagrams:
  - **Local RAG & Parallel Generation:** Indexed code on-device with **FastEmbed** embeddings and **Qdrant** vector search to cut token costs, driving parallel multi-document generation (snippet-grounded or full-codebase agentic reads) across a customizable 12-document catalog including OpenAPI specs.
  - **Quality Gates, Security & Model Routing:** Routed per-document workloads across **GitHub Copilot**, **Anthropic-compatible APIs**, and local **GGUF** models — combining iterative length top-ups, automatic structural rewrites, and built-in secret redaction to prevent credential leaks.
  - **Diagram Studio & Portal Publishing:** Synthesized Azure-icon architecture, sequence, data-model, and timeline diagrams plus editable `.drawio`/PNG/SVG assets (**Kroki**, **Mermaid**, **WeasyPrint**, custom `.mjs` scripts), zero-AI-cost doc rebuilds, and **Backstage TechDocs** scaffolding (`catalog-info.yaml`, `mkdocs.yml`).
- **KFW Reports & e-UNRWA:** Rebuilt and **deployed** KFW Reports (Power Apps, **Dataverse**, **SharePoint**) tracking Education and Health goals; contributing to **e-UNRWA** across React Native, PostgreSQL, Dataverse, Logic Apps, Dynamics 365, and Power Automate.

### NestJS Backend Trainee <span class="when">Dec 2023 · during university</span>

- Built backend APIs and frontend features with a NestJS instructor for a privacy-focused social platform and a **Shopify-integrated** e-commerce client, applying self-studied **NoSQL** (document and key-value) schema design and integration.

## Projects

### JoBlood — Open-Source Blood Bank System · Flutter & Backend Developer <span class="when">Final-year project · [Portfolio](https://MohQaDev.github.io/projects/joblood/)</span>

- Digitized the end-to-end donation lifecycle (donor scheduling, donation recording, lab cold-storage monitoring, admin oversight) across four user roles.
- Built a responsive **Flutter/Dart** client (mobile, web, desktop) with a 4-step scheduling wizard, live `CustomPainter` temperature charts, bilingual Arabic/English switching, and Firebase phone OTP/push — using zero external state-management packages (`ValueNotifier`).
- Engineered a containerized (**Docker**) stateless **Shelf/Dart** REST API (30+ endpoints) over a 10+ table **PostgreSQL** schema enforcing unique bookings, automatic blood expiry, and blacklist checks.

### ISS Dashboard — Mobile SOC for Linux · Flutter Developer <span class="when">Information security project · [Portfolio](https://MohQaDev.github.io/projects/iss/)</span>

- Built a cross-platform **Flutter** (Android + Linux desktop) Security Operations Center shipping as both on-host monitor and remote **SSH** client via a unified `CmdRunner` abstraction (`dartssh2`) with **zero conditional UI logic**.
- Delivered 8 live panels: `/proc/net/dev` traffic rollups, streaming `journalctl`, Fail2Ban, UFW/iptables firewall, systemd services, Lynis/Nmap audits, interactive terminal, and an entropy-based **ransomware detector** with one-tap process kill.

## Skills

- **AI & LLM engineering:** Agentic & parallel multi-document pipelines, RAG, code chunking, local embeddings (**FastEmbed**) & vector search (**Qdrant**), multi-provider routing (GitHub Copilot, Anthropic-compatible APIs, local **GGUF**), quality-gate rewrite loops, automated secret redaction, spec-to-diagram synthesis (**Kroki**, **Mermaid**, **Draw.io**), and **Backstage TechDocs** automation.
- **Languages:** Dart, JavaScript / Node.js, SQL, C++, Power Fx, HTML/CSS; working knowledge of Java & C# / .NET *(core depth: Dart/Flutter, Node.js)*.
- **Frameworks & data:** Flutter, Shelf, NestJS, React Native, PostgreSQL, NoSQL, Qdrant.
- **Cloud & DevOps:** GitHub Enterprise (Actions, Pages, Apps, OAuth/PKCE), Azure & Azure DevOps, AWS, Power Platform (Power Apps, Power Automate, Logic Apps, Dynamics 365, Dataverse), SharePoint, Backstage, Firebase, Docker / Podman, Git.
- **Security & systems:** Linux daily driver, Web Crypto (ECDH/ECIES, AES-GCM, RSA-OAEP), SSH, Fail2Ban, UFW/iptables.

## Certifications & Courses

- **AWS Cloud Practitioner Training** — Jordanian Ministry of Digital Affairs *(preparing for official exam)* · [Certificate](https://MohQaDev.github.io/AWS_CloudPractitioner_Certificate.pdf)
- **Additional Courses:** AWS Basic Cloud Computing · AWS Basic AI · Bookkeeping Basics (Coursera) · ISACA AI & Digital Transformation

## Achievements & Languages

- **ACM Coding Marathon** — Amman, May 2024 *(university competition)*: ranked **19 / 28**.
- **Languages:** **Arabic** (native) · **English** (fluent, academic & professional)
