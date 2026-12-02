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
    A["<b>Raw SVG</b><br/>gaps<br/>duplicate cuts<br/>fragmented paths"] --> B["<b>Optimizer</b><br/>close gaps<br/>merge paths<br/>remove overlaps"] --> C["<b>Output</b><br/>optimized SVG<br/>preview<br/>operation lengths<br/>estimated time"]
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
    A["1. Upload<br/>validate<br/>compare original and working preview"] --> B["2. Configure<br/>assign cut/engrave<br/>tolerance and cleanup"] --> C["3. Inspect<br/>manufacturing options<br/>warnings and statistics"] --> D["4. Save<br/>download SVG<br/>sign in to save or reopen"]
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
flowchart TB
    subgraph Browser
        direction LR
        UI["SvelteKit UI"] --> VAL["SVG validation"] --> GEO["Paper.js + TypeScript geometry"] --> CAN["Canvas overlap candidates"] --> VER["Geometric verification"] --> OUT["SVG preview / export"]
    end
    subgraph Server
        direction LR
        SK["SvelteKit server"] --> AUTH["Better Auth + Prisma"] --> DB[("PostgreSQL")]
    end
    Browser <--> Server
    DESK["Electrobun + Bun<br/>(planned desktop wrapper, shared web UI)"] -.-> Browser
```

- Browser: SvelteKit UI → SVG validation → Paper.js + TypeScript geometry.
- Canvas overlap candidates → geometric verification → SVG preview/export.
- SvelteKit server → Better Auth + Prisma → PostgreSQL.
- Electrobun + Bun: planned desktop wrapper; shared web UI.

---

## SVG input and geometric cleanup

```mermaid
flowchart LR
    A["<b>DOMParser</b><br/>validate XML<br/>normalize units and transforms"] --> B["<b>Paper.js</b><br/>paths, curves,<br/>endpoints and lengths"] --> C["<b>TypeScript</b><br/>tolerance-based matching<br/>orientation-aware joining"] --> D["<b>Safeguards</b><br/>reject unsafe SVG content<br/>retain original, warn on ambiguity"]
```

- **DOMParser:** validate XML; normalize units and transforms.
- **Paper.js:** paths, curves, endpoints and lengths.
- **TypeScript:** tolerance-based matching and orientation-aware joining.
- Reject unsafe SVG content; retain original and warn on ambiguity.

---

## Hybrid overlap detection

| Rendering (black, 30% opacity per path) | Effective opacity | Meaning |
| --- | --- | --- |
| One stroke | 30% | Normal geometry |
| Two coincident strokes | 51% | **Candidate** duplicate |

```mermaid
flowchart LR
    A["Render each path<br/>on hidden Canvas"] --> B["Dark regions<br/>= candidates<br/>(not proof)"] --> C["Verify coincident<br/>intervals"] --> D["Split and remove only<br/>redundant sections"]
```

- Render individual paths in black at 30% opacity on a hidden Canvas.
- One stroke: 30%; two coincident strokes: 51% effective opacity.
- Dark regions suggest candidates, not proof of duplicate geometry.
- Verify coincident intervals; split and remove only redundant sections.

---

## Nesting and common-line cutting

```text
+--------------------------- Sheet (width x height) ---------------------------+
|  +------------------+--------------+     +-----------+                       |
|  |     Part A       |    Part B    |     |  Part D   |                       |
|  |                  ‖              |     +-----------+                       |
|  +------------------+--------------+                                         |
|  |            Part C               |   ‖ = shared edge, cut once             |
|  +---------------------------------+   spacing and rotation configurable     |
+------------------------------------------------------------------------------+
```

- Paper.js bounds + TypeScript rectangle-packing heuristic.
- Inputs: sheet width, height, spacing and allowed rotation.
- Detect touching compatible straight edges; cut shared interval once.
- Keep part identities; report unplaced shapes and conflicts.

---

## Kerf compensation and microjoints

```text
   Outer contour: offset OUTWARD by kerf/2
   .  .  .  .  .  .  .  .  .  .  .  .  .
   .   +---------------------------+   .
   .   |        (part)             |   .
   .   |       .  .  .             |   .
   .   |      . hole .   <- offset INWARD by kerf/2
   .   |       .  .  .             |   .
   .   +----------   ------------- +   .      gap = microjoint (tab)
   .  .  .  .  .  .  .  .  .  .  .  .  .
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
    A["Native SVG<br/>side-by-side previews<br/>zoom and pan"] --> B["Operation colors<br/>black cut, red engrave<br/>(configurable)"] --> C["Paper.js<br/>final length per operation (mm)"] --> D["XMLSerializer<br/>export controlled SVG geometry"]
```

> **Estimated time = cut length / cut speed + engrave length / engrave speed**

- Native SVG: side-by-side previews, zoom and pan.
- Configurable operation colors: black cut, red engrave by default.
- Paper.js: final path length per operation in mm.
- XMLSerializer: export controlled SVG geometry.

---

## Accounts, persistence and security

```mermaid
flowchart LR
    U["User"] --> A["Better Auth<br/>email/password + sessions"] --> P["Prisma"] --> D[("PostgreSQL<br/>users, projects,<br/>SVG text, settings")]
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
    W1["<b>Weeks 1–2</b><br/>setup, SVG fixtures,<br/>Paper.js and packaging prototypes"] --> W2["<b>Weeks 3–5</b><br/>cleanup, hybrid overlap detection,<br/>preview and export"] --> W3["<b>Weeks 6–8</b><br/>nesting, common-line cutting,<br/>kerf and tabs"] --> W4["<b>Weeks 9–11</b><br/>accounts, persistence,<br/>statistics and integration"] --> W5["<b>Weeks 12–14</b><br/>testing, desktop packaging,<br/>documentation and demo"]
```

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
