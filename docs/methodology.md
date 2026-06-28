[Italiano](metodologia.md) · **English**

# The methodology in detail

This document expands on the **modernLegacy** method described in the
[README](../README.en.md). It describes the *conceptual how*; the
implementations (platform code, operational conventions, agent prompts) are
proprietary and not published.

## 1. The phases

**Study phase (feasibility assessment).**
Before committing to timelines and volumes, the application portfolio is
studied through three questions: which technologies and how many programs per
type; which internal libraries standardize data access and transaction
handling, and how pervasively; which architectural risks remain open. The
outcome is not a "yes/no" but a map: what is transformable by pattern, what
requires redesign, what is best not migrated.

**Building the conventions.**
For each standardized layer identified, a parametric convention is built
describing the legacy→target mapping: how source-code patterns translate into
target-stack patterns. The convention is the only client-specific artifact:
the pipeline that consumes it stays identical.

**Mass migration.**
Programs flow through the pipeline on parallel streams (typically batch and
online separated). Each program produces a complete package: migrated code,
tests, technical documentation, gate results.

**Acceptance.**
The package enters the client's acceptance process. Output-to-output
comparison against the legacy is the primary evidence brought to acceptance
testing.

## 2. Why conventions change the economics

In a case-by-case approach, each program is a small project: cost is linear in
the number of programs and quality depends on who does the work. With
conventions the cost moves upstream, once per layer: the individual migration
becomes repeated application of verified patterns. The practical consequences:

- quality **variance** between programs collapses, because the translation
  isn't reinvented each time;
- the pipeline **scales horizontally**: more AI instances in parallel on the
  same patterns;
- know-how **accumulates** in a reusable artifact instead of in people's heads;
- from the second portfolio onward, much of the upstream work is already done.

## 3. The role of internal libraries

The classic obstacle in CICS migration is that each online program weaves
business logic, screen handling, and transaction orchestration together
idiosyncratically. But when the client has an internal library that
standardizes these aspects, the idiosyncrasy is only apparent: underneath lies
a finite number of patterns. The study phase exists precisely to verify how
much this standardization covers — data access, screen flow, or both — because
approach, risk, and timelines all depend on it. It is the single factor with
the most impact on feasibility.

## 4. The gates as a multiplier

AI code generation is fast; the bottleneck is verification. That's why the
method invests more in the gates than in generation:

1. **AutoCompile** — eliminates syntax and dependency errors immediately;
2. **StaticAnalysis** — enforces uniform standards before any human eye;
3. **AutoTest** — runs the generated tests with minimum coverage thresholds;
4. **OutputComparator** — re-runs scenarios with the same inputs as the legacy
   and compares outputs byte-by-byte or field-by-field;
5. **BmsValidator** — for online, checks that migrated screen maps are
   consistent with the originals;
6. **TrxCoverage** — verifies that the transaction catalog is entirely covered
   by the migration.

Human review steps in **by exception**: high-complexity programs or failed
gates. This cuts review time per program by an order of magnitude and is what
makes the daily throughput sustainable.

## 5. Legacy bugs are a deliverable

A valuable side effect of systematic reverse engineering is that the source's
latent bugs surface: out-of-bounds array accesses, swapped fields, critical
lines commented out years ago. Systems that "have always worked" also work
*because* of errors that everything downstream has adapted to. The method
treats them as deliverables:

- every anomaly enters a formal **inventory** (BUG-01…BUG-N);
- for each, an explicit decision is made: **preserve** the behavior (when
  downstream systems have adapted to it) or **fix** it;
- the decision is propagated consistently across code, tests, and
  documentation, so acceptance testing doesn't uncover "mysterious"
  divergences.

## 6. What the method does not promise

- It does not promise **go-live**: the standard scope is acceptance testing,
  because production release belongs to the client's processes.
- It does not promise to migrate **everything**: the study phase may conclude
  that parts of the portfolio are better retired or re-engineered separately.
- It does not replace **developers**: it redistributes their time from
  repetitive translations to the decisions that matter.

---

*© 2026 — All rights reserved.*
