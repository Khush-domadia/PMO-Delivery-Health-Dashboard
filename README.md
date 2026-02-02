# PMO Delivery Health Dashboard

A **PMO-focused delivery governance and analytics project** built in Tableau to demonstrate how portfolio health, delivery predictability, risks, and dependencies can be monitored through clear, executive-ready dashboards.

This repository combines **PMO governance thinking with BI execution**, using a realistic simulated dataset modeled after common Agile/Jira-style reporting.

---

## Project Overview

**Purpose**  
Enable PMO and leadership teams to answer three core questions:
1. Are we on track at the portfolio level?
2. Are teams delivering predictably?
3. What risks, dependencies, and decisions need attention?

**Scope**  
- Portfolio-level health tracking (RAG, milestones, risks)
- Sprint-level delivery performance (velocity, plan vs actual, defects)
- Governance visibility (RAID, dependencies, actions)

---

## Deliverables

### 1. Tableau Dashboard
**File:** `Tableau_project.twb`

**Pages:**
- **Executive Overview (Portfolio Health)**  
  Portfolio RAG summary, on-track rate, milestones due, at-risk projects.

- **Delivery Performance**  
  Velocity trends, plan vs actual points, scope change indicators, defect trends, release readiness signals.

- **Risks, Dependencies & Actions**  
  Open RAID items, aging, dependency status, decisions and actions requiring follow-up.

---

### 2. Dataset (Simulated, PMO-style)

Clean, Tableau-ready CSV files:
- `projects.csv` — project master data
- `sprints.csv` — sprint calendar
- `work_items.csv` — stories, bugs, tasks, points
- `milestones.csv` — milestone governance
- `raid.csv` — risks, issues, assumptions, decisions
- `dependencies.csv` — cross-team/project dependencies

---

### 3. Data Dictionary
**File:** `Data_Dictionary.pdf`

Defines:
- Table purpose and grain
- Primary/foreign keys
- Field definitions
- Intended analytical use

---

### 4. KPI Definitions & Logic
**File:** `KPI_Definitions.pdf`

Documents PMO-relevant metrics including:
- Portfolio on-track rate
- At-risk project count
- Velocity and completion rate
- Plan vs actual delivery
- Defect and quality indicators
- Open RAID and dependency counts

---

### 5. Executive Insights Memo
**File:** `Executive_Insights_Memo.pdf`

A one-page leadership summary covering:
- Key portfolio and delivery insights
- Governance signals and root causes
- Recommended PMO and leadership actions
- Near-term risks to monitor

---

## What This Demonstrates

- PMO-style portfolio governance and reporting
- Agile delivery performance analysis
- Risk, issue, and dependency visibility
- Executive-level insight translation (data → action)
- Clean BI data modeling for analytics tools

---

## Agile / SAFe Alignment

This project is **SAFe-aligned** in that it supports:
- Transparency and portfolio visibility
- Cadence-based delivery tracking
- Dependency and risk management
- Data-informed decision-making

(No claim of running formal SAFe ceremonies.)

---

## Notes

- All data is **simulated** for portfolio use.
- Project names and scenarios are fictional.
- Built for learning, demonstration, and portfolio purposes.

