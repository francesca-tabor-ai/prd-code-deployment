# Glow AI-Native Pipeline Demo

## Overview

This repository contains a **single-file interactive demo** that illustrates an **AI-native software delivery pipeline** — from Product Requirements (PRD) to live production — in a regulated environment.

The demo is designed for **executives, product leaders, engineers, and compliance teams** to understand how AI can safely accelerate software delivery while preserving governance, auditability, and deterministic behavior.

> ⚠️ This is a **visual and conceptual demo**, not a production system.

---

## What This Demo Shows

The application walks through a 5-stage pipeline:

1. **PRD** – Business requirements and constraints
2. **Spec** – AI-generated structured specification
3. **Code** – AI-generated service code and tests
4. **Gates** – Quality, security, and AI risk controls
5. **Deploy** – Simulated CI/CD and production metrics

The use case demonstrated is **auto-approval of low-risk insurance claims** under regulatory constraints (FCA, GDPR).

---

## Key Concepts Demonstrated

* **AI as a software factory**, not a chatbot
* **Structured context > free-text prompting**
* **Deterministic logic for regulated industries**
* **AI-specific risk mitigation** (hallucinations, drift, PII)
* **Governed CI/CD with AI in the loop**

---

## Tech Stack (Demo Only)

This demo is intentionally simple and self-contained:

* HTML5
* React 18 (via CDN)
* Babel (in-browser JSX compilation)
* Inline CSS (no frameworks)

No backend, no APIs, no databases.

---

## File Structure

```
/glow_prd_pipeline.html   # Entire demo (single file)
```

There are no build steps and no dependencies.

---

## How to Run

1. Download or clone the repository
2. Open `glow_prd_pipeline.html` in any modern browser

That’s it.

---

## Controls

You can navigate the pipeline in multiple ways:

* **Arrow Right / Space** → Next stage
* **Arrow Left** → Previous stage
* **Number keys 1–5** → Jump directly to a stage

---

## Pipeline Stages Explained

### 1. PRD (Product Requirements)

Shows how a business request is captured along with:

* Regulatory constraints
* Risk thresholds
* Structured AI context (JSON)

This represents the **input to the AI factory**.

---

### 2. Spec (Structured Specification)

The AI converts requirements into:

* Explicit API contracts
* Deterministic decision logic
* Governance rules

This layer is designed to be **reviewed and approved by humans**.

---

### 3. Code (AI Output)

Demonstrates AI-generated:

* C# service code
* Audit logging
* Automated unit tests

Animations simulate AI code generation.

---

### 4. Gates (Quality & Risk Controls)

Shows CI/CD-style validation, including:

* Linting
* Security scans
* Test coverage

Plus **AI-specific safeguards**:

* Hallucination mitigation
* Logic drift detection
* PII protection

---

### 5. Deploy (Production)

Simulates:

* Container build
* Test execution
* Security scanning
* Kubernetes-style deployment

Ends with live production metrics and delivery-time comparison.

---

## What This Demo Is NOT

* ❌ Not a real CI/CD pipeline
* ❌ Not connected to real LLMs
* ❌ Not production code
* ❌ Not executing real deployments

All data and transitions are simulated for storytelling purposes.

---

## Intended Use Cases

This demo is ideal for:

* Executive briefings
* Sales and investor demos
* Internal alignment workshops
* Explaining AI governance to non-technical stakeholders

---

## Customization Ideas

You can easily adapt this demo to:

* Different industries (banking, healthcare, telco)
* Different stacks (Java, Node, Python)
* Different clouds (AWS, Azure, GCP)
* Different compliance regimes

All content is static and editable in the HTML file.

---

## License

Internal demo / illustrative use only.

---

## One-Line Summary

> A visual demonstration of how AI can safely compress regulated software delivery from months to days — without removing governance.
