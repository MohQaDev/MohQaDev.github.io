---
title: "CV"
url: "/cv/"
ShowToc: true
ShowBreadCrumbs: false
---

📄 **[Download CV (PDF)](/MohammadAlQadi_CV.pdf)**  •  📜 **[AWS Cloud Practitioner — Course Completion Certificate (PDF)](/AWS_CloudPractitioner_Certificate.pdf)**

---

## Mohammad Ayman Ghazi Al Qadi

Amman, Jordan  •  +962-79-767-8128  •  [mohqa.dev@outlook.com](mailto:mohqa.dev@outlook.com)  •  [LinkedIn](https://www.linkedin.com/in/mohammad-al-qadi-a96643261)  •  [GitHub](https://github.com/MohQaDev)  •  Age: 22

Final-year Computer Science student (PSUT, ABET-accredited) and Digital Transformation Intern at UNRWA Headquarters. I build full-stack, cloud, and AI engineering systems end to end — turning tight infrastructure limits into zero-server enterprise platforms, local-first RAG tools, and cross-platform apps across Flutter, Node.js, PostgreSQL, Azure, and GitHub Enterprise.

---

## Education

**Princess Sumaya University of Technology (PSUT)** — Amman, Jordan  
B.Sc. Computer Science *(ABET-accredited)*  •  *Sep 2022 – expected Sep 2026*  
Coursework: Software Engineering, Operating Systems, Data Structures & Algorithms, Data Analysis, AI.

**Al-Rowad International Schools** — Riyadh, Saudi Arabia  
IGCSE & A-Level *(Tawjihi equivalency)*  •  *Graduated 2022*  
A-Levels in Physics, Mathematics, and Computer Science (Grade **A**); **94.4%** equated average *(Jordanian Ministry of Education)*.

---

## Experience

### UNRWA Headquarters — Amman, Jordan

**Digital Transformation Intern**  •  *Aug 2026 – Present*

- **Zero-Server GitHub Enterprise Platform:** Worked around intern hosting restrictions by turning native GitHub primitives (**Pages**, **Issues**, **Actions** on self-hosted Linux runners, **branch-locked environments**, and **Git**) into a three-repo platform with **zero servers, zero databases, and zero npm dependencies** (Node.js 20 built-ins only), hardened with commit-SHA script pinning and bot-only trust:
  - **Shared Serverless Sign-In:** Engineered an OAuth + PKCE broker with no backend or browser-held secrets — sealing auth exchanges over Issues with ephemeral **ECIES** encryption (ECDH P-256, HKDF-SHA256, AES-256-GCM) to mint 8-hour user tokens and establish tamper-proof identity across dashboards.
  - **Multi-Approver ("AND") Deployment Gate:** Built an org-wide approval dashboard solving GitHub's single-reviewer ("OR") limitation without chaining environments — enforcing ordered/unordered multi-person and team approvals, anti-forgery verification, automated access sync, and a durable audit trail.
  - **Per-User Copilot Usage & Budget Dashboard:** Shipped self-service monthly AI credit and personal budget tracking backed by a locked enterprise-billing GitHub App, requester-bound identity, end-to-end **RSA-OAEP + AES-GCM** encrypted replies, strict CSP, and self-cleaning issues.
- **AutoDoc — Local-First AI Documentation & Diagramming Suite:** Conceived and built a single-command containerized platform (`compose up` on Podman/Docker) that turns codebases (`.zip` or direct **Azure DevOps** pull) into finished Markdown, HTML, and PDF documentation with Microsoft **Azure-standard** diagrams:
  - **Local RAG & Parallel Generation:** Indexed code on-device with **FastEmbed** embeddings and **Qdrant** vector search to cut token costs, driving parallel multi-document generation (snippet-grounded or full-codebase agentic reads) across a customizable 12-document catalog including OpenAPI specs.
  - **Quality Gates, Security & Model Routing:** Routed per-document workloads across **GitHub Copilot**, **Anthropic-compatible APIs**, and local **GGUF** models — combining iterative length top-ups, automatic structural rewrites, and built-in secret redaction to prevent credential leaks.
  - **Diagram Studio & Portal Publishing:** Synthesized Azure-icon architecture, sequence, data-model, and timeline diagrams plus editable `.drawio`/PNG/SVG assets (**Kroki**, **Mermaid**, **WeasyPrint**, custom `.mjs` scripts), zero-AI-cost doc rebuilds, and **Backstage TechDocs** scaffolding (`catalog-info.yaml`, `mkdocs.yml`).
- **KFW Reports & e-UNRWA:** Rebuilt and **deployed** KFW Reports (Power Apps, **Dataverse**, **SharePoint**) tracking Education and Health goals; contributing to **e-UNRWA** across React Native, PostgreSQL, Dataverse, Logic Apps, Dynamics 365, and Power Automate.

### NestJS — Backend Trainee

*Dec 2023 (during university)*

- Built backend APIs and frontend features with a NestJS instructor for a privacy-focused social platform and a **Shopify-integrated** e-commerce client, applying self-studied **NoSQL** (document and key-value) schema design and integration.

---

## Projects

### JoBlood — Open-Source Blood Bank System

**Flutter & Backend Developer**  •  *University final-year project*  •  [Project page](/projects/joblood/)

- Digitized the end-to-end donation lifecycle (donor scheduling, donation recording, lab cold-storage monitoring, admin oversight) across four user roles.
- Built a responsive **Flutter/Dart** client (mobile, web, desktop) with a 4-step scheduling wizard, live `CustomPainter` temperature charts, bilingual Arabic/English switching, and Firebase phone OTP/push — using zero external state-management packages (`ValueNotifier`).
- Engineered a containerized (**Docker**) stateless **Shelf/Dart** REST API (30+ endpoints) over a 10+ table **PostgreSQL** schema enforcing unique bookings, automatic blood expiry, and blacklist checks.

### ISS Dashboard — Mobile SOC for Linux

**Flutter Developer**  •  *University information security project*  •  [Project page](/projects/iss/)

- Built a cross-platform **Flutter** (Android + Linux desktop) Security Operations Center shipping as both on-host monitor and remote **SSH** client via a unified `CmdRunner` abstraction (`dartssh2`) with **zero conditional UI logic**.
- Delivered 8 live panels: `/proc/net/dev` traffic rollups, streaming `journalctl`, Fail2Ban, UFW/iptables firewall, systemd services, Lynis/Nmap audits, interactive terminal, and an entropy-based **ransomware detector** with one-tap process kill.

---

## Skills

- **AI & LLM engineering:** Agentic & parallel multi-document pipelines, RAG, code chunking, local embeddings (**FastEmbed**) & vector search (**Qdrant**), multi-provider routing (GitHub Copilot, Anthropic-compatible APIs, local **GGUF**), quality-gate rewrite loops, automated secret redaction, spec-to-diagram synthesis (**Kroki**, **Mermaid**, **Draw.io**), and **Backstage TechDocs** automation.
- **Languages:** Dart, JavaScript / Node.js, SQL, C++, Power Fx, HTML/CSS; working knowledge of Java & C# / .NET *(core depth: Dart/Flutter, Node.js)*.
- **Frameworks & data:** Flutter, Shelf, NestJS, React Native, PostgreSQL, NoSQL, Qdrant.
- **Cloud & DevOps:** GitHub Enterprise (Actions, Pages, Apps, OAuth/PKCE), Azure & Azure DevOps, AWS, Power Platform (Power Apps, Power Automate, Logic Apps, Dynamics 365, Dataverse), SharePoint, Backstage, Firebase, Docker / Podman, Git.
- **Security & systems:** Linux daily driver, Web Crypto (ECDH/ECIES, AES-GCM, RSA-OAEP), SSH, Fail2Ban, UFW/iptables.

---

## Certifications & Courses

- **AWS Cloud Practitioner Training** — Jordanian Ministry of Digital Affairs *(preparing for official exam)*  •  [📜 Course Completion Certificate (PDF)](/AWS_CloudPractitioner_Certificate.pdf)
- **Additional Courses:** AWS Basic Cloud Computing  •  AWS Basic AI  •  Bookkeeping Basics (Coursera)  •  ISACA AI & Digital Transformation

---

## Achievements & Languages

- **ACM Coding Marathon** — Amman, May 2024 *(university competition)*: ranked **19 / 28**.
- **Languages:** **Arabic** (native)  •  **English** (fluent, academic & professional)
