---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# SVG Optimizer Software for Laser Cutting

**Author:** Azam Zuraiz  
**Neptun:** CNWOG5  
**Supervisor:** Gergely LABORCI  
**Project ID:** 2026-LG-04

---

## Specification summary

### Problem and objective

```mermaid
flowchart LR
    A["Raw SVG"] --> B["Optimizer"] --> C["Optimized SVG"]
```

- **Problem:** SVG drawings may contain gaps, duplicate cuts and fragmented paths.
- **Objective:** prepare manufacturing-ready vector geometry **without rebuilding a vector editor**.
- **Output:** optimized SVG, preview, operation lengths and estimated time.

---

## Complete required scope

| Core | Manufacturing | Output | Accounts |
| --- | --- | --- | --- |
| Upload | Operation colors | Preview | Registration |
| Validate | Nesting | Lengths | Login |
| Close gaps | Common-line cutting | Time estimate | Persistent saved projects |
| Merge paths | Kerf | SVG download | |
| Remove overlaps | Microjoints | | |

---

## Main user journeys and requirements

### From drawing to optimized SVG

```mermaid
flowchart LR
    A["Upload"] --> B["Configure"] --> C["Inspect"] --> D["Save"]
```

- Upload → validate → compare original and working preview.
- Assign cut/engrave operations; configure tolerance and cleanup.
- Apply manufacturing options; inspect warnings and statistics.
- Download SVG; sign in to save or reopen a project.

---

## Acceptance criteria

| Area | Criterion |
| --- | --- |
| ✅ **Joining** | Endpoints within tolerance join only when unambiguous. |
| ✅ **Overlaps** | Confirmed duplicate sections appear once; crossings remain intact. |
| ✅ **Manufacturing** | Nested parts fit the sheet; tabs and kerf use physical dimensions. |
| ✅ **Export** | Export preserves scale and operation colors; saved projects reload. |

---

## Initial technical proposal

### System architecture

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

## SVG input and geometric cleanup

```mermaid
flowchart LR
    A["DOMParser"] --> B["Paper.js"] --> C["TypeScript"] --> D["Safeguards"]
```

- **DOMParser:** validate XML; normalize units and transforms.
- **Paper.js:** paths, curves, endpoints and lengths.
- **TypeScript:** tolerance-based matching and orientation-aware joining.
- Reject unsafe SVG content; retain original and warn on ambiguity.

---

## Hybrid overlap detection

```mermaid
flowchart LR
    A["Render"] --> B["Candidates"] --> C["Verify"] --> D["Remove"]
```

- Render individual paths in black at 30% opacity on a hidden Canvas.
- One stroke: 30%; two coincident strokes: 51% effective opacity.
- Dark regions suggest candidates, not proof of duplicate geometry.
- Verify coincident intervals; split and remove only redundant sections.

---

## Nesting and common-line cutting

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

## Kerf compensation and microjoints

```text
. . . . . . . . . .  outward
. +-------------+ .  offset
. |    (  )     | .  hole: inward
. +---  --------+ .  gap = tab
. . . . . . . . . .
```

| Feature | Rule |
| --- | --- |
| **Kerf** | Compensate for material removed by the beam |
| **Offset** | Clipper2-compatible library; validate curve approximation |
| **Contours** | Outer offset outward; holes inward by half kerf |
| **Tabs** | Manual: split outer cut path and omit a short interval |

---

## Output and manufacturing statistics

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

## Accounts, persistence and security

```mermaid
flowchart LR
    U["User"] --> A["Better Auth"] --> P["Prisma"] --> D[("PostgreSQL")]
```

- **Better Auth:** email/password registration and sessions.
- **Prisma + PostgreSQL:** users, projects, SVG text and settings.
- **Owner-only** save, reopen, rename and delete.
- Validate inputs; keep secrets and private files out of Git.

---

## Technology choices and packaging

| Area | Choice |
| --- | --- |
| **Framework** | SvelteKit required; TypeScript preferred over plain JavaScript |
| **Geometry / preview** | Paper.js over Maker.js initially; native SVG over Canvas for preview |
| **Runtime** | Node.js + npm for web build and server; Electrobun + Bun for desktop |
| **Quality** | Vitest, Playwright and Git/GitHub for quality and version control |

---

## Semester-2 implementation plan

### 14-week implementation roadmap

```mermaid
flowchart LR
    A["Wk 1–2"] --> B["Wk 3–5"] --> C["Wk 6–8"] --> D["Wk 9–11"] --> E["Wk 12–14"]
```

- **Weeks 1–2:** setup, SVG fixtures, Paper.js and packaging prototypes.
- **Weeks 3–5:** cleanup, hybrid overlap detection, preview and export.
- **Weeks 6–8:** nesting, common-line cutting, kerf and tabs.
- **Weeks 9–11:** accounts, persistence, statistics and integration.
- **Weeks 12–14:** testing, desktop packaging, documentation and demo.

---

## Open risks and next steps

### Validation and risk mitigation

| Risk | Mitigation |
| --- | --- |
| **Geometry:** ambiguous curves, units, tolerance | Fixtures and warnings |
| **Performance** | Candidate filtering, benchmarks; Web Workers if needed |
| **Manufacturing** | Test scale, colors and feature interactions in external software |
| **Security** | Sanitize SVGs, enforce ownership and protect secrets |

**Next:** prototype overlap detection, kerf library and Electrobun integration.
