# Screen Sequence / Collaboration Diagram Style & Format

Standard for **Biểu đồ trình tự / cộng tác các màn hình** (UI design chapter — e.g., Chương 5: Thiết kế giao diện), visually rendered as a **UML Sequence Diagram** of `Actor`, `Screen`, and `Form` lifelines, distilled from Visual Paradigm (`.vpp`) project templates.

> Related: [screen-class-diagram.md](screen-class-diagram.md) defines the `«screen»` and `«form»` classes referenced here.

## Visual & Layout Settings
- **Frame & Fill**:
  - `showDiagramFrame=F`, clean white canvas (`#FFFFFF`).
  - Solid `#FFFFFF` fill, `#000000` (`1.0px`) border for all boxes, activation bars, and lines.
  - Font: `Times New Roman`, 14pt, `#000000` (shapes); `Dialog`, `#000000` (message labels).
- **Lifeline Headers — Rectangular Boxes (NOT robustness icons)**:
  - **Actor**: Stick figure (`KhachHang`, `QuanTriVien`).
  - **Screen & Form**: Rectangular `participant` boxes containing **`<instanceName> : <ClassName>`** (e.g., `trangChuScreen : TrangChuScreen`, `boSuuTapScreen : BoSuuTapScreen`, `boSuuTapForm : BoSuuTapForm`, `chiTietSanPhamScreen : ChiTietSanPhamScreen`).
  - *Rule*: Do **not** draw Robustness icons or `«screen»` / `«form»` stereotypes inside the header boxes.
- **Arrows**:
  - **Forward / navigation calls only**: solid line with **filled arrowhead** (`->`).
  - Do **not** draw dashed return arrows back to the Actor.

## Participant Order (Left → Right)
1. **Actor** (`KhachHang`, `QuanTriVien`).
2. **Entry / Hub Screen** (`trangChuScreen : TrangChuScreen`, `trangQuanTriScreen : TrangQuanTriScreen`, `trangTaiKhoanScreen : TrangTaiKhoanScreen`).
3. **Primary / List Screen** (`quanLyBoSuuTapScreen : QuanLyBoSuuTapScreen`, `boSuuTapScreen : BoSuuTapScreen`, `sanPhamKhuyenMaiScreen : SanPhamKhuyenMaiScreen`, `danhSachDonDatHangScreen : DanhSachDonDatHangScreen`, `heThongCuaHangScreen : HeThongCuaHangScreen`).
4. **Embedded Form(s)** of that screen (`themBoSuuTapForm : ThemBoSuuTapForm`, `suaBoSuuTapForm : SuaBoSuuTapForm`, `xoaBoSuuTapForm : XoaBoSuuTapForm`, `boSuuTapForm : BoSuuTapForm`, `tinhThanhPhoForm : TinhThanhPhoForm`, `xemCuaHangForm : XemCuaHangForm`).
5. **Destination / Detail Screen** (`chiTietSanPhamScreen : ChiTietSanPhamScreen`, `chiTietDonDatHangScreen : ChiTietDonDatHangScreen`, `chiTietCuaHangScreen : ChiTietCuaHangScreen`).

## Standard Message & Navigation Pattern
- **Actor → Entry/Hub Screen**: Trigger method matching Screen Class Diagram (e.g., `1: quanLyBoSuuTap()`, `1: chonBoSuuTap()`, `1: chonKhuyenMai()`, `1: lichSuDonHang()`, `1: heThongCuaHang()`).
- **Entry/Hub Screen → Primary/List Screen**: **`1.1: <<system>>navigate()`**.
- **Actor → Form (selection/input + action pairs)**:
  - Selection / UI interaction step (plain Vietnamese phrase, **no `()`**): e.g., `2: Chọn Thêm mới`, `2: Chọn sản phẩm`, `2: Chọn đơn hàng`, `2: Chọn tỉnh thành phố`, `4: Chọn bộ sưu tập và bấm Sửa`, `6: Chọn bộ sưu tập và bấm Xóa`.
  - Form action / submit method (**with `()`** matching Screen Class Diagram): e.g., `3: themBoSuuTap()`, `3: xemChiTiet()`, `3: xemCTSanPham()`, `3: xemChiTietDonDatHang()`, `3: locTheoTinh()`, `5: suaBoSuuTap()`, `5: xemCuaHang()`.
  - Destructive/conditional actions may include a **guard condition** in brackets: e.g., `7: [Đồng ý] xoaBoSuuTap()`.
- **Primary Screen (or Form) → Destination / Detail Screen**: **`x.1: <<system>>navigate()`** (number hierarchically under its triggering step `x`, e.g., `3.1: <<system>>navigate()` or `5.1: <<system>>navigate()` — do **not** jump back to `1.1.1`).
- **Back navigation (when applicable)**: Destination Screen → List Screen with trigger method (e.g., `4: quayLaiDanhSach()`).

## Activation Bars
- **Actor**: Continuous tall activation bar spanning the full scenario.
- **Screens**: Activated upon receiving `<<system>>navigate()` and remaining active while on screen / coordinating child forms.
- **Forms**: Short activation bar spanning the user's input + submit action pair.

## Quality & Hygiene Checklist
- Rectangular header boxes showing **`instanceName : ClassName`** (never omit instance name like `: TrangChuScreen`).
- Consistent **`<<system>>navigate()`** syntax (matching Screen Class Diagram `+<<system>>navigate()`).
- Strictly monotonic **hierarchical numbering** (`1`, `1.1`, `2`, `3`, `3.1`, ... — never reuse `1.1.1` for a later step).
- Consistent `camelCase` method names with `()`, matching [screen-class-diagram.md](screen-class-diagram.md).
- Accented Vietnamese for plain user interaction labels (`Chọn Thêm mới`, `Chọn sản phẩm`, `[Đồng ý]`).
- Solid arrows with filled arrowheads only; no dashed return arrows to Actor; no watermarks.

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
  ArrowColor #000000
  ArrowFontName "Dialog"
}

actor KhachHang
participant "trangChuScreen : TrangChuScreen" as TC
participant "boSuuTapScreen : BoSuuTapScreen" as BST
participant "boSuuTapForm : BoSuuTapForm" as FORM
participant "chiTietSanPhamScreen : ChiTietSanPhamScreen" as CT

activate KhachHang
KhachHang -> TC : 1: chonBoSuuTap()
activate TC
TC -> BST : 1.1: <<system>>navigate()
activate BST
deactivate TC

KhachHang -> FORM : 2: Chọn sản phẩm
activate FORM
KhachHang -> FORM : 3: xemChiTiet()
deactivate FORM
BST -> CT : 3.1: <<system>>navigate()
activate CT
deactivate CT
deactivate BST
deactivate KhachHang
@enduml
```
