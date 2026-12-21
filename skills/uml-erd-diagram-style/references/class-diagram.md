# Analysis Class Diagram Style & Format (BCE / Per Use Case)

Standard for **Biểu đồ lớp phân tích** (Analysis chapter — e.g., Chương 4: Phân tích), distilled from Visual Paradigm (`.vpp`) project templates.

> For UI-layer **Biểu đồ lớp màn hình** (`«screen»` & `«form»`), see [screen-class-diagram.md](screen-class-diagram.md).

## Visual & Layout Settings
- **Shapes (`Class`)**:
  - Fill: solid `#FFFFFF`, border `#000000` (`1.0px`).
  - Font: `Times New Roman`, 14pt, `#000000`.
  - Class name: **Bold**, centered below plain-text stereotype (`«boundary»`, `«control»`, `«entity»`, regular centered).
  - Visibility: always show `+` (public operations) and `-` (private attributes) (`visibilityStyle=1`).
  - **Attribute types omitted** in analysis class diagrams (e.g., `-MaBST`, NOT `-MaBST : string`).
  - **Empty attribute compartment**: may be **collapsed/hidden** on `«boundary»` and `«control»` classes (preferred for compact layout).
- **Layout (Two-Tier Top → Bottom)**:
  - **Top row**: `«boundary»` (`*UI`) on the **left** → `«control»` (`*Controller`) in the **center** (if many entities, an auxiliary `«entity»` may sit at top-right to reduce crossings).
  - **Bottom row**: All `«entity»` classes aligned **horizontally** beneath `«control»`.
- **Connectors (`Association`)**:
  - Solid black `#000000` (`1.0px`), **no arrows**.
  - **Straight direct lines — NO bends/kinks** (do **not** use orthogonal/stepped routing or `skinparam linetype ortho`; in Visual Paradigm set connector style to **Straight / Oblique**, avoiding zigzags or right-angle elbows). Arrange class positions cleanly so lines connect directly without crossing or bending.
  - **No multiplicity** and **no role names** on `UI — Controller` or `Controller — Entity`.
  - **`1` and `*` multiplicity** (NOT `0..*`, **no role names**) on **`Entity — Entity`** associations only.

## Three Variants of Analysis Class Diagrams

### 1. Per-Use-Case Analysis Class Diagram (Detailed BCE — Rectangular Boxes)
Design one detailed diagram per Use Case following the **Boundary–Control–Entity (BCE)** pattern.
- **Language**: Domain names, attributes, and operations MUST be **primarily in Vietnamese**; restrict English to standard technical suffixes/prefixes (`UI`, `Controller`, `get`/`set`, `By`) and UML stereotypes (`«boundary»`, `«control»`, `«entity»`). No accents in identifiers.

1. **Boundary Class (`«boundary»`)**:
   - Naming: `<UseCaseName>UI` (e.g., `BaoTriBoSuuTapUI`, `XemBoSuuTapUI`, `XemSanPhamKhuyenMaiUI`, `XemDonDatHangUI`, `XemHTCuaHangUI`).
   - Attributes: none (collapse/hide empty middle compartment).
   - Operations (`+`, `camelCase`): UI interaction & display handlers (e.g., `+chonXemBoSuuTap()`, `+hienThiDSSanPham()`, `+chonSanPham()`, `+hienThiChiTietSP()`, `+hienThiFormSua()`, `+hienThiThongBao()`). Never use spaced/quoted Vietnamese phrases as method names.

2. **Control Class (`«control»`)**:
   - Naming: `<UseCaseName>Controller` (e.g., `BaoTriBoSuuTapController`, `XemBoSuuTapController`, `XemSanPhamKhuyenMaiController`, `XemDonDatHangController`, `XemHTCuaHangController`).
   - Attributes: none (collapse/hide empty middle compartment).
   - Operations (`+`, `camelCase`): business logic / query / CRUD orchestration (e.g., `+getDSBoSuuTap()`, `+themBST()`, `+getChiTietBST()`, `+capNhatBST()`, `+xoaBST()`, `+yeuCauXemBoSuuTap()`, `+getChiTietSP()`).

3. **Entity Classes (`«entity»`)**:
   - Naming: `UPPER_SNAKE_CASE` matching physical ERD tables (e.g., `BO_SUU_TAP`, `SAN_PHAM`, `BIEN_THE_SAN_PHAM`, `ANH_SAN_PHAM`, `KHUYEN_MAI`, `SAN_PHAM_KHUYEN_MAI`, `DON_HANG`, `DON_HANG_SAN_PHAM`, `CUA_HANG`).
   - Attributes (`-`, `PascalCase` Vietnamese without accents):
     - Own attributes (e.g., `-MaBST`, `-TenBST`, `-NgayBatDau`, `-NgayKetThuc`, `-TrangThai`).
     - Foreign-key attributes named **`<RefEntityPascalCase><PKAttr>`** (e.g., `-BoSuuTapMaBST`, `-SanPhamMaSP`, `-KichCoMaKichCo`, `-MauSacMaMau`, `-DonHangMaDonHang`, `-BienTheSanPhamMaBienThe`).
   - Operations (`+`, `camelCase`):
     - **Getter/setter pair for attributes** (e.g., `+getMaBST()`, `+setMaBST()`, `+getTenBST()`, `+setTenBST()`; return/param types optional — keep consistent across the whole diagram, e.g. either `+setMaCuaHang()` or `+setMaCuaHang(MaCuaHang) : void`).
     - **Data-access / CRUD / query methods** supporting the Controller (e.g., `+getdsBST()`, `+getctBST()`, `+themBST()`, `+capNhatBST()`, `+xoaBST()`, `+getDSSanPhamKM()`, `+getChiTietSP()`, `+getDSCuaHang()`).

### 2. Grouped / Overview Analysis Class Diagram (Robustness Icons)
Used for high-level summaries across a group of use cases (e.g., *nhóm use case chính*, *nhóm use case thứ cấp*).
- Use **UML Robustness icons** (no compartments, no attributes/operations — **class name only** below each icon):
  - Boundary: `⊢○` (`*UI`)
  - Control: `↺` (`*Controller`)
  - Entity: `○` underlined (`UPPER_SNAKE_CASE`)
- Connect `UI — Controller — Entity` with solid black lines; show **`1` and `*`** multiplicity between `Entity` icons.

### 3. System Entity Class Diagram (Entities Only)
Used for system-wide data overview (e.g., *Biểu đồ các lớp Entity của hệ thống*).
- Only `«entity»` rectangular boxes showing **name + attributes** (operations compartment **collapsed/hidden**).
- Solid black straight lines (no bends/kinks) between entities with **`1` and `*`** multiplicity.

## Quality & Hygiene Checklist
- Consistent visibility symbols (`-` on every attribute, `+` on every operation) — never leave them blank.
- Consistent `camelCase` method names across `UI`, `Controller`, and `Entity` (avoid typos like `getChiTietsp()` or spaced UI text).
- Multiplicity uses **`1`** and **`*`** on `Entity — Entity` links only; no role names unless explicitly required.
- All connector lines between classes are **straight and unbent** (no orthogonal elbows/zigzags, no crossing lines).
- Clean white background (`#FFFFFF`), no Visual Paradigm watermarks, no stray artifact characters on box borders.

## PlantUML Template (Per-Use-Case Detailed BCE)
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

class XemBoSuuTapUI <<boundary>> {
  + chonXemBoSuuTap()
  + hienThiDSSanPham()
  + chonSanPham()
  + hienThiChiTietSP()
}

class XemBoSuuTapController <<control>> {
  + yeuCauXemBoSuuTap()
  + getChiTietSP()
}

class BO_SUU_TAP <<entity>> {
  - MaBST
  - TenBST
  - NgayBatDau
  - NgayKetThuc
  - TrangThai
  + getMaBST()
  + setMaBST()
  + getTenBST()
  + setTenBST()
  + getNgayBatDau()
  + setNgayBatDau()
  + getNgayKetThuc()
  + setNgayKetThuc()
  + getTrangThai()
  + setTrangThai()
  + getBoSuuTap()
}

class SAN_PHAM <<entity>> {
  - MaSP
  - TenSP
  - GiaNiemYet
  - GiaKhuyenMai
  - ChatLieu
  - TrangThai
  + getMaSP()
  + setMaSP()
  + getTenSP()
  + setTenSP()
  + getGiaNiemYet()
  + setGiaNiemYet()
  + getGiaKhuyenMai()
  + setGiaKhuyenMai()
  + getChatLieu()
  + setChatLieu()
  + getTrangThai()
  + setTrangThai()
}

class BIEN_THE_SAN_PHAM <<entity>> {
  - MaBienThe
  - SKU
  - GiaBan
  - GiaGoc
  - TrangThai
  - SanPhamMaSP
  + getMaBienThe()
  + setMaBienThe()
  + getSKU()
  + setSKU()
  + getGiaBan()
  + setGiaBan()
  + getGiaGoc()
  + setGiaGoc()
  + getTrangThai()
  + setTrangThai()
  + getSanPhamMaSP()
  + setSanPhamMaSP()
}

XemBoSuuTapUI -- XemBoSuuTapController
XemBoSuuTapController -- BO_SUU_TAP
XemBoSuuTapController -- SAN_PHAM
XemBoSuuTapController -- BIEN_THE_SAN_PHAM
BO_SUU_TAP "1" -- "*" SAN_PHAM
SAN_PHAM "1" -- "*" BIEN_THE_SAN_PHAM
@enduml
```
