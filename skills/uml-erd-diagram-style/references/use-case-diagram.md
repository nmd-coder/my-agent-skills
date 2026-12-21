# Use Case Diagram Style & Format

Standard for **Biểu đồ Use Case** (Tổng quát, theo từng tác nhân Frontend/Backend, và Quan hệ giữa các Use Case), distilled from Visual Paradigm (`.vpp`) project templates.

## Visual & Layout Settings
- **Diagram & System Frame**: Do **not** draw an outer diagram frame (`showDiagramFrame=F`) or a system boundary box (`rectangle "..."`). Place Actors, Use Cases, and Connectors directly on a clean white canvas (`showUseCaseExtensionPoint=T`).
- **Connector Style**: **Straight direct lines — NO bends/kinks** (do **not** use orthogonal/stepped routing or `skinparam linetype ortho`). `paintConnectorThroughLabel=1`.
- **Shapes**:
  - **Actor**: Stick figure, solid `#FFFFFF` fill, `#000000` border (`1.0px`), font `Times New Roman`, 14pt.
  - **UseCase**: Oval, solid `#FFFFFF` fill, `#000000` border (`1.0px`), font `Times New Roman`, 14pt. Size ovals generously so multi-line Vietnamese labels never touch or clip the border.
  - **Association**: Solid black straight line (`1.0px`), no arrowhead.
  - **Include / Extend Dependency**: Dashed black straight line with **open arrowhead** (`..>`), `Dialog` font for stereotype label (`«Include»` or `«Extend»`).

## Modeling & Naming Conventions
- **Language**: Content MUST be **primarily in Vietnamese**; limit English to standard role/technical terms like `Admin` or UML stereotypes (`«Include»`, `«Extend»`).
1. **Actors**:
   - In **overview diagrams** (*Tổng quát*): place primary actor on the **left** (`Khách Hàng`) and admin/secondary actor on the **right** (`Admin`). Place shared Use Cases (e.g., `Đăng nhập`) at **top center**, connected to both actors.
   - In **per-actor diagrams** (*Frontend / Backend*): place the single actor on the **left** and stack Use Cases vertically on the **right**.
   - In **relationship diagrams** (*Quan hệ giữa các use case*): **omit actors**; show only Use Cases and `«Include»`/`«Extend»` dependencies.
2. **Use Cases**:
   - Action-oriented **verb + object** phrases.
   - **Default (Standard Report Style — Accented Vietnamese)**: Natural Vietnamese phrases (e.g., `Đăng nhập`, `Đăng ký`, `Đặt hàng và thanh toán`, `Xem bộ sưu tập`, `Xem đơn đặt hàng`, `Bảo trì bộ sưu tập`, `Thống kê báo cáo doanh thu`).
   - **Optional (Technical / Unaccented PascalCase)**: Only when explicitly matching code/class IDs in a single diagram (e.g., `XemBoSuuTap`, `BaoTriBoSuuTap`).
   - Pick **one** style per diagram and keep it consistent.
3. **Relationships & Arrow Directions**:
   - Actor ↔ Use Case: Plain solid straight `Association` (no arrowhead, no label).
   - **`«Include»`** (mandatory sub-flow): `BaseUC ..> IncludedUC : <<Include>>` (e.g., `Bảo trì sản phẩm ..> Đăng nhập : <<Include>>`, `Đặt hàng ..> Quản lý giỏ hàng : <<Include>>`).
   - **`«Extend»`** (optional/conditional flow): `ExtendingUC ..> BaseUC : <<Extend>>` (e.g., `Hủy đơn hàng ..> Xem đơn đặt hàng : <<Extend>>`, `Xem sản phẩm yêu thích ..> Xem chi tiết sản phẩm : <<Extend>>`).
4. **Diagram Splitting**:
   - Split large systems into: (1) *Biểu đồ tổng quát*, (2) *Frontend / nhóm use case chính*, (3) *Backend / nhóm use case thứ cấp*, (4) *Quan hệ giữa các use case*.

## Quality & Hygiene Checklist
- No system boundary box, no outer diagram frame, no watermarks.
- All connector lines are **straight** (no bends/elbows).
- Correct `«Include»` vs `«Extend»` arrow direction and spelling (check Vietnamese typos like `Tiềm kiếm` → `Tìm kiếm`).
- Enough vertical padding inside ovals for wrapped Vietnamese text.

## PlantUML Template (Overview)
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

actor "Khách Hàng" as KH
actor "Admin" as AD

usecase "Đăng nhập" as UC_DN
usecase "Đăng ký" as UC_DK
usecase "Xem bộ sưu tập" as UC1
usecase "Xem đơn đặt hàng" as UC2
usecase "Hủy đơn hàng" as UC3
usecase "Bảo trì bộ sưu tập" as UC4

KH -- UC_DN
KH -- UC_DK
KH -- UC1
KH -- UC2
KH -- UC3
AD -- UC_DN
AD -- UC4

UC3 ..> UC2 : <<Extend>>
UC4 ..> UC_DN : <<Include>>
@enduml
```
