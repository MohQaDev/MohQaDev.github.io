<style>
/* Print layout for static/MohammadAlQadi_CV.pdf (A4). Works with any Markdown-to-PDF tool that keeps raw HTML. */
@page { size: A4; margin: 13mm 14.5mm 13mm 14.5mm; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: "Segoe UI", "Noto Sans", "Helvetica Neue", Arial, sans-serif; font-size: 9.4pt; line-height: 1.42; color: #1d1d1f; margin: 0; padding: 0; max-width: none; }
a { color: #1a5fb4; text-decoration: none; }
h1 { font-size: 20.5pt; font-weight: 700; margin: 0 0 2pt 0; padding: 0; border: 0; color: #0f2b46; letter-spacing: 0.15pt; }
h1 + p { margin: 0 0 7pt 0; color: #4a5568; font-size: 8.8pt; }
h2 { font-size: 10pt; font-weight: 700; text-transform: uppercase; letter-spacing: 1.15pt; color: #0f2b46; border: 0; border-bottom: 1.2px solid #0f2b46; margin: 11pt 0 4.5pt 0; padding: 0 0 1.5pt 0; break-after: avoid; page-break-after: avoid; }
h3 { display: flex; justify-content: space-between; align-items: baseline; gap: 10pt; font-size: 9.8pt; font-weight: 600; margin: 6.5pt 0 2pt 0; padding: 0; border: 0; break-after: avoid; page-break-after: avoid; }
h3 .when { font-weight: 400; font-style: italic; color: #5a6472; font-size: 8.6pt; white-space: nowrap; }
p { margin: 0 0 3pt 0; }
ul { margin: 0 0 3.5pt 0; padding-left: 13pt; }
ul ul { margin-top: 2pt; margin-bottom: 2.5pt; padding-left: 12pt; }
li { margin: 0 0 2.6pt 0; }
li:not(:has(ul)) { break-inside: avoid; page-break-inside: avoid; }
li > p { margin: 0; }
code { font-family: "Cascadia Mono", Consolas, "DejaVu Sans Mono", monospace; font-size: 8.3pt; background: #f1f4f8; border-radius: 2px; padding: 0 2.5px; }
strong { font-weight: 600; color: #111827; }
hr { display: none; }
</style>

# Mohammad Ayman Ghazi Al Qadi

Amman, Jordan · +962-79-767-8128 · [mohqa.dev@outlook.com](mailto:mohqa.dev@outlook.com) · [LinkedIn](https://www.linkedin.com/in/mohammad-al-qadi-a96643261) · [GitHub](https://github.com/MohQaDev) · [MohQaDev.github.io](https://MohQaDev.github.io/)

Computer Science graduate (PSUT, ABET-accredited) and Digital Transformation Intern at UNRWA Headquarters. I build and rigorously test full-stack, cloud, and AI engineering systems end to end — shipping zero-server enterprise platforms to bypass slow infrastructure cycles, local-first RAG tools, migration tooling, and cross-platform apps across Flutter, Node.js, Python, PostgreSQL, Azure, and GitHub Enterprise.

## Education

### Princess Sumaya University of Technology (PSUT) — B.Sc. Computer Science (ABET-accredited) <span class="when">Sep 2022 – Sep 2026 · Amman, Jordan</span>

Coursework: Software Engineering, Operating Systems, Data Structures & Algorithms, Data Analysis, AI.

### Al-Rowad International Schools — IGCSE & A-Level (Tawjihi equivalency) <span class="when">Graduated 2022 · Riyadh, Saudi Arabia</span>

A-Levels in Physics, Mathematics, and Computer Science (Grade **A**); **94.4%** equated average (Jordanian Ministry of Education).

## Experience

### UNRWA Headquarters — Digital Transformation Intern <span class="when">Aug 2026 – Present · Amman, Jordan</span>

- **Zero-Server GitHub Enterprise Platform:** **Proposed and architected** to bypass 1–2 month VM provisioning and infrastructure/security approval cycles — turning already-approved GitHub features (**Pages**, **Issues**, **Actions** on self-hosted Linux runners, **branch-locked environments**, and **Git**) into a three-repo internal platform with **zero servers, zero databases, and zero npm dependencies** (Node.js 20 built-ins only), hardened with commit-SHA script pinning, bot-only trust, and rigorous end-to-end validation:
  - **Shared Serverless Sign-In:** Enabled static dashboards to authenticate users safely without a backend server or browser-held secrets — sealing OAuth + PKCE exchanges over Issues with ephemeral **ECIES** encryption (ECDH P-256, HKDF-SHA256, AES-256-GCM) to issue 8-hour user tokens and give downstream tools tamper-proof identity.
  - **Multi-Approver ("AND") Deployment Gate:** Solved a real DevOps gap — GitHub environments only require *any single* reviewer ("OR") unless teams chain environments — by building a central dashboard that gathers pending approvals org-wide, enforces ordered/unordered multi-person and team sign-off, syncs approver access, prevents forgery, and preserves a full audit trail.
  - **Per-User Copilot Usage & Budget Dashboard:** Gave developers self-service visibility into their own monthly AI credits and personal USD budget without exposing enterprise billing credentials or coworkers' data — pairing a locked billing GitHub App with end-to-end **RSA-OAEP + AES-GCM** encrypted replies, strict CSP, and self-cleaning issues.
- **AutoDoc — Local-First AI Documentation & Diagramming Suite:** Tasked with a feasibility study on documenting zero-reference monoliths, proved AI viability and **proposed building an end-to-end automated pipeline** — unlocking the org's adoption of **Backstage** and now documenting **100+ large active and dormant projects** for reuse. Runs in one command (`compose up` on **Docker** or **Podman**), pulling `.zip` archives or **Azure DevOps** repos to output Markdown, HTML, PDF, and **Azure-standard** diagrams:
  - **Local RAG & Parallel Generation:** Keeps code indexing on-device (**FastEmbed** + **Qdrant**) to cut token spend while preserving accuracy, generating up to 12 customizable technical documents (including OpenAPI specs) in parallel via snippet search or full-codebase agentic reads.
  - **Quality Gates, Security & Model Routing:** Lets teams assign different models per document (**GitHub Copilot**, **Anthropic-compatible APIs**, or local **GGUF** models), enforces target depth through automated quality checks and rewrites, and applies built-in secret redaction to prevent credential leaks.
  - **Diagram Studio & Portal Publishing:** Generates Azure-icon architecture, sequence, data-model, and timeline diagrams plus editable `.drawio`/PNG/SVG exports (**Kroki**, **Mermaid**, **WeasyPrint**, custom `.mjs` scripts), supports zero-AI-cost doc rebuilds, and scaffolds **Backstage TechDocs** (`catalog-info.yaml`, `mkdocs.yml`) for the enterprise developer portal.
- **Azure DevOps → GitHub Enterprise Migration Tool:** Built a zero-install portable Windows app (**Python**, **Streamlit**, **PyInstaller** bundling Python, Git, and **Git LFS**) to migrate repos with full history, automatic oversized-file LFS conversion, optional multi-repo merging, and SHA/LFS verification across a **9-step parallel pipeline** (up to 8 concurrent jobs). Hardened with in-memory-only tokens (`http.extraHeader`), native Windows TLS (`truststore` / `schannel`) for corporate proxies, **Windows Job Objects** for clean process-tree cancellation, and **SQLite** + JSON reporting with reusable local mirror cleanup.
- **e-UNRWA (Refugee Services CRM & Mobile App):** Contributing to UNRWA's core **CRM platform** and companion **mobile application** enabling refugees to access essential civil services — including birth certificates, marriage certificates, and identification records — across **React Native**, **PostgreSQL**, **Dataverse**, **Dynamics 365**, **Logic Apps**, and **Power Automate**.
- **KFW Reports (Power Apps):** Rebuilt and **deployed** a modernized reporting app tracking strategic goals across UNRWA's Education and Health departments, delivering custom screens, views, and **SharePoint** attachment workflows on **Dataverse**.

### NestJS Backend Trainee <span class="when">Dec 2023 · during university</span>

- Partnered directly with a NestJS mentor on two real-world builds — a privacy-focused social platform for developers and a **Shopify-integrated** e-commerce app for an online client — shipping backend APIs and frontend features while self-studying and applying **NoSQL** (document and key-value) schema design.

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
- **Languages:** Dart, JavaScript / Node.js, Python, SQL, C++, Power Fx, HTML/CSS; working knowledge of Java & C# / .NET *(core depth: Dart/Flutter, Node.js, Python)*.
- **Frameworks & data:** Flutter, Shelf, NestJS, React Native, Streamlit, PyInstaller, PostgreSQL, SQLite, NoSQL, Qdrant.
- **Cloud & DevOps:** GitHub Enterprise (Actions, Pages, Apps, OAuth/PKCE), Azure & Azure DevOps, AWS, Power Platform (Power Apps, Power Automate, Logic Apps, Dynamics 365, Dataverse), SharePoint, Backstage, Firebase, Docker / Podman, Git & Git LFS.
- **Security & systems:** Linux daily driver, applied cryptography (ECDH/ECIES, AES-GCM, RSA-OAEP), SSH, Fail2Ban, UFW/iptables.

## Certifications, Courses & Languages

- **AWS Cloud Practitioner Training** — Jordanian Ministry of Digital Affairs *(preparing for official exam)* · [Certificate](https://MohQaDev.github.io/AWS_CloudPractitioner_Certificate.pdf)
- **Additional Courses:** AWS Basic Cloud Computing · AWS Basic AI · ISACA AI & Digital Transformation
- **Languages:** **Arabic** (native) · **English** (fluent, academic & professional)
