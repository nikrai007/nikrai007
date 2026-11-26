<p align="center">
  <img src="./profile-banner.svg" width="1200" alt="Nikhil Kumar — AI-assisted engineering, coding agents, banking CRM, and data systems">
</p>

<p align="center">
  <strong>Lead Technical Consultant &amp; Business Analyst at BUSINESSNEXT</strong>
  <br>
  5+ years delivering enterprise CRM solutions for banks and financial institutions
</p>

<p align="center">
  <a href="#ai-assisted-development">Engineering workflow</a> ·
  <a href="#selected-builds">Selected builds</a> ·
  <a href="https://www.linkedin.com/in/nikhil-kumar-b19a0515a">LinkedIn</a>
</p>

## AI-assisted development

I use coding agents to explore unfamiliar code, implement scoped changes, and iterate on tests. I set the architecture and acceptance criteria, then review the diff and verify the result before merging. When a session ends, I capture the next step and the decisions behind it so work can resume with context.

```mermaid
flowchart LR
    Context["Context & scope"] --> Build["Agent builds"]
    Build --> Review{"Review & checks"}
    Review -->|Pass| Merge["Merge"]
    Review -->|Revise| Build
```

[See an AI-coauthored delivery PR](https://github.com/nikrai007/Delivery-Tools/pull/1)

## Selected builds

### [Merry](https://github.com/nikrai007/Merry) · Local AI companion

A voice-first companion that listens, remembers, and helps with tasks. It runs locally, and the public repo provides downloads and documentation.

### CRM Database AI Sentinel · Natural language to SQL

A CRM data assistant that retrieves relevant schema metadata before generating SQL. It helps teammates query enterprise CRM data in plain English and gives the model schema context when business terms could map to several fields.

`LangChain` · `ChromaDB` · `Gemini` · `Oracle SQL`

### Enterprise tools and products

| Project | What it delivers |
| --- | --- |
| [Delivery Tools](https://github.com/nikrai007/Delivery-Tools) | Self-hosted Flask platform for database backup and rollback, SQL generation, and team-based access. |
| [PYTHON-MIGRATES](https://github.com/nikrai007/PYTHON-MIGRATES) | FastAPI suite for managing and running CRM database migrations. |
| [Loan Settlement Buddy](https://github.com/nikrai007/loan-settlement-buddy-releases) | Public walkthrough and release notes for a fintech platform with a customer case room and staff CRM. |
| [Porteliq Auth](https://github.com/nikrai007/porteliq_auth) | Self-hosted authentication with passkeys and two-factor authentication, built on Ory Kratos. |

## Banking CRM

At BUSINESSNEXT (CRMNEXT), I lead delivery from requirements and solution design through production. My work spans eKYC onboarding, loan origination, referral programs, cross-sell workflows, and automated Oracle deployments.

**Data and integration** · Oracle SQL, PL/SQL, SQL Server, Kafka, Airflow, REST APIs  
**Engineering** · Python, Flask, FastAPI, Jenkins  
**Education and credentials** · M.Tech in AI & ML, BITS Pilani · Oracle Cloud Infrastructure · Confluent data streaming
