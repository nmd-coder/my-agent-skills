# Entity Relationship Diagram (ERD) Style & Format

## Visual & Layout Settings
- **Shapes (`DBTable`)**:
  - Fill: `#FFFFFF` (`rgb(255, 255, 255)`) — solid white fill.
  - Border: `#000000` (`1.0px`).
  - Font: `Times New Roman` (or `Dialog`), `#000000`.
- **Connectors (`DBForeignKey`)**:
  - Line: `#000000` (`1.0px`), Crow's Foot notation, `connectorStyle=1` (orthogonal).
  - `_pointForeignKeyEndToColumn=F` (connectors attach cleanly to table edges, not individual rows).
- **Physical vs. Logical Display Options**:
  - **Physical ERD** (default for database design): `_showColumnTypes=T`, `_showExtraColumnProperties=T`, `_alignColumnProperties=T`, `_columnConstraintsDisplayOption=2`, `showSchemaName=T`.
  - **Logical / Conceptual ERD**: `_showColumnTypes=F`, `_showExtraColumnProperties=F` (shows table names and PK/FK keys only).

## Modeling & Naming Conventions (Physical ERD)
- **Language**: Table names, column names, and relationship labels MUST be **primarily in Vietnamese**; limit English to SQL data types (`varchar`, `int`, `datetime`, `decimal`, `text`), constraint tags (`PK`, `FK`), and unavoidable technical terms.
1. **Table Names**:
   - `UPPER_SNAKE_CASE` in Vietnamese without accents.
   - Examples: `DANH_MUC`, `SAN_PHAM`, `BIEN_THE_SAN_PHAM`, `BO_SUU_TAP`, `DON_HANG`, `DON_HANG_SAN_PHAM`, `LICH_SU_TRANG_THAI`, `PT_THANH_TOAN`, `THANH_TOAN`, `GIO_HANG_SAN_PHAM`, `TON_KHO`, `CUA_HANG`.
   - Junction/bridge tables combine both table names: `DON_HANG_SAN_PHAM`, `GIO_HANG_SAN_PHAM`.
2. **Column Names**:
   - `PascalCase` in Vietnamese without accents.
   - Primary Key: `Ma<VietTat>` (e.g., `MaSP`, `MaBST`, `MaDH`, `MaKH`).
   - Attributes: `TenSP`, `MoTa`, `ChatLieu`, `GioiThieu`, `NgayBatDau`, `TrangThai`.
   - Foreign Keys: Keep the referenced PK name (e.g., `MaDM`, `MaBST`) or clarify role if multiple FKs exist.
3. **Column Properties**:
   - Always specify data type + length (`varchar(10)`, `nvarchar(50)`, `int`, `bigint`, `datetime`, `decimal`, `text`) and nullability (`NOT NULL` / `NULL`).
4. **Relationships**:
   - **Non-identifying** (dashed line): Child has its own independent PK (`identifying=F`).
   - **Identifying** (solid line): Child's PK includes the parent's FK, common in junction tables (`identifying=T`).

## PlantUML Template (Physical ERD)
```plantuml
@startuml
hide circle
skinparam linetype ortho
skinparam shadowing false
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
  * **MaBST** : varchar(10) <<PK>>
  --
  * TenBST : nvarchar(50)
  * NgayBatDau : datetime
  * NgayKetThuc : datetime
  * TrangThai : nvarchar(20)
}

entity "SAN_PHAM" as sp {
  * **MaSP** : varchar(10) <<PK>>
  --
  * TenSP : nvarchar(50)
  MoTa : text
  ChatLieu : nvarchar(50)
  * MaBST : varchar(10) <<FK>>
}

bst ||..o{ sp : ""
@enduml
```
