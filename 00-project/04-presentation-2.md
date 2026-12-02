---
project_outline: "[[00-project/01-project-outline]]"
title: "SVG Optimizer for Laser Cutting"
text-scale: 92%
h1-scale: 88%
h2-scale: 90%
table-scale: 80%
---

<!-- @slide Project title -->
# SVG Optimizer Software for Laser Cutting

Author: Azam Zuraiz  
Neptun: CNWOG5  
Supervisor: Gergely LABORCI  
Project ID: 2026-LG-04

---

<!-- @slide Specification summary -->
# Specification summary

## Problem and objective

```mermaid
flowchart LR
    A["Raw SVG"] --> B["Optimizer"] --> C["Optimized SVG"]
```

- SVG drawings may contain **gaps, duplicate cuts and fragmented paths**.
- Prepare manufacturing-ready vector geometry **without rebuilding a vector editor**.
- Output: optimized SVG, preview, operation lengths and estimated time.

---

<!-- @slide Complete required scope -->
# Complete required scope

| Area | Required scope |
|---|---|
| **Core** | Upload, validate, close gaps, merge paths, remove overlaps |
| **Manufacturing** | Operation colors, nesting, common-line cutting, kerf and microjoints |
| **Output** | Preview, lengths, time estimate and SVG download |
| **Accounts** | Registration, login and persistent saved projects |

---

<!-- @slide Main user journeys -->
# Main user journeys and requirements

## From drawing to optimized SVG

```mermaid
flowchart LR
    A["Upload"] --> B["Configure"] --> C["Inspect"] --> D["Save"]
```

1. Upload → validate → compare original and working preview.
2. Assign cut/engrave operations; configure tolerance and cleanup.
3. Apply manufacturing options; inspect warnings and statistics.
4. Download SVG; sign in to save or reopen a project.

---

<!-- @slide Acceptance criteria -->
# Acceptance criteria

| Area | Criterion |
|---|---|
| **Joining** | Endpoints within tolerance join only when unambiguous. |
| **Overlaps** | Confirmed duplicate sections appear once; crossings remain intact. |
| **Manufacturing** | Nested parts fit the sheet; tabs and kerf use physical dimensions. |
| **Export** | Export preserves scale and operation colors; saved projects reload. |

---

<!-- @slide Initial technical proposal -->
# Initial technical proposal

## System architecture

```mermaid
flowchart LR
    B["Browser UI"] --> S["SvelteKit server"] --> D[("PostgreSQL")]
    E["Electrobun + Bun"] -.-> B
```

- Browser: SvelteKit UI → SVG validation → Paper.js + TypeScript geometry.
- Canvas overlap candidates → geometric verification → SVG preview/export.
- SvelteKit server → Better Auth + Prisma → PostgreSQL.
- Electrobun + Bun: planned desktop wrapper; shared web UI.

---

<!-- @slide SVG input and cleanup -->
# SVG input and geometric cleanup

```mermaid
flowchart LR
    A["DOMParser"] --> B["Paper.js"] --> C["TypeScript"] --> D["Safeguards"]
```

- **DOMParser:** validate XML; normalize units and transforms.
- **Paper.js:** paths, curves, endpoints and lengths.
- **TypeScript:** tolerance-based matching and orientation-aware joining.
- Reject unsafe SVG content; retain original and warn on ambiguity.

---

<!-- @slide Hybrid overlap detection -->
# Hybrid overlap detection

```mermaid
flowchart LR
    A["Render"] --> B["Candidates"] --> C["Verify"] --> D["Remove"]
```

- Render individual paths in black at 30% opacity on a hidden Canvas.
- One stroke: 30%; two coincident strokes: 51% effective opacity.
- Dark regions suggest candidates, not proof of duplicate geometry.
- Verify coincident intervals; split and remove only redundant sections.

---

<!-- @slide Nesting and common-line cutting -->
# Nesting and common-line cutting

```text
+-----+-----+   +----+
|  A  *  B  |   | D  |
+-----+-----+   +----+
|     C     |
+-----------+
* = shared edge, cut once
```

- Paper.js bounds + TypeScript rectangle-packing heuristic.
- Inputs: sheet width, height, spacing and allowed rotation.
- Detect touching compatible straight edges; cut shared interval once.
- Keep part identities; report unplaced shapes and conflicts.

---

<!-- @slide Kerf compensation and microjoints -->
# Kerf compensation and microjoints

```text
. . . . . . . . . .  outward
. +-------------+ .  offset
. |    (  )     | .  hole: inward
. +---  --------+ .  gap = tab
. . . . . . . . . .
```

- Kerf: compensate for material removed by the beam.
- Clipper2-compatible offset library; validate curve approximation.
- Outer contours offset outward; holes inward by half kerf.
- Manual tabs: split outer cut path and omit a short interval.

---

<!-- @slide Output and manufacturing statistics -->
# Output and manufacturing statistics

```mermaid
flowchart LR
    A["Preview"] --> B["Colors"] --> C["Lengths"] --> D["Export"]
```

- Native SVG: side-by-side previews, zoom and pan.
- Configurable operation colors: black cut, red engrave by default.
- Paper.js: final path length per operation in mm.
- Estimated time = cut length / cut speed + engrave length / engrave speed.
- XMLSerializer: export controlled SVG geometry.

---

<!-- @slide Accounts, persistence and security -->
# Accounts, persistence and security

```mermaid
flowchart LR
    U["User"] --> A["Better Auth"] --> P["Prisma"] --> D[("PostgreSQL")]
```

- **Better Auth:** email/password registration and sessions.
- **Prisma + PostgreSQL:** users, projects, SVG text and settings.
- Owner-only save, reopen, rename and delete.
- Validate inputs; keep secrets and private files out of Git.

---

<!-- @slide Technology choices and packaging -->
# Technology choices and packaging

| Area | Choice |
|---|---|
| **Framework** | SvelteKit required; TypeScript preferred over plain JavaScript |
| **Geometry / preview** | Paper.js over Maker.js initially; native SVG over Canvas for preview |
| **Runtime** | Node.js + npm for web build and server; Electrobun + Bun for desktop |
| **Quality** | Vitest, Playwright and Git/GitHub for quality and version control |

---

<!-- @slide Semester 2: weeks 1–8 -->
# Semester-2 implementation plan

## 14-week implementation roadmap

| Weeks | Work |
|---|---|
| **1–2** | Setup, SVG fixtures, Paper.js and packaging prototypes. |
| **3–5** | Cleanup, hybrid overlap detection, preview and export. |
| **6–8** | Nesting, common-line cutting, kerf and tabs. |

---

<!-- @slide Semester 2: weeks 9–14 -->
# Semester-2 implementation plan

| Weeks | Work |
|---|---|
| **9–11** | Accounts, persistence, statistics and integration. |
| **12–14** | Testing, desktop packaging, documentation and demo. |

---

<!-- @slide Open risks -->
# Open risks and next steps

## Validation and risk mitigation

| Risk | Mitigation |
|---|---|
| **Geometry:** ambiguous curves, units and tolerance | Fixtures and warnings. |
| **Performance** | Candidate filtering, benchmarks; Web Workers if needed. |
| **Manufacturing** | Test scale, colors and feature interactions in external software. |

---

<!-- @slide Risks and next steps -->
# Risks and next steps

| Risk | Mitigation |
|---|---|
| **Security** | Sanitize SVGs, enforce ownership and protect secrets. |

**Next:** prototype overlap detection, kerf library and Electrobun integration.
