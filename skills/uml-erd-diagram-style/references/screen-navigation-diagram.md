# Screen Navigation Diagram Style & Format

Standard for **Biểu đồ điều hướng giữa các màn hình** (UI design chapter — e.g., Chương 5.6), distilled from Visual Paradigm (`.vpp`) project templates.

> Related: [screen-class-diagram.md](screen-class-diagram.md) defines the `«screen»` classes referenced here.

## Visual & Layout Settings
- **Shapes**:
  - **Collapsed `«screen»` boxes** showing **only** stereotype `«screen»` (regular centered) and `<TenManHinh>Screen` (**Bold**, centered). **Hide/collapse** attribute and operation compartments.
  - Fill: solid `#FFFFFF`, border `#000000` (`1.0px`), font `Times New Roman`, 14pt, `#000000`.
- **Layout (Left → Right Hierarchy)**:
  - **Left column**: Entry/Hub screen (`TrangChuScreen`, `TrangQuanTriScreen`).
  - **Middle column**: Section/List/Sub-hub screens (`BoSuuTapScreen`, `SanPhamKhuyenMaiScreen`, `HeThongCuaHangScreen`, `TrangTaiKhoanScreen`, `QuanLyBoSuuTapScreen`).
  - **Right column**: Detail / CRUD action screens (`ChiTietSanPhamScreen`, `ChiTietCuaHangScreen`, `DanhSachDonDatHangScreen`, `ChiTietDonDatHangScreen`, `ThemBoSuuTapScreen`, `SuaBoSuuTapScreen`, `XacNhanXoaScreen`).
- **Connectors**:
  - **Straight direct black lines — NO bends/kinks** (do **not** use orthogonal/stepped elbows), **no arrowhead**, **no multiplicity**.
  - **Action label** sitting cleanly on/beside the line in **accented Vietnamese**, starting with `Kích ...` (e.g., `Kích mục Áo Xuân Hè`, `Kích Xem chi tiết`, `Kích mục Khuyến mãi`, `Kích Hệ thống cửa hàng`, `Kích chọn một cửa hàng`, `Kích Tài khoản`, `Kích vào Đơn đặt hàng`, `Kích vào một đơn hàng`, `Kích Quản lý bộ sưu tập`, `Kích nút Thêm mới`, `Kích nút Sửa`, `Kích nút Xóa`).

## Grouping
- Split into separate diagrams per Use Case group (e.g., *Nhóm use case chính / Frontend*, *Nhóm use case thứ cấp / Backend*) so lines never cross or clutter.

## PlantUML Template
```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
hide empty members
skinparam class {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam arrow {
  Color #000000
  FontName "Dialog"
}

class TrangQuanTriScreen <<screen>>
class QuanLyBoSuuTapScreen <<screen>>
class ThemBoSuuTapScreen <<screen>>
class SuaBoSuuTapScreen <<screen>>
class XacNhanXoaScreen <<screen>>

TrangQuanTriScreen -- QuanLyBoSuuTapScreen : Kích Quản lý bộ sưu tập
QuanLyBoSuuTapScreen -- ThemBoSuuTapScreen : Kích nút Thêm mới
QuanLyBoSuuTapScreen -- SuaBoSuuTapScreen : Kích nút Sửa
QuanLyBoSuuTapScreen -- XacNhanXoaScreen : Kích nút Xóa
@enduml
```
