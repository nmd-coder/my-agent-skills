# My Agent Skills

Tổng hợp các Agent Skills tùy chỉnh tuân theo chuẩn hệ sinh thái [skills.sh](https://skills.sh/), dùng cho các AI coding assistant như **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, v.v.

---

## Danh sách Skill

### `course-project-report`

Skill hướng dẫn cấu trúc, định dạng và trình bày **quyển báo cáo Bài tập lớn (`.docx`)** và **slide bảo vệ (`.pptx`)** cho các học phần thuộc lĩnh vực Công nghệ thông tin (IT).

#### Nội dung chính được đóng gói
- **Cấu trúc quyển báo cáo (từ 30 trang trở lên, không giới hạn tối đa)**: Đầy đủ thứ tự từ Trang bìa + Bìa lót (nếu có), Lời cảm ơn, Mục lục, Danh mục thuật ngữ/hình vẽ/bảng biểu, Mở đầu (bắt đầu từ trang 1), các chương (kèm Tiểu kết Chương), Kết luận & Kiến nghị / Hướng phát triển, Tài liệu tham khảo đến Phụ lục.
- **Quy cách định dạng Word (`.docx`)**:
  - Khổ A4 (`210 x 297 mm`), font `Times New Roman` cỡ **14**, dãn dòng **1.5 lines**.
  - Căn lề: Trên `2,5 cm` · Dưới `2 cm` · Trái `3,5 cm` · Phải `2 cm`.
  - Đánh số trang ở giữa phía trên đầu trang; đánh số đề mục tối đa 4 chữ số (`1.1.2.1`).
  - **Quy tắc gạch đầu dòng**: Không dùng chấm tròn (`•`, `●`, `○`); dùng `-` cho ý mức 1 và `+` cho ý mức 2 (chỉ thụt dòng đầu `first-line indent` như đoạn văn thường, dòng 2 trở đi sát lề trái — không dùng `hanging indent` hay list tự động).
  - **Quy tắc viết tắt & trích dẫn**: Chỉ viết tắt thuật ngữ dùng > 3 lần; phân nhóm tài liệu tham khảo theo ngôn ngữ, sắp xếp ABC (tác giả Việt theo tên, tác giả nước ngoài theo họ) và thụt lề `1 cm` từ dòng thứ 2.
- **Mẫu Bìa & Mẫu Mục lục**: Theo chuẩn Phụ lục C & D (HaUI).
- **Quy cách Slide báo cáo (`.pptx`)**: Tỉ lệ `16:9`, font thống nhất (`>= 22 pt` cho nội dung, `>= 26 pt` cho tiêu đề), `6–10` dòng/slide, cấu trúc slide đầu/giữa/cuối và hiệu ứng đơn giản, nhanh.

> Có thể kết hợp cùng các skill xử lý file như `docx` và `pptx` để AI tự động xuất ra file Word và PowerPoint hoàn chỉnh.

---

### `uml-erd-diagram-style`

Skill quy chuẩn style, định dạng hiển thị và quy ước mô hình hóa cho 4 loại biểu đồ: **Use Case**, **Class (BCE/MVC)**, **Sequence** và **ERD (vật lý & logic)**.

#### Nội dung chính được đóng gói
- **Visual Style thống nhất**: Nền trắng hoàn toàn (`#FFFFFF`), viền & đường nối đen `#000000` (`1.0px`), đường nối vuông góc (`Orthogonal`), font `Times New Roman` 14pt, tắt khung biểu đồ ngoài (`showDiagramFrame=F`).
- **Ngôn ngữ tiếng Việt chủ đạo**: Tên tác nhân, use case, lớp, thuộc tính, phương thức, message, bảng/cột ERD ưu tiên tiếng Việt; chỉ dùng tiếng Anh cho hậu tố/từ khóa kỹ thuật chuẩn (`UI`, `Controller`, `Service`, `DAO`, `alt`, `loop`, `PK`, `FK`, kiểu dữ liệu SQL).
- **Quy cách từng loại biểu đồ (`references/`)**:
  - `use-case-diagram.md`: Không vẽ khung biên hệ thống & khung ngoài, giữ quan hệ `«Include»`/`«Extend»`.
  - `class-diagram.md`: Mô hình BCE (`«boundary»`, `«control»`, `«entity»`, `«interface»`), đủ 3 ngăn và visibility (`+`, `-`, `#`).
  - `sequence-diagram.md`: Thứ tự `Actor → Boundary → Control → Entity`, đánh số phân cấp (`1`, `1.1`, `1.2`), activation bars, mũi tên trả về nét đứt, `alt`/`loop`.
  - `erd-diagram.md`: Bảng `UPPER_SNAKE_CASE` không dấu, cột `PascalCase` không dấu, Crow's Foot identifying/non-identifying.

---

## Cài đặt

### Dùng `skills` CLI (Khuyên dùng)

```bash
# Cài đặt global cho Antigravity
npx skills add nmd-coder/my-agent-skills --skill course-project-report -a antigravity -g -y
npx skills add nmd-coder/my-agent-skills --skill uml-erd-diagram-style -a antigravity -g -y

# Trên Windows PowerShell (nếu npx.ps1 bị chặn ExecutionPolicy)
npx.cmd skills add nmd-coder/my-agent-skills --skill uml-erd-diagram-style -a antigravity -g -y
```

Để cài tất cả skill cho các agent được phát hiện trên máy:
```bash
npx skills add nmd-coder/my-agent-skills --all -g -y
```

### Cài đặt thủ công

Copy thư mục skill trong `skills/` vào thư mục skills global của agent bạn đang dùng:
- **Antigravity**: `~/.gemini/config/skills/<skill-name>`
- **Claude Code**: `~/.claude/skills/<skill-name>`
- **Gemini CLI**: `~/.gemini/skills/<skill-name>`

---

## Cấu trúc thư mục

```text
my-agent-skills/
├── README.md
└── skills/
    ├── course-project-report/
    │   └── SKILL.md
    └── uml-erd-diagram-style/
        ├── SKILL.md
        └── references/
            ├── class-diagram.md
            ├── erd-diagram.md
            ├── sequence-diagram.md
            └── use-case-diagram.md
```
