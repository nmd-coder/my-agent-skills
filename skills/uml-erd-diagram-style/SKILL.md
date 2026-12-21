---
name: uml-erd-diagram-style
description: Standard style, visual formatting, and modeling conventions for drawing Use Case, Analysis Class (BCE per Use Case, Robustness overview, System Entity), Screen Class («screen» / «form»), Screen Navigation, Analysis Sequence (Robustness lifelines), Screen Sequence / Collaboration (Screen/Form lifelines), and Entity Relationship (ERD — logical & physical) diagrams extracted from Visual Paradigm (.vpp) project standards. Use this skill whenever the user asks to draw, design, review, format, or generate Mermaid/PlantUML/Visual Paradigm specs for any of these UML/ERD diagrams or asks to apply the team's diagram style and naming conventions.
---

# UML & ERD Diagram Style Guide

Standardized visual formatting, layout rules, and modeling conventions for **Use Case**, **Analysis Class**, **Screen Class**, **Screen Navigation**, **Analysis Sequence**, **Screen Sequence / Collaboration**, and **ERD** diagrams, distilled from Visual Paradigm (`.vpp`) project templates.

## Universal Visual Style (Visual Paradigm & Diagram Renderers)

Apply these defaults across all 4 diagram types unless overridden by diagram-specific rules:

| Property | Standard Value | Notes |
| --- | --- | --- |
| **Font (Shapes)** | `Times New Roman`, 14pt, `#000000` | Used for Actors, Use Cases, Classes, Lifelines, Tables |
| **Font (Connectors)** | `Dialog`, `#000000` | Used for Association labels, Messages, FK labels |
| **Primary Shape Fill** | `#FFFFFF` (`rgb(255, 255, 255)`) | Clean solid white fill for all UML & ERD shapes |
| **Borders & Lines** | `#000000`, `1.0px` solid | Sharp black outlines and connectors |
| **Connector Routing** | Straight direct lines without bends/kinks for **Use Case, Class (Analysis & Screen), and Screen Navigation**; Orthogonal (`connectorStyle=1`) Crow's Foot for **ERD** | `paintConnectorThroughLabel=1` (labels sit cleanly on lines) |
| **Grid & Frame** | `gridWidth=10`, `gridVisible=F`, `showDiagramFrame=F` | Clean white canvas without outer diagram frame |

## Quick Reference by Diagram Type

| Diagram | Architecture / Style | Naming Convention | Detailed Reference |
| --- | --- | --- | --- |
| **Use Case** | Actor + Oval UseCases (no system/outer frame, straight lines); `«Include»`/`«Extend»` | Accented Vietnamese phrases by default (e.g., `Đăng ký`, `Xem bộ sưu tập`) | [references/use-case-diagram.md](references/use-case-diagram.md) |
| **Class (Analysis)** | BCE (`«boundary»`, `«control»`, `«entity»`) — 3-compartment boxes per UC, or Robustness icons for grouped overview | UI/Controller: `PascalCase` + `UI`/`Controller`; Entity: `UPPER_SNAKE_CASE` + `PascalCase` attrs; `1`/`*` multiplicity | [references/class-diagram.md](references/class-diagram.md) |
| **Class (Screen / UI)** | `«screen»` ◆── `«form»` (Composition); `«screen»` — `«screen»` (`Kích ...` action label) | `PascalCase` + `Screen`/`Form`; `camelCase` attrs; `+<<system>>navigate()` | [references/screen-class-diagram.md](references/screen-class-diagram.md) |
| **Screen Navigation** | Collapsed `«screen»` boxes, left → right, straight lines with `Kích ...` labels | `PascalCase` + `Screen` (no attrs/ops) | [references/screen-navigation-diagram.md](references/screen-navigation-diagram.md) |
| **Sequence (Analysis)** | Actor → Boundary (`⊢○`) → Control (`↺`) → Entity (`○` underlined) — Robustness icon headers | `instance : ClassName`; `1 → 1.1 → 1.1.1/1.1.2 → 1.2 → 1.3` self-call on UI (no return to Actor) | [references/sequence-diagram.md](references/sequence-diagram.md) |
| **Sequence (Screen / UI)** | Actor → Hub Screen → List Screen → Form(s) → Detail Screen — rectangular box headers | `instance : ClassName`; solid calls only; `<<system>>navigate()`; monotonic numbering | [references/screen-sequence-diagram.md](references/screen-sequence-diagram.md) |
| **ERD (Logical / Physical)** | Rounded `DBTable` + orthogonal Crow's Foot (solid identifying / dashed non-identifying) | Tables: `UPPER_SNAKE_CASE`; FK: `<RefEntity><PKAttr>`; `PK`/`FK`/`N`/`U` badges | [references/erd-diagram.md](references/erd-diagram.md) |

## Language Policy (Ngôn ngữ trong biểu đồ)

- **Vietnamese First**: All diagram content (Use Case names, Actor names, Class/Entity names, Attributes, Operations, Sequence messages, Lifelines, ERD table & column names, relationship labels) MUST be **primarily in Vietnamese**.
- **Limited English**: Only use English sparingly for standard technical terms/suffixes that have no natural Vietnamese equivalent or are industry-standard (e.g., `UI`, `Controller`, `Screen`, `Form`, `Admin`, `get`/`set`, `id`, `navigate`, or UML keywords like `«boundary»`, `«control»`, `«entity»`, `«screen»`, `«form»`, `«system»`, `«include»`, `«extend»`, `alt`, `opt`, `loop`, `PK`, `FK`). Avoid writing full English sentences, English domain nouns (`Order`, `Product`, `Customer`), or English action descriptions when Vietnamese equivalents exist (`DON_HANG`, `SAN_PHAM`, `KhachHang`).

## Workflow When Generating or Reviewing Diagrams

1. **Identify the diagram type(s)** requested (Use Case, Analysis Class, Screen Class, Analysis Sequence, Screen Sequence, ERD) and load the corresponding reference file in `references/`.
2. **Apply the naming conventions** strictly:
   - Keep Vietnamese domain terms consistent across Use Case → Analysis Class → Screen Class → Sequence → ERD (e.g., `XemBoSuuTap` Use Case → `XemBoSuuTapUI`, `XemBoSuuTapController`, `BO_SUU_TAP`, `BoSuuTapScreen`, `BoSuuTapForm`).
   - Do **not** mix accented and unaccented styles within the same identifier group.
3. **Choose the output format**:
   - **PlantUML / Mermaid**: Include `skinparam` / `%%{init}%%` theme directives matching `#FFFFFF` solid white fill, `#000000` borders, and `Times New Roman` font.
   - **Visual Paradigm (`.vpp`) / Specification**: List exact shapes, stereotypes, visibility, column types, and connector styles.
4. **Run the consistency check**:
   - Every Use Case with an Analysis Class/Sequence design uses the BCE triad (`*UI`, `*Controller`, `ENTITY`) with `-` / `+` visibility, omitted attribute types, full getter/setter + query/CRUD ops on `«entity»`, and `1`/`*` multiplicity on `Entity — Entity` only.
   - Every Use Case with a Screen Class design uses `«screen»` (`+<<system>>navigate()`) and embedded `«form»` classes connected by filled-diamond composition (`◆`), with accented `Kích ...` labels on `«screen» — «screen»` links.
   - Analysis Sequence diagrams use Robustness icon lifelines (`instance : ClassName`), dashed return arrows from Entity/Controller, and end every user action with a `UI -> UI` self-call (`x.3: hienThi...()`).
   - Screen Sequence/Collaboration diagrams use rectangular box lifelines (`instance : ClassName`), solid forward/navigation arrows only (`<<system>>navigate()`), monotonic hierarchical numbering, and no dashed return arrows to Actor.
   - Physical/Logical ERD tables match Entity classes (`UPPER_SNAKE_CASE`) with `<RefEntity><PKAttr>` FK names, `PK`/`FK`/`N`/`U` badges, solid identifying vs dashed non-identifying lines, and full (non-truncated) SQL data types on physical ERDs.
