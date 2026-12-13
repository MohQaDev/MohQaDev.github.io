---
title: "CV"
url: "/cv/"
ShowToc: true
ShowBreadCrumbs: false
---

📄 **[Download CV (PDF)](/MohammadAlQadi_CV.pdf)**  •  📜 **[AWS Cloud Practitioner — Course Completion Certificate (PDF)](/AWS_CloudPractitioner_Certificate.pdf)**

---

## Mohammad Ayman Ghazi Al Qadi

Amman, Jordan  •  +962-79-767-8128  •  [mohqa.dev@outlook.com](mailto:mohqa.dev@outlook.com)  •  [LinkedIn](https://www.linkedin.com/in/mohammad-al-qadi-a96643261)  •  [GitHub](https://github.com/MohQaDev)

Computer Science graduate (PSUT, ABET-accredited) and Digital Transformation Intern at UNRWA Headquarters. I build and rigorously test full-stack, cloud, and AI engineering systems end to end — shipping zero-server enterprise platforms to bypass slow infrastructure cycles, local-first RAG tools, migration tooling, and cross-platform apps across Flutter, Node.js, Python, PostgreSQL, Azure, and GitHub Enterprise.

---

## Education

**Princess Sumaya University of Technology (PSUT)** — Amman, Jordan  
B.Sc. Computer Science *(ABET-accredited)*  •  *Sep 2022 – Sep 2026*  
Coursework: Software Engineering, Operating Systems, Data Structures & Algorithms, Data Analysis, AI.

**Al-Rowad International Schools** — Riyadh, Saudi Arabia  
IGCSE & A-Level *(Tawjihi equivalency)*  •  *Graduated 2022*  
A-Levels in Physics, Mathematics, and Computer Science (Grade **A**); **94.4%** equated average *(Jordanian Ministry of Education)*.

---

## Experience

### UNRWA Headquarters — Amman, Jordan

**Digital Transformation Intern**  •  *Aug 2026 – Present*

- **Zero-Server GitHub Enterprise Platform** ([Project page](/projects/serverless-ghe-platform/))**:** **Proposed and architected** to bypass 1–2 month VM provisioning and infrastructure/security approval cycles — turning already-approved GitHub features (**Pages**, **Issues**, **Actions** on self-hosted Linux runners, **branch-locked environments**, and **Git**) into a three-repo internal platform with **zero servers, zero databases, and zero npm dependencies** (Node.js 20 built-ins only), hardened with commit-SHA script pinning, bot-only trust, and rigorous end-to-end validation:
  - **Shared Serverless Sign-In:** Enabled static dashboards to authenticate users safely without a backend server or browser-held secrets — sealing OAuth + PKCE exchanges over Issues with ephemeral **ECIES** encryption (ECDH P-256, HKDF-SHA256, AES-256-GCM) to issue 8-hour user tokens and give downstream tools tamper-proof identity.
  - **Multi-Approver ("AND") Deployment Gate:** Solved a real DevOps gap — GitHub environments only require *any single* reviewer ("OR") unless teams chain environments — by building a central dashboard that gathers pending approvals org-wide, enforces ordered/unordered multi-person and team sign-off, syncs approver access, prevents forgery, and preserves a full audit trail.
  - **Per-User Copilot Usage & Budget Dashboard:** Gave developers self-service visibility into their own monthly AI credits and personal USD budget without exposing enterprise billing credentials or coworkers' data — pairing a locked billing GitHub App with end-to-end **RSA-OAEP + AES-GCM** encrypted replies, strict CSP, and self-cleaning issues.
- **AutoDoc — Local-First AI Documentation & Diagramming Suite** ([Project page](/projects/autodoc/))**:** Tasked with a feasibility study on documenting zero-reference monoliths, proved AI viability and **proposed building an end-to-end automated pipeline** — unlocking the org's adoption of **Backstage** and now documenting **100+ large active and dormant projects** for reuse. Runs in one command (`compose up` on **Docker** or **Podman**), pulling `.zip` archives or **Azure DevOps** repos to output Markdown, HTML, PDF, and **Azure-standard** diagrams:
  - **Local RAG & Parallel Generation:** Keeps code indexing on-device (**FastEmbed** + **Qdrant**) to cut token spend while preserving accuracy, generating up to 12 customizable technical documents (including OpenAPI specs) in parallel via snippet search or full-codebase agentic reads.
  - **Quality Gates, Security & Model Routing:** Lets teams assign different models per document (**GitHub Copilot**, **Anthropic-compatible APIs**, or local **GGUF** models), enforces target depth through automated quality checks and rewrites, and applies built-in secret redaction to prevent credential leaks.
  - **Diagram Studio & Portal Publishing:** Generates Azure-icon architecture, sequence, data-model, and timeline diagrams plus editable `.drawio`/PNG/SVG exports (**Kroki**, **Mermaid**, **WeasyPrint**, custom `.mjs` scripts), supports zero-AI-cost doc rebuilds, and scaffolds **Backstage TechDocs** (`catalog-info.yaml`, `mkdocs.yml`) for the enterprise developer portal.
- **Azure DevOps → GitHub Enterprise Migration Tool** ([Project page](/projects/ado-to-github-migration/))**:** Built a zero-install portable Windows app (**Python**, **Streamlit**, **PyInstaller** bundling Python, Git, and **Git LFS**) to migrate repos with full history, automatic oversized-file LFS conversion, optional multi-repo merging, and SHA/LFS verification across a **9-step parallel pipeline** (up to 8 concurrent jobs). Hardened with in-memory-only tokens (`http.extraHeader`), native Windows TLS (`truststore` / `schannel`) for corporate proxies, **Windows Job Objects** for clean process-tree cancellation, and **SQLite** + JSON reporting with reusable local mirror cleanup.
- **e-UNRWA (Refugee Services CRM & Mobile App):** Contributing to UNRWA's core **CRM platform** and companion **mobile application** enabling refugees to access essential civil services — including birth certificates, marriage certificates, and identification records — across **React Native**, **PostgreSQL**, **Dataverse**, **Dynamics 365**, **Logic Apps**, and **Power Automate**.
- **KFW Reports (Power Apps):** Rebuilt and **deployed** a modernized reporting app tracking strategic goals across UNRWA's Education and Health departments, delivering custom screens, views, and **SharePoint** attachment workflows on **Dataverse**.

### NestJS — Backend Trainee

*Dec 2023 (during university)*

- Partnered directly with a NestJS mentor on two real-world builds — a privacy-focused social platform for developers and a **Shopify-integrated** e-commerce app for an online client — shipping backend APIs and frontend features while self-studying and applying **NoSQL** (document and key-value) schema design.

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
- **Languages:** Dart, JavaScript / Node.js, Python, SQL, C++, Power Fx, HTML/CSS; working knowledge of Java & C# / .NET *(core depth: Dart/Flutter, Node.js, Python)*.
- **Frameworks & data:** Flutter, Shelf, NestJS, React Native, Streamlit, PyInstaller, PostgreSQL, SQLite, NoSQL, Qdrant.
- **Cloud & DevOps:** GitHub Enterprise (Actions, Pages, Apps, OAuth/PKCE), Azure & Azure DevOps, AWS, Power Platform (Power Apps, Power Automate, Logic Apps, Dynamics 365, Dataverse), SharePoint, Backstage, Firebase, Docker / Podman, Git & Git LFS.
- **Security & systems:** Linux daily driver, applied cryptography (ECDH/ECIES, AES-GCM, RSA-OAEP), SSH, Fail2Ban, UFW/iptables.

---

## Certifications, Courses & Languages

- **AWS Cloud Practitioner Training** — Jordanian Ministry of Digital Affairs *(preparing for official exam)*  •  [📜 Course Completion Certificate (PDF)](/AWS_CloudPractitioner_Certificate.pdf)
- **Additional Courses:** AWS Basic Cloud Computing  •  AWS Basic AI  •  ISACA AI & Digital Transformation
- **Languages:** **Arabic** (native)  •  **English** (fluent, academic & professional)
