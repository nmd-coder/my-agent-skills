# Use Case Diagram Style & Format

## Visual & Layout Settings
- **Diagram & System Frame**: Do **not** draw an outer diagram frame (`showDiagramFrame=F`) or a system boundary box (`rectangle "..."`). Place Actors, Use Cases, and Associations directly on a clean white canvas (`showUseCaseExtensionPoint=T`).
- **Connector Style**: `connectorStyle=1`, `paintConnectorThroughLabel=1`
- **Shapes**:
  - **Actor**: Stick figure, solid `#FFFFFF` fill, `#000000` border (`1.0px`), font `Times New Roman`.
  - **UseCase**: Oval, solid `#FFFFFF` fill, `#000000` border (`1.0px`), font `Times New Roman`.
  - **Association**: Solid black line (`1.0px`), `Dialog` font for labels/stereotypes.

## Modeling & Naming Conventions
- **Language**: Content MUST be **primarily in Vietnamese**; limit English to standard role/technical terms like `Admin` or UML stereotypes (`«Include»`, `«Extend»`).
1. **Actors**:
   - Place primary actors on the left (`KhachHang` / `Khách Hàng`) and admin/secondary actors on the right (`Admin`).
   - Use concise role nouns (`KhachHang`, `Admin`, `NhanVien`).
2. **Use Cases**:
   - Action-oriented verb + object phrases.
   - **Option A (Technical / Unaccented PascalCase)**: Matches Class & Sequence names directly (e.g., `XemBoSuuTap`, `XemDonDatHang`, `BaoTriBoSuuTap`).
   - **Option B (Report / Accented Vietnamese)**: Natural Vietnamese phrases for overview diagrams (e.g., `Đăng ký`, `Xem hướng dẫn chọn size`, `Bảo trì tài khoản khách hàng`).
   - Pick **one** option per diagram and keep it consistent.
3. **Relationships**:
   - Actor ↔ Use Case: Plain `Association` (no arrowhead).
   - Use Case ↔ Use Case: `«Include»` (mandatory sub-flow) or `«Extend»` (optional/conditional flow).
   - Split large systems into focused diagrams per actor (e.g., `Khách hàng`) plus one `Tổng quát` overview diagram.

## PlantUML Template
```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
skinparam actor {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam usecase {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam arrow {
  Color #000000
  FontName "Dialog"
}

actor "KhachHang" as KH
actor "Admin" as AD

usecase "XemBoSuuTap" as UC1
usecase "XemDonDatHang" as UC2
usecase "BaoTriBoSuuTap" as UC3

KH -- UC1
KH -- UC2
AD -- UC3
@enduml
```
