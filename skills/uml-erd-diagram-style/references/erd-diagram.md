# Entity Relationship Diagram (ERD) Style & Format (Logical & Physical)

Standard for **Biểu đồ thực thể liên kết mức logic** and **mức vật lý** (Database design chapter — e.g., Chương 3), distilled from Visual Paradigm (`.vpp`) project templates.

## Visual & Layout Settings
- **Shapes (`DBTable`)**:
  - **Rounded-rectangle** table boxes with solid `#FFFFFF` fill and `#000000` (`1.0px`) border.
  - Header row separated by a horizontal line containing the table name (`UPPER_SNAKE_CASE`, centered).
  - Font: `Times New Roman` (or `Dialog`), `#000000`.
  - Visual Paradigm column markers/badges:
    - **PK**: Gold key icon, column name **Bold**.
    - **FK**: Green key icon, column name *Italic*.
    - **Composite PK + FK** (junction/weak tables such as `TON_KHO`, `GIO_HANG_SAN_PHAM`, `DON_HANG_SAN_PHAM`, `SAN_PHAM_YEU_THICH`): Gold/green key icon, column name ***Bold + Italic***.
    - **Nullable**: `N` badge on the right (no `N` = `NOT NULL`).
    - **Unique**: Red `U` badge on the right (e.g., `SKU`, `MaCode`, `TenDangNhap`, `Email`).
- **Connectors (`DBForeignKey`)**:
  - Orthogonal (`connectorStyle=1`), Crow's Foot notation, `#000000` (`1.0px`), **no relationship text labels**.
  - `_pointForeignKeyEndToColumn=F` (connectors attach cleanly to **table edges**, not individual rows).
  - **Solid line = Identifying** (`identifying=T`): Child's PK contains the parent's FK (junction/composite-key tables).
  - **Dashed line = Non-identifying** (`identifying=F`): Child has its own independent PK.
  - Supports **self-referencing** loops (e.g., `DANH_MUC` → `DANH_MUC` via `DanhMucDanhMucCha`).

## Logical vs. Physical ERD
- **Logical ERD** (`_showColumnTypes=F`): Shows table name, column name, and `PK`/`FK`/`N`/`U` constraints **without SQL data types**.
- **Physical ERD** (`_showColumnTypes=T`, `_alignColumnProperties=T`): Shows the exact same layout **plus data types** aligned next to each column.

## Modeling & Naming Conventions
- **Language**: Table names and column names MUST be **primarily in Vietnamese** (no accents); limit English to SQL data types and constraint tags (`PK`, `FK`, `U`, `N`).
1. **Table Names**:
   - `UPPER_SNAKE_CASE` Vietnamese without accents.
   - Examples: `VAI_TRO`, `TAI_KHOAN`, `KHACH_HANG`, `DIA_CHI_GIAO_HANG`, `DANH_MUC`, `BO_SUU_TAP`, `KICH_CO`, `MAU_SAC`, `SAN_PHAM`, `ANH_SAN_PHAM`, `BIEN_THE_SAN_PHAM`, `CUA_HANG`, `TON_KHO`, `GIO_HANG`, `GIO_HANG_SAN_PHAM`, `DON_HANG`, `DON_HANG_SAN_PHAM`, `KHUYEN_MAI`, `SAN_PHAM_KHUYEN_MAI`, `SAN_PHAM_YEU_THICH`, `PT_VAN_CHUYEN`, `PT_THANH_TOAN`, `LICH_SU_TRANG_THAI`, `TIN_TUC`, `DANG_KY_BAN_TIN`.
   - Junction/bridge tables combine both table names (e.g., `DON_HANG_SAN_PHAM`, `GIO_HANG_SAN_PHAM`, `SAN_PHAM_KHUYEN_MAI`).
2. **Column Names**:
   - `PascalCase` Vietnamese without accents.
   - **Primary Key**: `Ma<Ten>` (e.g., `MaSP`, `MaBST`, `MaBienThe`, `MaDonHang`, `MaKhachHang`, `MaCuaHang`, `MaGioHang`, `MaTaiKhoan`, `MaVaiTro`).
   - **Foreign Key (matches Analysis Class `«entity»` attributes!)**: **`<RefEntityPascalCase><PKAttr>`** — e.g.:
     - `DanhMucMaDanhMuc`, `BoSuuTapMaBST` (in `SAN_PHAM`)
     - `KichCoMaKichCo`, `MauSacMaMau`, `SanPhamMaSP` (in `BIEN_THE_SAN_PHAM`)
     - `CuaHangMaCuaHang`, `BienTheSanPhamMaBienThe` (in `TON_KHO`)
     - `DonHangMaDonHang`, `BienTheSanPhamMaBienThe` (in `DON_HANG_SAN_PHAM`)
     - `KhachHangMaKhachHang`, `KhuyenMaiMaKhuyenMai`, `PTVanChuyenMaPTVC`, `DiaChiGiaoHangMaDiaChi`, `PTThanhToanMaPTTT` (in `DON_HANG`)
     - Self-reference: `DanhMucDanhMucCha` (in `DANH_MUC`)
   - *Hygiene*: Keep consistent `PascalCase` (e.g., `DanhMucMaDanhMuc`, `TrangThai`, `Email`).
3. **Standard Data Types (Physical ERD — Visual Paradigm / SQL)**:
   - Integer IDs / counts: `integer(10)` (or `integer`)
   - Strings / codes: `varchar(n)` (e.g., `varchar(15)`, `varchar(50)`, `varchar(100)`, `varchar(255)`)
   - Long text: `clob` (or `text` if DBMS-specific)
   - Money / percentages: `decimal(12, 0)` / `decimal(12, 2)`
   - Flags: `bit`
   - Dates / times: `date`, `time(7)`, `timestamp`
   - *Note*: Always keep column types consistent with the chosen DBMS throughout the entire ERD and data dictionary tables.

## Quality & Hygiene Checklist
- Every entity in the Analysis Class Diagram maps 1-to-1 to a table with matching `UPPER_SNAKE_CASE` name and `<RefEntity><PKAttr>` FK names.
- Identifying (solid) vs non-identifying (dashed) lines match whether the FK is part of the child's PK.
- No truncated column types (`int...` / `integer...`) — size table widths so full types fit cleanly.
- No overlapping connectors, no Visual Paradigm watermarks.

## PlantUML Template (Physical ERD)
```plantuml
@startuml
hide circle
skinparam linetype ortho
skinparam shadowing false
skinparam roundcorner 10
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
skinparam entity {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam arrow {
  Color #000000
  FontName "Dialog"
}

entity "BO_SUU_TAP" as bst {
  * **MaBST** : integer(10) <<PK>>
  --
  * TenBST : varchar(50)
  NgayBatDau : date
  NgayKetThuc : date
  TrangThai : bit
}

entity "SAN_PHAM" as sp {
  * **MaSP** : integer(10) <<PK>>
  --
  * TenSP : varchar(50)
  MoTa : clob
  ChatLieu : varchar(50)
  * GiaNiemYet : decimal(12, 0)
  * TrangThai : varchar(30)
  * //DanhMucMaDanhMuc// : integer(10) <<FK>>
  //BoSuuTapMaBST// : integer(10) <<FK>>
}

entity "DON_HANG_SAN_PHAM" as dhsp {
  * **//DonHangMaDonHang//** : integer(10) <<PK,FK>>
  * **//BienTheSanPhamMaBienThe//** : integer(10) <<PK,FK>>
  --
  * SoLuong : integer
  * DonGia : decimal(12, 0)
  * ThanhTien : decimal(12, 0)
}

bst ||..o{ sp : ""
@enduml
```
