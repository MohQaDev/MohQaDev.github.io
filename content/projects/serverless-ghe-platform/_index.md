---
title: "Zero-Server GitHub Enterprise Platform"
summary: "Proposed and architected a three-repository internal platform built purely from native GitHub primitives (Pages, Issues, Actions, branch-locked Environments) with zero servers, zero databases, and zero npm dependencies — delivering shared encrypted sign-in, a multi-approver 'AND' deployment gate, and a per-user Copilot usage dashboard."
date: 2026-11-15
weight: 3
cover:
  image: "/images/projects/serverless-ghe-platform/cover.svg"
  alt: "Zero-Server GitHub Enterprise Platform architecture diagram"
  relative: false
tags: ["GitHub Actions", "GitHub Pages", "Node.js", "Cryptography", "DevOps", "Serverless"]
---

> **Confidentiality note:** Built during my Digital Transformation internship at **UNRWA Headquarters**. Internal screenshots, enterprise hostnames, repository slugs, service-account names, and secret identifiers are intentionally omitted to comply with organizational security policy.

## Why I built it

At a large international organization, getting a new virtual machine provisioned and clearing infrastructure and security deployment approvals typically takes **1–2 months**. We needed two internal engineering dashboards immediately — an organization-wide workflow approval hub and a per-developer Copilot usage tracker — without waiting months for dedicated hosting.

I **proposed and architected** a zero-server alternative using only already-approved **GitHub Enterprise** features: **zero servers, zero databases, and zero external npm dependencies** (pure Node.js 20 built-ins on self-hosted Linux runners).

---

## The core serverless pattern

GitHub Pages only serves static files, so a dashboard cannot run server code or safely hold credentials. Opening an issue, however, is something a browser can do with a token — and opening an issue triggers a GitHub Actions workflow. Every tool in the platform uses the same loop:

| GitHub feature | Role in the platform |
| --- | --- |
| **GitHub Pages** | Static HTML/JavaScript front ends |
| **GitHub Issues** | Asynchronous request mailbox (with issue author as verified identity) |
| **GitHub Actions** | Compute layer on self-hosted Linux runners (Node.js 20 built-ins only) |
| **Branch-locked Environments & Secrets** | Isolated credential storage — secrets never reach the browser |
| **Git repository** | Configuration, code, and durable audit history |

`Browser opens a request issue` → `Workflow executes on main` → `Workflow posts an encrypted or structured bot comment` → `Browser reads the reply`

---

## The three integrated systems

### 1. Shared Serverless Sign-In Service

A GitHub OAuth flow requires exchanging a one-time authorization code with the GitHub App's client secret — something a static web page can never hold. This shared repository performs that exchange for every dashboard in the platform:

- Users sign in via standard **OAuth with PKCE** through a dedicated GitHub App.
- Each browser tab generates an **ephemeral key pair** that never leaves the tab, seals `{code, PKCE verifier, redirect URL, tab public key, timestamp}` to a mailbox public key using **ECIES** (`ECDH P-256` + `HKDF-SHA256` + `AES-256-GCM`), and files a sign-in issue with a drop-only token.
- A branch-locked Actions workflow decrypts the sealed payload, rejects stale requests (>10 minutes), exchanges the code for an **8-hour user token** (verifying a real user account and discarding refresh tokens), seals the reply back to the tab's ephemeral public key, and closes the issue.
- The tab decrypts its token into `sessionStorage`, and old sign-in issues are automatically deleted on a rolling schedule.

**Result:** Every downstream dashboard acts strictly as the signed-in human. When a dashboard files a request issue, GitHub itself records the issue author — establishing a tamper-proof identity.

### 2. Multi-Approver ("AND") Deployment Approval Gate

GitHub Environments natively behave as an **"OR" gate** (any single required reviewer can approve) and force teams to chain multiple environments just to require multiple sign-offs.

- **Bypass-proof core trick:** Gated deployment environments list only a single automated service account as required reviewer — humans are removed as direct GitHub reviewers so nobody can bypass the dashboard.
- **Pipeline integration:** Any repository in the organization calls a reusable composite action to open a structured approval request issue before its deployment job pauses.
- **Flexible policy engine:** A central JSON approvers configuration defines per-pipeline individual reviewers, organization teams, and optional strict ordering (any-order vs. sequential turn-by-turn notifications).
- **Vote & audit flow:** Approvers sign in through the shared sign-in service and vote on the dashboard (`Waiting for me`, `My pipelines / All open`, `History`, `Settings`). The workflow verifies voter identity, slot eligibility, one-person-one-slot, and turn order; once every required slot approves, it approves the waiting deployment via the GitHub API (or immediately rejects on a rejection, or expires on cancel/timeout). All state lives in structured bot comments and labels as a permanent audit trail.
- **Admin controls & anti-forgery:** Repository admins manage policy changes through audited issue flows that validate configuration on push and automatically grant or revoke approver read access. Service-account votes and admin actions are only accepted when GitHub confirms they were filed via the sign-in GitHub App (`performed_via_github_app`), ensuring pipeline tokens can file requests but can never forge votes.

### 3. Per-User Copilot Usage & Budget Dashboard

Gives every developer private, self-service visibility into their current-month Copilot AI credits (total and per model) and share of personal USD budget without exposing enterprise billing credentials or coworkers' data:

- Uses a separate read-only enterprise-billing GitHub App isolated in a locked Actions environment.
- Each tab creates a non-exportable **RSA-OAEP 2048** key pair and opens a request issue as the signed-in developer.
- The workflow binds the query strictly to the issue author (enforcing per-user rate limits), fetches only that developer's billing usage, encrypts the response end-to-end (**AES-256-GCM** wrapped with the tab's RSA public key), locks/closes the issue, and automatically deletes answered requests after a short retention window.
- Strict Content Security Policy restricts browser network calls exclusively to the enterprise API.

---

## Shared security & reliability hardening

- **Tamper-proof identity:** Issue author comes from each person's own scoped OAuth token and cannot be forged.
- **Bot-only trust:** Dashboards only trust unedited comments authored by `github-actions[bot]`.
- **Immutable execution:** Workflows always load scripts from `main` pinned by commit SHA, never from untrusted issue content.
- **Self-cleaning & self-diagnosing:** Ephemeral sign-in and usage issues auto-delete while approval issues remain as a durable audit trail; expired tokens or misconfigured secrets surface clear diagnostics to admins.
- **Rigorously tested end to end:** Validated across authorization edge cases, race conditions, replay windows, team membership changes, and token expiry before rollout.
