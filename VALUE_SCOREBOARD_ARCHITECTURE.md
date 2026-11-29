# Value Scoreboard — Framework Architecture

> **Status:** Preliminary v1.0 · **Last updated:** 2026-11-28
> **Owner:** Victor Mastache
> **Scope:** Public reference architecture for the Value as a Service (VaaS) management discipline.
> **Website:** [valuescoreboard.com](https://valuescoreboard.com)

Value Scoreboard connects business priorities, technology, and AI to measurable financial outcomes through the Value as a Service framework. It follows value from discovery and baseline through transformation, verification, and recurring performance reviews.

**Core message:** *From business priorities to measurable value.*

A technology investment succeeds when evidence demonstrates an improvement in operating performance, financial results, or strategic position. Deployment and adoption are necessary inputs, not sufficient proof of realized value.

This document describes a preliminary management framework and reference tooling, not a claim that all proposed agents, integrations, or measurement methods are production-validated.

---

## 1. Architectural principles

1. **Value is accounted for, not asserted.** Trace each benefit from investment to an outcome a finance owner can accept.
2. **Evidence determines confidence.** Apply explicit evidence adjustments to estimates; distinguish estimates from finance-accepted benefits.
3. **Gates before stages.** A named owner records the decision to proceed, revise, or stop.
4. **One method, many offerings.** Carry consistent measurement through discovery, pilots, transformation, realization, and recurring service.
5. **AI accelerates, humans decide.** AI can assist intake, scoring, and monitoring; people approve materiality, investment, and financial acceptance.
6. **Value is managed as a service.** Sustain, expand, and reassess benefits on a fixed cadence.
7. **Portable across verticals.** Adapt instruments to sectors such as hospitality/QSR and owner-led service businesses while preserving the method.

---

## 2. Layered architecture

Five logical layers separate evidence, measurement rules, instruments, governance, and engagement design.

```mermaid
flowchart TB
    Engagement["Engagement and service design"]
    Lifecycle["Lifecycle and governance"]
    Instruments["Opportunity Map, Charter, Register, Scoreboard"]
    Accounting["Value accounting and verification"]
    Evidence["Data, baselines and evidence"]
    Engagement --> Lifecycle --> Instruments --> Accounting --> Evidence
    Evidence -. "measurement feedback" .-> Lifecycle
```

| Layer | Purpose | Stability |
| --- | --- | --- |
| 1 · Data & Evidence | Common records for KPIs, baselines, sources, and supporting evidence | Standard model |
| 2 · Value Accounting | Classification, lineage, attribution, and evidence-adjustment rules | Standard model; assumptions require validation |
| 3 · Instruments | Four reusable instruments carried across stages | Standard |
| 4 · Lifecycle & Governance | Stage sequence, gates, owners, and review cadence | Standard |
| 5 · Engagement & Commercial | Engagement scope, deliverables, responsibilities, and service design | Specialized; pricing excluded from this public overview |

---

## 3. The five-stage lifecycle

Each stage has a question, a primary deliverable, and an accountable decision owner. Stage 5 returns to discovery as new opportunities emerge.

```mermaid
flowchart LR
    S1["1 · Discovery"]
    S2["2 · Baseline"]
    S3["3 · Transformation"]
    S4["4 · Realization"]
    S5["5 · Value as a Service"]
    S1 -->|"Gate A"| S2
    S2 -->|"Gate B"| S3
    S3 -->|"Gate C"| S4
    S4 -->|"Gate D"| S5
    S5 -. "new opportunities" .-> S1
```

| Stage | Core question | Primary deliverable | Gate owner | Gate criterion |
| --- | --- | --- | --- | --- |
| 1 · Discovery | What is preventing business objectives, and is it worth solving? | Business Value Opportunity Map | Executive sponsor | Selected problems are material and worth measuring |
| 2 · Baseline | What is current performance, and what happens without intervention? | Value Measurement Charter | Business owner + finance | Baseline and measurement method approved in writing |
| 3 · Transformation | What changes will create value, and how will they be measured? | Value Transformation Roadmap | Sponsor + finance | Business case and credible measurement plan approved |
| 4 · Realization | What value was created, and how confidently can it be attributed? | Value Realization Report | Business owner + finance | Benefits accepted at the agreed verification level |
| 5 · Value as a Service | How is value sustained, expanded, and reinvested? | Continuous Value Performance Scoreboard | Steering group | Each cycle identifies persistent benefits, corrective actions, and investment priorities |

Indicative durations remain pilot assumptions: Discovery 1–2 weeks; Baseline 1–3 weeks; Transformation 2–12 weeks; Realization 30–90 days after go-live; recurring reviews monthly and quarterly.

---

## 4. Value accounting engine (Layer 2)

The engine defines how operational changes become traceable benefit claims and, after review, finance-accepted value.

### 4.1 Value taxonomy

| Category | Measurement focus |
| --- | --- |
| Revenue growth | Attributable revenue and margin improvement |
| Cost & productivity | Actual expense reduction and separately reported capacity released |
| Process & operational | Throughput, quality, cycle time, and reliability |
| Decision & workforce | Decision quality, adoption, and workforce effectiveness |
| Capital & asset efficiency | Asset utilization and working-capital improvements |
| Risk & resilience | Reduced exposure and improved continuity, with explicit assumptions |
| Customer value | Customer outcomes and their evidenced economic contribution |

These categories organize measurement; their inclusion does not establish methodological originality. The proposed customer-value treatment remains under validation.

### 4.2 Value lineage

Every counted benefit must connect investment, capability, adoption, operational outcome, and accepted enterprise value.

| Link | Question | Illustrative QSR food-waste example |
| --- | --- | --- |
| Investment | What resources were committed? | Documented implementation and ongoing operating inputs |
| Capability | What now exists? | Forecasting and preparation recommendations at pilot sites |
| Adoption | Is it actually used? | Preparation-sheet usage tracked across operating days |
| Outcome | What changed operationally? | Waste relative to sales compared with baseline and comparison sites |
| Enterprise Value | What did finance accept? | Reconciled waste reduction, adjusted for attribution and relevant costs |

The example illustrates the method; it is not a reported client result.

### 4.3 Verification levels and haircuts

The preliminary framework applies an evidence adjustment to estimated gross benefits:

| Level | Evidence standard | Proposed haircut | Counted share of estimated benefit |
| --- | --- | --- | --- |
| 1 | Qualitative / estimated | 50% | 50% |
| 2 | Operational data, single source | 25% | 75% |
| 3 | Operational data + finance reconciliation | 10% | 90% |
| 4 | Finance-grade, independently verifiable | 0% | 100% |

These percentages are **working assumptions for buyer and independent finance validation**, not established accounting standards. An evidence-adjusted estimate is not automatically a realized or finance-accepted benefit. Attribution, double counting, relevant costs, and the applicable measurement period still require review.

### 4.4 What is deliberately *not* counted

- Freed hours are reported as capacity unless a corresponding expense reduction is evidenced.
- Lower inventory is treated as working-capital improvement, not automatically as income.
- Deployed capability without adoption is not counted as realized value.
- The same economic benefit must not be counted again under a second category.

---

## 5. Core instruments (Layer 3)

Four reusable instruments accumulate evidence across the lifecycle. Stage-specific roadmaps and reports draw from these records.

| Instrument | Born in | Holds | Consumed by |
| --- | --- | --- | --- |
| **Opportunity Map** | Stage 1 | Problem, process, owner, preliminary exposure, and evidence gaps | Baseline scoping |
| **Measurement Charter** | Stage 2 | KPIs, baseline period, counterfactual, targets, formulas, and data ownership | Transformation and realization |
| **Value Register** | Stages 3–4 | Benefit lineage, verification level, evidence, and adjusted value | Recurring monitoring |
| **Value Scoreboard** | Stage 5 | KPIs, unit economics, accepted benefits, and leakage flags | Executive reviews and new opportunity discovery |

---

## 6. Governance, gates, and cadence (Layer 4)

### 6.1 Gate model

Each gate is a written decision by a named owner: **proceed** or **revise/stop**. Gate records preserve evidence, assumptions, responsibility, and acceptance criteria.

### 6.2 Operating cadence (Stage 5)

| Cadence | Review focus |
| --- | --- |
| Weekly | Operational exceptions, adoption, and deviations |
| Monthly | KPIs, unit economics, verified benefits, and corrective actions |
| Quarterly | Executive decisions to scale, redirect, or stop; value-leakage review |
| Annual | Strategic reassessment, realized returns, and new targets |

### 6.3 Value-leakage watch-list

- **Assets:** unused software, idle capacity, and unused models.
- **Methods:** siloed processes and workflows that have not been redesigned.
- **People:** low-value work, weak adoption, and unclear ownership.

---

## 7. Data model (Layer 1)

The conceptual model carries evidence and value across an engagement. It is a reference schema, not a claim that a production database implements every entity and relationship.

```mermaid
erDiagram
    ENGAGEMENT ||--o{ OPPORTUNITY : contains
    OPPORTUNITY ||--o{ BASELINE : measured_by
    OPPORTUNITY ||--o{ INITIATIVE : addressed_by
    INITIATIVE ||--o{ BENEFIT : produces
    BENEFIT ||--o{ VERIFICATION : reviewed_through
    BENEFIT }o--|| VALUE_CATEGORY : classified_as
    BENEFIT ||--o{ EVIDENCE : supported_by
    ENGAGEMENT ||--o{ SCOREBOARD : monitored_by
    BENEFIT }o--o{ KPI : tracked_by

    ENGAGEMENT {
        string id
        string client
        string vertical
        string stage
    }
    OPPORTUNITY {
        string id
        string problem
        string process
        string owner
        decimal exposure
    }
    BASELINE {
        string kpi
        string period
        string counterfactual
        decimal value
    }
    INITIATIVE {
        string id
        decimal investment
        decimal run_cost
        string status
    }
    BENEFIT {
        string id
        decimal gross
        decimal risk_adjusted
        string category
    }
    VERIFICATION {
        int level
        decimal haircut
        string reconciled_by
    }
    EVIDENCE {
        string source
        date verified_on
        string type
    }
    VALUE_CATEGORY {
        string id
        string name
    }
    KPI {
        string id
        string definition
        string unit
    }
    SCOREBOARD {
        string cadence
        date last_review
        string decision
    }
```

Repeated baselines, verification reviews, and scoreboard cycles support longitudinal measurement. Implementation should preserve the approved history rather than overwrite previous decisions.

---

## 8. Technology & tooling architecture

The method is tool-agnostic. The reference architecture uses AI assistance for intake, scoring, and monitoring while keeping materiality, investment, and benefit acceptance with people.

```mermaid
flowchart TB
    Interviews["Owner interviews"]
    Data["Financial and operational data"]
    Intake["Intake assistance"]
    Store[("Canonical evidence and value records")]
    Score["Rubric-based scoring"]
    Monitor["Monitoring and leakage detection"]
    Dashboard["Gate and value dashboards"]
    Export["CSV export; API integration concept"]
    Human{"Human decision"}

    Interviews --> Intake --> Store
    Data --> Store
    Store --> Score --> Dashboard
    Store --> Monitor --> Dashboard
    Store --> Export
    Dashboard --> Human
    Human -->|"approved decisions"| Store
```

**Reference components reported as built in the preliminary framework document:**

- **VaaS Validation Workbench:** a single-page application with gate-threshold dashboards, AI-assisted interview scoring, and CSV export.
- **Capture workbooks (EN/ES):** eight-tab Excel models covering Question Bank, Responses, Interviews, Gate Dashboard, Formula Guide, CSV Export, Instructions, and Lists. Stable English field names support a common importer.

The source document identifies these components as built; this overview does not independently certify their production readiness. Autonomous monitoring, API integration, and the full canonical persistence model remain reference-architecture capabilities unless separately demonstrated.

---

## 9. Commercial architecture (Layer 5)

One measurement method supports five engagement types. Pricing, fee structures, and commercial terms are omitted from this public architecture.

| Engagement | Scope and output |
| --- | --- |
| Discovery + Baseline | Prioritized opportunities and an agreed measurement charter |
| Proof of Value | Bounded pilot that tests both the intervention and its measurement |
| Transformation | Governed implementation linked to measurable business outcomes |
| Realization | Reconciled benefit evidence and a value realization report |
| Value as a Service | Recurring measurement, corrective action, and reinvestment decisions |

Baseline and verification rules are established before outcome-related commitments. Client decisions, market conditions, and execution quality remain explicit attribution considerations.

---

## 10. Open questions for v1.1

- Do owner-led businesses see enough value in finance-grade measurement to adopt it as a recurring discipline?
- Who acts as finance owner where no controller exists?
- Are the proposed evidence adjustments acceptable to buyers and independent finance reviewers?
- Which first vertical provides the fastest credible baseline: hospitality/QSR food waste or service-business lead-to-cash?
- Which attribution methods, review periods, and acceptance rules are practical for pilot engagements?
- Which reference-tool capabilities are ready for operational use, and which still require validation?

---

## 11. Originality note

The stage packaging, gate design, verification levels, evidence-adjustment percentages, customer-value treatment, and SMB measurement assumptions are proposed framework elements under validation.

This public overview makes no claim of patentability, exclusive ownership of common value-management concepts, or third-party endorsement. The full source framework identifies external methodological influences; detailed attribution and intellectual-property review remain separate work.

---

© Victor Mastache. All rights reserved.
