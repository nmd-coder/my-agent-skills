# Screen Class Diagram Style & Format (`«screen»` / `«form»`)

Standard for **Biểu đồ lớp màn hình** (UI design chapter — e.g., Chương 5: Thiết kế giao diện), distilled from Visual Paradigm (`.vpp`) project templates.

## Visual & Layout Settings
- **Shapes (`Class`)**:
  - Fill: solid `#FFFFFF`, border `#000000` (`1.0px`).
  - Font: `Times New Roman`, 14pt, `#000000`.
  - Class name: **Bold**, centered below stereotype text (`«screen»` or `«form»`, regular centered).
  - Visibility: always show `+` (public operations) and `-` (private attributes).
  - Attribute types: **omitted** on screen class diagrams (e.g., `-maBST`, `-tenBoSuuTap`).
  - Empty attribute compartment: may be **collapsed/hidden** on hub/navigation screens that only trigger transitions (e.g., `TrangChuScreen`, `TrangQuanTriScreen`).
- **Layout Hierarchy**:
  - **Top row**: Entry/Hub screen (`TrangChuScreen`, `TrangQuanTriScreen`, `TrangTaiKhoanScreen`) on the **left** → Primary/List screen on the **right/center**.
  - **Middle row**: Detail or CRUD action screens (`Them*Screen`, `Sua*Screen`, `XacNhanXoaScreen`, `ChiTiet*Screen`).
  - **Bottom row**: Each `«form»` placed **directly beneath** its owning `«screen»`, linked vertically with Composition (`◆`).

## Modeling & Naming Conventions (Per Use Case)
Design one Screen Class Diagram per Use Case showing all screens involved in the flow and their embedded forms.
- **Language**: Screen/form names, attributes, operations, and navigation labels MUST be **primarily in Vietnamese**; restrict English to suffixes (`Screen`, `Form`), UML stereotypes (`«screen»`, `«form»`), and the navigation keyword (`<<system>>navigate()`).
- **No accents** in class, attribute, and operation identifiers. **Accented Vietnamese** for connector navigation labels.

1. **Screen Class (`«screen»`)**:
   - Naming: `PascalCase` + **`Screen`** suffix (e.g., `TrangChuScreen`, `TrangQuanTriScreen`, `QuanLyBoSuuTapScreen`, `ThemBoSuuTapScreen`, `SuaBoSuuTapScreen`, `XacNhanXoaScreen`, `BoSuuTapScreen`, `SanPhamKhuyenMaiScreen`, `ChiTietSanPhamScreen`, `DanhSachDonDatHangScreen`, `ChiTietDonDatHangScreen`, `HeThongCuaHangScreen`, `ChiTietCuaHangScreen`).
   - Attributes (`-`, `camelCase`): fields **displayed** on the screen (e.g., `-maBST`, `-tenBoSuuTap`, `-ngayBatDau`, `-ngayKetThuc`, `-trangThai`; `-anh`, `-tenSanPham`, `-gia`, `-mauSac`). Leave empty/collapsed on pure navigation screens.
   - Operations (`+`, `camelCase`):
     - **Mandatory navigation method**: **`+<<system>>navigate()`** on every screen (keep `+` consistently before `<<system>>`).
     - **Trigger methods** on source screens representing user navigation actions (e.g., `+quanLyBoSuuTap()`, `+chonBoSuuTap()`, `+chonKhuyenMai()`, `+heThongCuaHang()`, `+lichSuDonHang()`, `+quayLaiDanhSach()`).

2. **Form Class (`«form»`)**:
   - Naming: `PascalCase` + **`Form`** suffix (e.g., `ThemBoSuuTapForm`, `SuaBoSuuTapForm`, `XoaBoSuuTapForm`, `BoSuuTapForm`, `SanPhamKhuyenMaiForm`, `DanhSachDonDatHangForm`, `TinhThanhPhoForm`, `XemCuaHangForm`).
   - Attributes (`-`, `camelCase`): interactive **input / filter / selection** fields (e.g., `-maBST`, `-chonSanPham`, `-chonDonHang`, `-maTinh`, `-maCuaHang`).
   - Operations (`+`, `camelCase`): form submission or item-selection actions (e.g., `+themBoSuuTap()`, `+suaBoSuuTap()`, `+xoaBoSuuTap()`, `+xemChiTiet()`, `+xemCTSanPham()`, `+locTheoTinh()`, `+xemCuaHang()`). Include `+<<system>>navigate()` when submitting/acting in the form navigates to another screen.

## Connectors
- **Line style**: Use **straight direct lines — NO bends/kinks** (do **not** use orthogonal/stepped routing or `skinparam linetype ortho`; in Visual Paradigm set connector style to **Straight / Oblique**). Align owning `«screen»` and `«form»` vertically so composition lines go straight up/down with no elbows.
1. **Screen → Screen Navigation (`Association`)**:
   - Solid black line `#000000` (`1.0px`), **no arrow**, **no multiplicity**.
   - **Action label** sitting cleanly beside/on the line in **accented Vietnamese**, starting with `Kích ...` (e.g., `Kích Quản lý bộ sưu tập`, `Kích nút Thêm mới`, `Kích nút Sửa`, `Kích nút Xóa`, `Kích vào khuyến mãi`, `Kích vào chi tiết`, `Kích vào Đơn đặt hàng`, `Kích vào một đơn hàng`, `Kích Hệ thống cửa hàng`, `Kích chọn một cửa hàng`).
2. **Screen ◆── Form (`Composition`)**:
   - Solid black line with a **filled black diamond (`◆`) attached to the `«screen»` side** (lifecycle owned by the screen).
   - A single `«screen»` may compose **multiple** `«form»` classes (e.g., `HeThongCuaHangScreen` ◆── `TinhThanhPhoForm` and `HeThongCuaHangScreen` ◆── `XemCuaHangForm`).
   - **No label, no multiplicity** on composition lines.

## Quality & Hygiene Checklist
- Consistent visibility markers (`-` on every attribute, `+` on every operation) — never omit them.
- Consistent `+<<system>>navigate()` placement across all classes (do not mix `+<<system>>navigate()` and `<<system>> +navigate()`).
- Strict `camelCase` attributes (e.g., `-gioDongCua`, not `-GioDongCua`) and strict `PascalCase` class names (e.g., `ChiTietDonDatHangScreen`, not `ChitietDondathangScreen`).
- Accented Vietnamese consistently on navigation labels (e.g., `Kích vào một đơn hàng`, not `kich vao mot don hang`).
- Every `«form»` connects to its owning `«screen»` via filled-diamond composition (`*--`).
- Straight direct connector lines without bends/kinks (avoid orthogonal elbows/zigzags); no overlapping labels or watermarks.

## PlantUML Template
```plantuml
@startuml
skinparam shadowing false
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
skinparam classAttributeIconSize 0
skinparam class {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam arrow {
  Color #000000
  FontName "Dialog"
}

class TrangChuScreen <<screen>> {
  + chonBoSuuTap()
  + <<system>>navigate()
}

class BoSuuTapScreen <<screen>> {
  - anh
  - tenSanPham
  - gia
  - mauSac
  + <<system>>navigate()
}

class ChiTietSanPhamScreen <<screen>> {
  - tenSanPham
  - gia
  - tinhTrangConHang
  - mauSac
  - kichThuoc
  - huongDanChonSize
  + <<system>>navigate()
}

class BoSuuTapForm <<form>> {
  - chonSanPham
  + xemChiTiet()
  + <<system>>navigate()
}

TrangChuScreen -- BoSuuTapScreen : Kích chọn Bộ sưu tập
BoSuuTapScreen -- ChiTietSanPhamScreen : Kích Xem chi tiết
BoSuuTapScreen *-- BoSuuTapForm
@enduml
```
