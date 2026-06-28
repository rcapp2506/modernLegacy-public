[Italiano](README.md) · **English**

# modernLegacy — AI-assisted mainframe modernization

**modernLegacy** is an industrial method for migrating legacy z/OS applications
(PL/I batch, COBOL CICS online, ASSEMBLER utilities) to modern Java-based
stacks, combining **AI agents**, **parametric conventions**, and an
**automated QA** layer that makes the process repeatable, measurable, and
scalable across portfolios of hundreds of programs.

> **Note** — This repository describes the *method*. The platform code, the
> operational conventions, and client source code are **proprietary** and not
> included here. No client data or code is present in this repository.

---

## The problem

Core banking and insurance systems still rest largely on mainframe
applications written decades ago. Manual rewrites are slow, costly, and risky;
automatic transpilation produces "Java that speaks COBOL," hard to maintain.
Between the two, what's missing is a method that pairs the productivity of AI
with the engineering discipline a banking environment demands.

## The principles of the method

**1. A pipeline of agents, not "a prompt."**
Migration is a staged process, each stage owned by a specialized agent: source
extraction, reverse engineering, transformation, test generation,
documentation. Every stage produces verifiable artifacts versioned in Git.

**2. Pattern-based, convention-driven.**
All context-specific knowledge (the client's coding standards, internal
libraries, technology mappings) lives in **parametric convention files**, not
in the pipeline code. The pipeline is invariant: for a new client or a new
layer you write a new convention, not new code. This is what makes the method
reusable and marginal costs decreasing.

**3. Standardized internal libraries are the feasibility lever.**
Almost every large mainframe installation has internal libraries that
standardize data access and transaction handling. Identifying them early,
during the study phase, turns migration from a high-risk architectural
redesign into a **pattern-driven transformation** — and it is the first thing
to verify in a feasibility assessment.

**4. Quality is an automated gate, not a review.**
Every migrated program passes through a chain of automated gates; human review
is reserved for complex cases or failures. It is automated QA, not code
generation, that is the real throughput multiplier.

**5. Parallel streams, AI + developers.**
Batch and online run on parallel streams, each with dedicated AI instances and
a team of developers on watch. AI does the volume; people make the decisions.

## The pipeline

```mermaid
flowchart LR
    A[Mainframe<br/>sources] --> B[fetch<br/>agent]
    B --> C[analysis agent<br/><i>reverse engineering</i>]
    C --> D[migration<br/>agent]
    D --> E[test-gen<br/>agent]
    E --> F[documentation<br/>agent]
    G[(Parametric<br/>conventions)] -.-> C & D & E & F
    D --> H{6 QA gates}
    E --> H
    H -->|pass| I[(Git:<br/>code + tests + docs)]
    H -->|fail| J[Human review] --> D
```

## The six QA gates

| Gate | What it checks |
|------|----------------|
| **AutoCompile** | The migrated code compiles on the target stack |
| **StaticAnalysis** | Quality and standards compliance (static analysis) |
| **AutoTest** | Generated tests pass, with coverage thresholds |
| **OutputComparator** | Given the same input, output matches the legacy |
| **BmsValidator** | Migrated screen maps are consistent with the originals |
| **TrxCoverage** | Every transaction in the catalog is covered |

The **OutputComparator** is the heart of the functional-equivalence guarantee:
the migrated code is not *judged*, it is *compared* against the behavior of the
original system.

## Discipline around legacy bugs

Reverse engineering often surfaces latent bugs in the original sources (array
overflows, wrong sort orders, critical lines commented out). The method calls
for a formal **bug inventory** (BUG-01…BUG-N): every anomaly is tracked, the
preserve/fix decision is explicit, and the fix is propagated consistently
across migrated code, test scenarios, and documentation.

## Scope

The default contractual boundary is **acceptance testing** (*collaudo*), not
go-live: in a banking context, production release follows the client's own
processes and responsibilities, and an honest scope is part of the method.

## Typical stack

- **Source**: IBM z/OS — PL/I, COBOL/CICS, ASSEMBLER (HLASM), DB2, VSAM, JCL
- **Target**: Java 17, Spring Batch (batch), Spring MVC (online), DB2 via JDBC, DB2 SQL PL
- **QA**: build automation, static analysis, unit tests with coverage measurement

---

*Read more: [docs/methodology.md](docs/methodology.md)*

*© 2026 — All rights reserved. This material describes a proprietary
methodology; its publication grants no license to use or reproduce it.*
