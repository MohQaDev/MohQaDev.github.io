---
title: "Azure DevOps to GitHub Enterprise Migration Tool"
summary: "Portable, zero-install Windows application (Python + Streamlit + PyInstaller bundling Git and Git LFS) that migrates Azure DevOps repositories to GitHub Enterprise via a verified 9-step parallel pipeline — with automatic large-file LFS migration, multi-repo merging, in-memory-only tokens, native Windows TLS, and SQLite/JSON reporting."
date: 2026-12-12
weight: 5
tags: ["Python", "Streamlit", "PyInstaller", "Git", "Git LFS", "SQLite", "Azure DevOps", "GitHub Enterprise", "Windows"]
---

> **Confidentiality note:** Built during my Digital Transformation internship at **UNRWA Headquarters**. Internal screenshots, enterprise hostnames, and internal repository links are intentionally omitted to comply with organizational security policy.

## What it is

An internal, self-contained Windows tool that migrates **Azure DevOps** Git repositories into **GitHub Enterprise** in a reliable one-shot run — copying full commit history, converting oversized blobs to **Git LFS** automatically, optionally combining multiple Azure repositories into one unified GitHub repository, and verifying every single ref and LFS object afterward.

---

## Zero-install packaging & enterprise security

Designed so engineers can run migrations immediately on locked-down corporate Windows machines without installing runtimes or fighting corporate proxies:

- **Extract-and-run portable bundle:** Built with **Python** and a **Streamlit** local web interface (`localhost`), packaged via **PyInstaller** alongside bundled Python, **Git for Windows**, and **git-lfs**. Nothing needs to be installed on the host.
- **In-memory-only credentials:** Azure DevOps and GitHub personal access tokens live strictly in memory and are never written to disk or embedded in Git remote URLs — injected per subprocess via `http.extraHeader` environment configuration.
- **Native corporate TLS:** Uses the Windows certificate store directly (`truststore` for Python, `schannel` for Git), so corporate proxy certificates work cleanly without custom CA bundle workarounds.
- **Safe process-tree cancellation:** Every Git subprocess runs inside a **Windows Job Object**, ensuring that stopping or cancelling a job cleanly terminates the entire process tree (`git`, `git-lfs`, and child helpers) with no orphaned processes or stale locks.

---

## Job orchestration & 9-step pipeline

Migrations are organized as ordered jobs (running up to **8 in parallel**, 3 by default). Each job targets one GitHub repository — either migrating a single Azure DevOps repository or merging several into one — with explicit per-job choices (target name, execution order, optional large-file size threshold, default branch, and visibility) and **no pre-selected silent defaults**.

| Step | What happens |
| --- | --- |
| **1. Mirror** | Mirror-clones the source Azure DevOps repository (or fetches updates into an existing local mirror). |
| **2. Fetch LFS** | Downloads all existing Git LFS objects from the source repository. |
| **3. Inspect** | Scans repository blobs for files exceeding the size limit, overly long ref names, and existing LFS usage. |
| **4. Convert to LFS** | Automatically converts oversized files to LFS with `git lfs migrate import` across all refs. *(Repos without oversized files retain byte-identical commit SHAs; LFS conversion rewrites SHAs from the first oversized file onward.)* |
| **5. Optional Multi-Repo Merge** | Places each source repository's default branch into its own subfolder on a combined `main` branch while preserving original commit history, and prefixes non-default branches and tags with the source repository name. |
| **6. Provision Target** | Creates the destination GitHub repository via the GitHub REST API, or reuses an existing target repository. |
| **7. Batched Push** | Pushes LFS objects in batches, followed by Git refs pushed in batches of 500 to stay reliable on large histories. |
| **8. Set Default Branch** | Configures the destination repository's default branch via API. |
| **9. End-to-End Verification** | Compares every ref's SHA and total LFS object counts between source and target to confirm a complete migration. |

---

## Live monitoring, reporting & disk management

- **Live UI:** Displays per-step progress, overall job progress, and a live log viewer per job; failed or stopped jobs can be adjusted and re-run cleanly.
- **Durable audit trail:** Stores run results in a local **SQLite** database alongside one JSON report per migrated repository, with full single-file JSON export and re-import.
- **Reusable local mirrors:** Keeps local mirrors by default so re-scans and re-runs avoid re-downloading large histories, paired with a **Local copies** management page showing mirror disk sizes with selective deletion.
- **Modular scope:** Focused cleanly on one-shot Git + LFS repository migration (not continuous sync, PRs, pipelines, work items, or permissions), structured as modular steps so additional migration phases can be plugged in cleanly later.

---

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Language & UI** | Python, Streamlit (`localhost` web UI) |
| **Packaging & OS** | PyInstaller portable build (bundled Python, Git for Windows, Git LFS), Windows Job Objects |
| **Security & Networking** | In-memory PATs (`http.extraHeader`), Windows certificate store (`truststore` + Git `schannel`) |
| **Storage & Formats** | SQLite, JSON configuration & exportable per-repo migration reports |
| **APIs & VCS** | Azure DevOps Git, GitHub Enterprise REST API, `git` mirror/batch push, `git-lfs` (`migrate import`) |
