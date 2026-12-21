# Analysis Sequence Diagram Style & Format (Per Use Case)

Standard for **Biểu đồ trình tự** (Analysis chapter — e.g., Chương 4: Phân tích), distilled from Visual Paradigm (`.vpp`) project templates.

> For UI-layer **Biểu đồ trình tự / cộng tác màn hình** (`Actor → Screen → Form → Screen`), see [screen-sequence-diagram.md](screen-sequence-diagram.md).

## Visual & Layout Settings
- **Spacing & Frame**:
  - `showDiagramFrame=F`, white canvas (`#FFFFFF`).
  - `lifelineSpacing`: `80px` (`@absoluteLifelineSpacingDistance=80`).
  - `messageSpacing`: `30px` (`@absoluteMessageSpacingDistance=30`).
  - `showSequenceNumbers=T` (hierarchical numbering: `1`, `1.1`, `1.1.1`, `1.1.2`, `1.2`, `1.3`, `2`, ...).
  - `showActivations=T`.
- **Lifeline Headers — UML Robustness Icons (NOT rectangular boxes)**:
  - **Actor**: Stick figure (`KhachHang`, `Admin`, `QuanTriVien`).
  - **Boundary (`⊢○`)**: Label below icon as `<instanceName> : <BoundaryClass>` (e.g., `xemBoSuuTapUI : XemBoSuuTapUI`).
  - **Control (`↺`)**: Label below icon as `<instanceName> : <ControlClass>` (e.g., `xemBoSuuTapController : XemBoSuuTapController`).
  - **Entity (`○` underlined)**: Label below icon as `<instanceName> : <EntityClass>` (e.g., `bO_SUU_TAP : BO_SUU_TAP`, `sAN_PHAM : SAN_PHAM`, `bIEN_THE_SAN_PHAM : BIEN_THE_SAN_PHAM`).
  - *Rule*: Do **not** print `«boundary»` / `«control»` / `«entity»` text stereotypes when Robustness icons are displayed. All icons/bars use `#FFFFFF` fill and `#000000` (`1.0px`) border; font `Times New Roman`, 14pt, `#000000`.
- **Messages (`Message`)**:
  - Line: `#000000` (`1.0px`), font `Dialog`.
  - Call / Self-call: solid line with **filled arrowhead** (`->`).
  - Return: dashed line with **open arrowhead** (`-->`).

## Modeling & Naming Conventions
- **Language**: Lifelines, actor names, messages, and return values MUST be **primarily in Vietnamese**; limit English to standard technical suffixes/prefixes (`UI`, `Controller`, `get`/`set`, `By`), `Admin`, and UML fragment operators (`alt`, `opt`, `loop`).
- **Participant Order (Left → Right)**:
  1. **Actor** (`KhachHang`, `Admin`, `QuanTriVien`)
  2. **Boundary** (`*UI`)
  3. **Control** (`*Controller`)
  4. **Entities** (`UPPER_SNAKE_CASE` matching Analysis Class Diagram / ERD tables)
  - *Rule*: Always include both `instanceName : ClassName` (link via `baseClassifier` to the Analysis Class Diagram).

## Standard Message Flow Pattern (Per User Action)
Each top-level user action (`1:`, `2:`, `3:`, ...) follows this exact flow:
1. **`x: <hanhDongNguoiDung>()`** — `Actor -> UI` (solid arrow, filled arrowhead; e.g., `1: chonXemBoSuuTap()`, `1: chonQuanLyBST()`).
2. **`x.1: <hamController>()`** — `UI -> Controller` (solid arrow; e.g., `1.1: yeuCauXemBoSuuTap()`, `1.1: getDSBoSuuTap()`).
3. **Controller ↔ Entity calls**:
   - **`x.1.1: <hamEntity>([params])`** — `Controller -> Entity` (solid arrow; e.g., `1.1.1: getBoSuuTap()`).
   - **`x.1.2: <duLieuTraVe>`** — `Entity --> Controller` (dashed return arrow, open arrowhead, **no `()`**; e.g., `1.1.2: thongTinBST`, `1.1.4: dsSanPham`).
   - If Controller queries multiple entities sequentially, continue numbering (`x.1.3` / `x.1.4`, `x.1.5` / `x.1.6`, ...).
   - For void/mutating operations (e.g., `themBST()`, `setBoSuuTap()`, `goBoSuuTap()`, `xoaBST()`), return arrows to Controller may be omitted.
4. **`x.2: <duLieuTraVe>`** — `Controller --> UI` (dashed return arrow, **no `()`**; e.g., `1.2: dsBST`, `1.2: dsSanPham`, `2.2: thongBao`, `3.2: chiTietBST`).
5. **`x.3: <hienThi...>()`** — **Self-call on `UI`** (`UI -> UI`, solid arrow looping back to UI activation bar; e.g., `1.3: hienThiDSSanPham()`, `1.3: hienThiDSBST()`, `2.3: hienThiThongBao()`, `3.3: hienThiFormSua()`).
   - **Important**: Do **NOT** draw a return arrow from `UI` back to `Actor` — every user action ends with the `UI -> UI` self-call display step!

- **Activation Bars**: Keep a continuous tall activation bar on `Actor`; `UI` spans each action (or entire flow); `Controller` spans `x.1` → `x.2`; each `Entity` activates tightly from `x.1.k` → `x.1.(k+1)`.
- **Multiple CRUD flows**: Split cleanly into top-level numbered steps (`1: chonQuanLyBST()`, `2: themBST()`, `3: suaBST()`, `4: capNhatBST()`, `5: xoaBST()`) rather than wrapping everything in large fragments.
- **Combined Fragments**: Use `alt` / `opt` / `loop` (`#FFFFFF` fill, `#000000` border) **only** when conditional/repeated logic is explicitly required.

## Quality & Hygiene Checklist
- Robustness icons (`boundary`, `control`, `entity`) used for lifelines — NOT plain rectangles.
- Every lifeline shows both `instanceName : ClassName` matching the Analysis Class Diagram.
- Consistent `camelCase` method names with `()` on calls and **no `()`** on return values.
- Consistent accented or unaccented Vietnamese across messages within the same diagram (avoid mixing).
- Every user action ends with `x.3: hienThi...()` self-call on `UI` (no return arrow to `Actor`).
- Clean white canvas, no Visual Paradigm watermarks.

## PlantUML Template
```plantuml
@startuml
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
boundary "xemBoSuuTapUI : XemBoSuuTapUI" as UI
control "xemBoSuuTapController : XemBoSuuTapController" as CTRL
entity "bO_SUU_TAP : BO_SUU_TAP" as BST
entity "sAN_PHAM : SAN_PHAM" as SP
entity "bIEN_THE_SAN_PHAM : BIEN_THE_SAN_PHAM" as BT

activate KhachHang
KhachHang -> UI : 1: chonXemBoSuuTap()
activate UI
UI -> CTRL : 1.1: yeuCauXemBoSuuTap()
activate CTRL
CTRL -> BST : 1.1.1: getBoSuuTap()
activate BST
BST -->> CTRL : 1.1.2: thongTinBST
deactivate BST
CTRL -> SP : 1.1.3: getDanhSachSP()
activate SP
SP -->> CTRL : 1.1.4: dsSanPham
deactivate SP
CTRL -->> UI : 1.2: dsSanPham
deactivate CTRL
UI -> UI : 1.3: hienThiDSSanPham()

KhachHang -> UI : 2: chonSanPham()
UI -> CTRL : 2.1: getChiTietSP()
activate CTRL
CTRL -> SP : 2.1.1: getctSP()
activate SP
SP -->> CTRL : 2.1.2: ctSanPham
deactivate SP
CTRL -> BT : 2.1.3: getBienTheSP()
activate BT
BT -->> CTRL : 2.1.4: dsBienThe
deactivate BT
CTRL -->> UI : 2.2: ctSanPham
deactivate CTRL
UI -> UI : 2.3: hienThiChiTietSP()
deactivate UI
deactivate KhachHang
@enduml
```
