---
title: "AutoDoc — Local-First AI Documentation & Diagramming Suite"
summary: "Turned a feasibility study on undocumented legacy monoliths into a single-command Docker/Podman AI documentation and Azure diagramming suite — unlocking organizational adoption of Backstage and now used to document 100+ large active and dormant enterprise projects."
date: 2026-10-15
weight: 4
cover:
  image: "/images/projects/autodoc/cover.svg"
  alt: "AutoDoc local-first AI documentation and diagramming pipeline architecture"
  relative: false
tags: ["AI", "RAG", "Qdrant", "FastEmbed", "Docker", "Podman", "Backstage", "Node.js"]
---

> **Confidentiality note:** Built during my Digital Transformation internship at **UNRWA Headquarters**. Internal screenshots and repository outputs are intentionally omitted to comply with organizational security policy.

## Origin & real-world impact

AutoDoc started as a narrow feasibility study: leadership wanted to know whether it was even possible to document huge legacy monolith projects that had **zero existing reference documentation**.

After proving that AI-assisted documentation worked reliably hand-in-hand with human review, I didn't stop at a manual workflow — I **proposed and engineered an automated end-to-end platform** that pulls repositories directly from Azure DevOps, documents entire codebases with Azure-standard diagrams, and generates all metadata required for an internal **Backstage** developer portal.

- **Unlocked organizational Backstage adoption** by proving zero-reference monoliths could be cataloged and documented reliably at scale.
- **Actively used to document 100+ large projects** — covering both active production systems and dormant/inactive codebases being brought back to life for organizational reuse.

---

## Local-first containerized architecture

AutoDoc is engineered to run completely on a developer's own machine or internal dev server with a single `compose up` command — supporting **both Docker and Podman**:

- **On-device code indexing:** Source chunking, embeddings (**FastEmbed**), and vector search (**Qdrant**) run locally so token costs drop sharply and only the targeted prompts/snippets leave the device.
- **Persistent volumes:** Inputs, generated libraries, and configuration persist cleanly across container restarts, rebuilds, and updates.

---

## How an automated run works

| Stage | What happens |
| --- | --- |
| **1. Ingest** | Accepts `.zip` uploads (drag-and-drop) or pulls repositories straight from **Azure DevOps** via the built-in Azure Fetcher. |
| **2. Understand** | Splits source code into semantic chunks and indexes them locally with **FastEmbed** + **Qdrant** vector search. |
| **3. Write** | Generates multiple technical documents in parallel using retrieved snippets or deeper full-project agentic codebase reads. |
| **4. Hit Depth Targets** | Runs iterative top-up passes when a document falls short of its configured page target. |
| **5. Quality Gate** | Validates structure (title, table of contents, required sections, minimum depth) and triggers an automatic rewrite when checks fail. |
| **6. Security Redaction** | Automatically detects and redacts password/token-like patterns before publishing outputs. |
| **7. Diagram Synthesis** | Generates Microsoft **Azure-icon** architecture, sequence, data-model, environment, and timeline diagrams plus editable `.drawio`, PNG, and SVG files (**Kroki**, **Kroki-Mermaid**, **WeasyPrint**, custom `.mjs` scripts). |
| **8. Publish** | Outputs a repo-ready `docs/` folder, a dated Markdown / HTML / PDF library, and Backstage TechDocs scaffolding. |

---

## Key capabilities

- **Multi-provider model routing:** Supports **GitHub Copilot**, **Anthropic-compatible APIs**, and **local `.gguf` models** — with independent model selection per document so teams can pair lighter models with routine sections and stronger models with deep architecture specs.
- **Customizable 12-document catalog:** Ships with 12 built-in templates — Overview, Architecture, Setup, Configuration, API Reference, Data Model, Dependencies, Workflows, Security, Runbook, and OpenAPI specifications — each with configurable page targets, required sections, and custom prompts (plus support for custom document types).
- **Diagram Studio:** Standalone studio to describe any technical diagram in plain English and export it as PNG, SVG, or editable `.drawio` with Azure icons.
- **Document Tools:** Rebuild clean HTML and PDF outputs from manually edited Markdown at **zero AI cost**, or invoke targeted AI revisions on a specific document.
- **Backstage integration tab:** Automatically generates `catalog-info.yaml`, `mkdocs.yml`, and the **TechDocs** publishing workflow for any repository.

---

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Runtime & Containers** | Docker / Podman (`compose up`), persistent volumes, Node.js (`.mjs` pipeline scripts) |
| **AI & Local RAG** | FastEmbed (local embeddings), Qdrant (vector search), GitHub Copilot, Anthropic-compatible APIs, local GGUF models |
| **Rendering & Diagrams** | Kroki, Kroki-Mermaid, Draw.io (`.drawio` XML generation), WeasyPrint, Markdown / HTML / PDF |
| **Integrations** | Azure DevOps API (repo fetching), Backstage (`catalog-info.yaml`, `mkdocs.yml`, TechDocs workflows) |
