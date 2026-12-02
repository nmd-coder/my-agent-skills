# Class Diagram Style & Format (BCE / MVC)

## Visual & Layout Settings
- **Shapes (`Class`)**:
  - Fill: solid `#FFFFFF`, border `#000000` (`1.0px`).
  - Font: `Times New Roman`, `#000000`.
  - Display options:
    - `showStereotypeIconName=1` (show `«boundary»`, `«control»`, `«entity»` or stereotype icons)
    - `showAttributeType=1`, `showInitialAttributeValue=T`
    - `showOperationType=1`, `showOperationSignature=T`, `showParameterNameInOperationSignature=T`
    - `showEmptyCompartments=1`, `visibilityStyle=1` (`+`, `-`, `#`)
- **Connectors (`Association`)**:
  - Solid black `#000000` (`1.0px`), `Dialog` font.
  - Show multiplicity (`showFromMultiplicity=T`, `showToMultiplicity=T`) and role names (`showFromRoleName=T`, `showToRoleName=T`).

## Modeling & Naming Conventions (Per Use Case)
Design one Class Diagram per Use Case following the **Boundary–Control–Entity (BCE)** pattern.
- **Language**: Domain names, attributes, and operations MUST be **primarily in Vietnamese**; restrict English to standard technical suffixes/prefixes (`UI`, `Controller`, `get`/`set`) and UML stereotypes (`«boundary»`, `«control»`, `«entity»`).

1. **Boundary Class (`«boundary»`)**:
   - Naming: `<UseCaseName>UI` (e.g., `XemBoSuuTapUI`, `BaoTriBoSuuTapUI`, `XemDonDatHangUI`).
   - Operations: UI interaction handlers (`+ yeuCauXemBoSuuTap()`, `+ hienThiDanhSach()`).
2. **Control Class (`«control»`)**:
   - Naming: `<UseCaseName>Controller` (e.g., `XemBoSuuTapController`, `BaoTriBoSuuTapController`).
   - Operations: `camelCase` business logic methods (`+ yeuCauXemBoSuuTap()`, `+ getChiTietSP()`).
3. **Entity Classes (`«entity»`)**:
   - Naming: `UPPER_SNAKE_CASE` matching physical ERD tables (e.g., `BO_SUU_TAP`, `SAN_PHAM`, `DON_HANG`, `DON_HANG_SAN_PHAM`, `BIEN_THE_SAN_PHAM`).
   - Attributes: `PascalCase` Vietnamese without accents (e.g., `MaBST`, `TenBST`, `NgayBatDau`, `NgayKetThuc`, `TrangThai`).
   - Operations: getters/setters & data access (`+ getMaBST()`, `+ getDanhSachSP()`).

> **Alternative (Domain/Analysis Class Diagram)**: For high-level domain models without BCE, use spaced Vietnamese names (`Sản phẩm`, `Khách hàng`, `Hóa đơn`, `Chi tiết hóa đơn`) with Aggregation (`◇──`) and Composition (`◆──`).

## PlantUML Template
```plantuml
@startuml
skinparam shadowing false
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 14
skinparam class {
  BackgroundColor #FFFFFF
  BorderColor #000000
}
skinparam arrow {
  Color #000000
  FontName "Dialog"
}

class XemBoSuuTapUI <<boundary>> {
  + hienThiBoSuuTap()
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
}

class SAN_PHAM <<entity>> {
  - MaSP
  - TenSP
  + getDanhSachSP()
}

XemBoSuuTapUI -- XemBoSuuTapController
XemBoSuuTapController -- BO_SUU_TAP
XemBoSuuTapController -- SAN_PHAM
BO_SUU_TAP "1" -- "0..*" SAN_PHAM
@enduml
```
