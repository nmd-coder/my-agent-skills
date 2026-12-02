---
name: uml-erd-diagram-style
description: Standard style, visual formatting, and modeling conventions for drawing Use Case, Class (BCE/MVC), Sequence, and Entity Relationship (ERD) diagrams extracted from Visual Paradigm (.vpp) project standards. Use this skill whenever the user asks to draw, design, review, format, or generate Mermaid/PlantUML/Visual Paradigm specs for Use Case diagrams, Class diagrams, Sequence diagrams, or ERDs (physical or logical), or asks to apply the team's diagram style and naming conventions.
---

# UML & ERD Diagram Style Guide

Standardized visual formatting, layout rules, and modeling conventions for **Use Case**, **Class**, **Sequence**, and **ERD** diagrams, distilled from Visual Paradigm (`.vpp`) project templates.

## Universal Visual Style (Visual Paradigm & Diagram Renderers)

Apply these defaults across all 4 diagram types unless overridden by diagram-specific rules:

| Property | Standard Value | Notes |
| --- | --- | --- |
| **Font (Shapes)** | `Times New Roman`, 14pt, `#000000` | Used for Actors, Use Cases, Classes, Lifelines, Tables |
| **Font (Connectors)** | `Dialog`, `#000000` | Used for Association labels, Messages, FK labels |
| **Primary Shape Fill** | `#FFFFFF` (`rgb(255, 255, 255)`) | Clean solid white fill for all UML & ERD shapes |
| **Borders & Lines** | `#000000`, `1.0px` solid | Sharp black outlines and connectors |
| **Connector Routing** | Orthogonal / Rectilinear (`connectorStyle=1`) | `paintConnectorThroughLabel=1` (labels sit cleanly on lines) |
| **Grid & Frame** | `gridWidth=10`, `gridVisible=F`, `showDiagramFrame=F` | Clean white canvas without outer diagram frame |

## Quick Reference by Diagram Type

| Diagram | Architecture / Style | Naming Convention | Detailed Reference |
| --- | --- | --- | --- |
| **Use Case** | Actor + Oval UseCases (no system/outer frame) | Vietnamese action phrases (`XemDonDatHang` or `Đăng ký`) | [references/use-case-diagram.md](references/use-case-diagram.md) |
| **Class** | BCE (`«boundary»`, `«control»`, `«entity»`) | UI/Controller: `PascalCase` + suffix; Entity: `UPPER_SNAKE_CASE` | [references/class-diagram.md](references/class-diagram.md) |
| **Sequence** | Actor → Boundary → Control → Entity | Lifelines: `camelCase` (`baseClassifier` linked); Hierarchical numbers (`1`, `1.1`) | [references/sequence-diagram.md](references/sequence-diagram.md) |
| **ERD** | Physical (`DBTable` + `DBForeignKey`) | Tables: `UPPER_SNAKE_CASE`; Columns: `PascalCase` (no accents) | [references/erd-diagram.md](references/erd-diagram.md) |

## Language Policy (Ngôn ngữ trong biểu đồ)

- **Vietnamese First**: All diagram content (Use Case names, Actor names, Class/Entity names, Attributes, Operations, Sequence messages, Lifelines, ERD table & column names, relationship labels) MUST be **primarily in Vietnamese**.
- **Limited English**: Only use English sparingly for standard technical terms/suffixes that have no natural Vietnamese equivalent or are industry-standard (e.g., `UI`, `Controller`, `Admin`, `get`/`set`, `id`, or UML keywords like `«boundary»`, `«control»`, `«entity»`, `«include»`, `«extend»`, `alt`, `opt`, `loop`, `PK`, `FK`). Avoid writing full English sentences, English domain nouns (`Order`, `Product`, `Customer`), or English action descriptions when Vietnamese equivalents exist (`DON_HANG`, `SAN_PHAM`, `KhachHang`).

## Workflow When Generating or Reviewing Diagrams

1. **Identify the diagram type(s)** requested (Use Case, Class, Sequence, ERD) and load the corresponding reference file in `references/`.
2. **Apply the naming conventions** strictly:
   - Keep Vietnamese domain terms consistent across Use Case → Class → Sequence → ERD (e.g., `XemBoSuuTap` Use Case → `XemBoSuuTapUI`, `XemBoSuuTapController`, `BO_SUU_TAP`).
   - Do **not** mix accented and unaccented styles within the same diagram.
3. **Choose the output format**:
   - **PlantUML / Mermaid**: Include `skinparam` / `%%{init}%%` theme directives matching `#FFFFFF` solid white fill, `#000000` borders, and `Times New Roman` font.
   - **Visual Paradigm (`.vpp`) / Specification**: List exact shapes, stereotypes, visibility, column types, and connector styles.
4. **Run the consistency check**:
   - Every Use Case with a Class/Sequence design uses the BCE triad (`*UI`, `*Controller`, `ENTITY`).
   - Sequence lifelines match Class Diagram classifiers (`baseClassifier`).
   - Sequence numbers are hierarchical (`1`, `1.1`, `1.1.1`) with activation bars and dashed return messages.
   - Physical ERD tables match Entity classes (`UPPER_SNAKE_CASE`) and show column types + `PK`/`FK` constraints.
