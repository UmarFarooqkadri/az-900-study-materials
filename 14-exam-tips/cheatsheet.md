# Episode 14: Exam Tips & Practice Assessment — Cheatsheet

## One-Page Summary

The AZ-900 exam tests foundational Azure knowledge across three domains: Cloud Concepts (25-30%), Azure Architecture and Services (35-40%), and Azure Management and Governance (30-35%). The exam has 40-60 questions with 45 minutes to complete, and you need 700/1000 to pass. Success comes from understanding concepts (not memorising), using elimination on tricky questions, managing time effectively, and practising with the free Microsoft practice assessment. The certification does not expire.

## Key Facts

- **3 domains**: Cloud Concepts (25-30%), Architecture and Services (35-40%), Management and Governance (30-35%)
- **40-60 questions** in **45 minutes** — roughly 45-60 seconds per question
- **Passing score**: 700/1000 (scaled scoring)
- **Question types**: multiple choice, multi-select, drag-and-drop, yes/no case studies
- **AZ-900 does not expire** — foundational certifications have no renewal requirement
- The **practice assessment** is free and repeatable — use it until you consistently score above 80%
- **Microsoft Learn** paths cover the entire syllabus for free
- An **Azure free account** gives you hands-on experience with $200 credit
- You can take the exam **online** (proctored) or at a **test centre**

## Exam Strategy

### Before the Exam
- Complete all three Microsoft Learn paths for AZ-900
- Take the free practice assessment repeatedly until scoring 80%+
- Review any weak areas identified by the practice assessment
- Hands-on practice in Azure (even 1-2 hours helps solidify concepts)

### During the Exam
- **Read the entire question** — key words change the answer (e.g., "most cost-effective" vs "highest availability")
- **Eliminate wrong answers first** — most questions can be narrowed to 2 options quickly
- **Watch for absolute words** — "always", "never", "only" are often in wrong answers
- **Flag and move on** — do not spend more than 90 seconds on any question; come back later
- **Answer every question** — there is no penalty for guessing
- **Watch the clock** — pace yourself at roughly 1 minute per question

### Common Exam Traps
- Confusing **Entra ID** (cloud identity) with on-premises Active Directory
- Mixing up **Azure Policy** (what can be created) with **RBAC** (who can do what)
- Confusing **resource locks** (prevent deletion/modification) with RBAC permissions
- Mixing up **Pricing Calculator** (estimate future costs) with **TCO Calculator** (compare on-prem vs cloud)
- Confusing **Azure Monitor** (your resources) with **Service Health** (Azure platform)

## Domain Weightings and Study Priority

| Domain | Weight | Episodes | Key Topics |
|--------|--------|----------|-----------|
| **Cloud Concepts** | 25-30% | 01, 02, 03 | Cloud models, shared responsibility, IaaS/PaaS/SaaS, benefits |
| **Azure Architecture & Services** | 35-40% | 04-09 | Regions, compute, networking, storage, identity, security |
| **Azure Management & Governance** | 30-35% | 10-13 | Cost management, governance, deployment tools, monitoring |

Focus the most study time on **Azure Architecture and Services** (35-40%) — it is the largest domain.

## Quick-Fire Review: One-Liners Per Episode

| Ep | Topic | Remember |
|----|-------|---------|
| 01 | Cloud Computing | Rent instead of own; shared responsibility; public/private/hybrid |
| 02 | Benefits of Cloud | HA, scalability, reliability, predictability, governance, manageability |
| 03 | IaaS/PaaS/SaaS | IaaS = you manage OS; PaaS = you manage code; SaaS = you use it |
| 04 | Core Architecture | Regions > AZs > Datacenters; Mgmt Groups > Subs > RGs > Resources |
| 05 | Virtual Machines | IaaS compute; Scale Sets for auto-scaling; Availability Sets for HA |
| 06 | Containers & Serverless | ACI = quick containers; AKS = orchestration; Functions = event-driven |
| 07 | Networking | VNets, subnets, peering, VPN Gateway (internet), ExpressRoute (private) |
| 08 | Storage | Blob/File/Queue/Table; Hot/Cool/Cold/Archive; LRS/ZRS/GRS/GZRS |
| 09 | Identity & Security | Entra ID, MFA, Conditional Access, RBAC, Zero Trust, Defender |
| 10 | Cost Management | Pricing Calc, TCO Calc, Cost Management, tags, reservations |
| 11 | Governance | Purview (data), Policy (rules), Locks (protection), Service Trust (compliance) |
| 12 | Deployment Tools | Portal, CLI, PowerShell, Arc (hybrid), ARM templates, Bicep |
| 13 | Monitoring | Advisor (recommendations), Service Health (platform), Monitor (resources), App Insights (apps) |
| 14 | Exam Tips | 700/1000 to pass, 45 min, eliminate wrong answers, practice assessment |

## Study Plan (2-Week Suggested Schedule)

| Week | Days | Focus |
|------|------|-------|
| **Week 1** | Mon-Tue | Cloud Concepts (Episodes 01-03) + MS Learn Path 1 |
| **Week 1** | Wed-Thu | Architecture and Services — Compute (Episodes 04-06) |
| **Week 1** | Fri-Sat | Architecture and Services — Networking, Storage, Identity (Episodes 07-09) |
| **Week 2** | Mon-Tue | Management and Governance (Episodes 10-13) + MS Learn Paths 2-3 |
| **Week 2** | Wed | Practice Assessment — identify weak areas |
| **Week 2** | Thu | Review weak areas, re-watch relevant episodes |
| **Week 2** | Fri | Final practice assessment — aim for 80%+ |
| **Week 2** | Sat | Exam day |
