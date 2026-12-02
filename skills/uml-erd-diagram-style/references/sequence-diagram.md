# Sequence Diagram Style & Format

## Visual & Layout Settings
- **Spacing & Frame**:
  - `showDiagramFrame=F`
  - `lifelineSpacing`: `80px` (`@absoluteLifelineSpacingDistance=80`)
  - `messageSpacing`: `30px` (`@absoluteMessageSpacingDistance=30`)
  - `showSequenceNumbers=T` (hierarchical numbering: `1`, `1.1`, `1.1.1`, `1.2`)
  - `showActivations=T`, `showMessageStereotype=T`
- **Shapes (`InteractionActor`, `InteractionLifeLine`, `Activation`, `CombinedFragment`)**:
  - Fill: solid `#FFFFFF`, border `#000000` (`1.0px`).
  - Font: `Times New Roman`, `#000000`.
- **Messages (`Message`)**:
  - Line: `#000000` (`1.0px`), font `Dialog`.
  - Call: solid line with filled arrowhead (`->`).
  - Return: dashed line with open arrowhead (`-->`).

## Modeling & Naming Conventions
- **Language**: Lifelines, actor names, messages, and return values MUST be **primarily in Vietnamese**; limit English to standard technical suffixes/prefixes (`UI`, `Controller`, `get`/`set`), `Admin`, and UML fragment operators (`alt`, `opt`, `loop`).
1. **Participant Order (Left → Right)**:
   1. **Actor**: `KhachHang` or `Admin`
   2. **Boundary**: `xemBoSuuTapUI` (`«boundary»`)
   3. **Control**: `xemBoSuuTapController` (`«control»`)
   4. **Entities**: `bO_SUU_TAP`, `sAN_PHAM`, `dON_HANG` (`«entity»`)
   - *Rule*: Lifeline names use `camelCase` and map via `baseClassifier` to the corresponding Class Diagram classes.
2. **Messages**:
   - **Actor → UI**: User action in Vietnamese or method name (e.g., `Kích vào "Lịch sử đơn hàng"()` or `Chọn thống kê doanh thu`).
   - **UI → Control → Entity**: `camelCase` method calls with `()` (e.g., `getBoSuuTap()`, `getDanhSachSP()`, `getctSP()`).
   - **Return messages**: Concise data name or Vietnamese description (`thongTinBST`, `dsSanPham`, `Danh sách đơn hàng`).
   - **Self-calls**: Loop back to the same activation bar for internal processing (e.g., `Xử lí và thống kê dữ liệu`).
3. **Combined Fragments**:
   - Use `alt` (`[có dữ liệu]` / `[else]`), `opt`, or `loop` frames with `#FFFFFF` header fill and `#000000` border.

## PlantUML Template
```plantuml
@startuml
autonumber "1."
skinparam shadowing false
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
skinparam sequence {
  ActorBackgroundColor #FFFFFF
  ActorBorderColor #000000
  ParticipantBackgroundColor #FFFFFF
  ParticipantBorderColor #000000
  LifeLineBorderColor #000000
  ActivationBackgroundColor #FFFFFF
  ActivationBorderColor #000000
  GroupBackgroundColor #FFFFFF
  GroupBorderColor #000000
  ArrowColor #000000
  ArrowFontName "Dialog"
}

actor KhachHang
participant "xemBoSuuTapUI\n:XemBoSuuTapUI" as UI <<boundary>>
participant "xemBoSuuTapController\n:XemBoSuuTapController" as CTRL <<control>>
participant "bO_SUU_TAP\n:BO_SUU_TAP" as BST <<entity>>
participant "sAN_PHAM\n:SAN_PHAM" as SP <<entity>>

KhachHang -> UI : ChonXemBoSuuTap()
activate UI
UI -> CTRL : yeuCauXemBoSuuTap()
activate CTRL
CTRL -> BST : getBoSuuTap()
activate BST
BST --> CTRL : thongTinBST
deactivate BST
CTRL -> SP : getDanhSachSP()
activate SP
SP --> CTRL : dsSanPham
deactivate SP
CTRL --> UI : danhSachBSTVaSP
deactivate CTRL
UI --> KhachHang : HienThiBoSuuTap
deactivate UI
@enduml
```
