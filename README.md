# My Agent Skills

Tổng hợp các Agent Skills tùy chỉnh tuân theo chuẩn hệ sinh thái [skills.sh](https://skills.sh/), dùng cho các AI coding assistant như **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, v.v.

---

## Danh sách Skill

### `course-project-report`

Skill hướng dẫn cấu trúc, định dạng và trình bày **quyển báo cáo Bài tập lớn (`.docx`)** và **slide bảo vệ (`.pptx`)** cho các học phần thuộc lĩnh vực Công nghệ thông tin (IT).

#### Nội dung chính được đóng gói
- **Cấu trúc quyển báo cáo (30–70 trang)**: Đầy đủ thứ tự từ Trang bìa xanh + Bìa lót, Lời cảm ơn, Mục lục, Danh mục thuật ngữ/hình vẽ/bảng biểu, Mở đầu (tối đa 2 trang, bắt đầu từ trang 1), các chương (kèm giới thiệu 3–5 câu và kết luận chương), Kết luận & Kiến nghị, đến Tài liệu tham khảo.
- **Quy cách định dạng Word (`.docx`)**:
  - Khổ A4 (`210 x 297 mm`), font `Times New Roman` cỡ **14**, dãn dòng **1.5 lines**.
  - Căn lề: Trên `2,5 cm` · Dưới `2 cm` · Trái `3,5 cm` · Phải `2 cm`.
  - Đánh số trang ở giữa phía trên đầu trang; đánh số đề mục tối đa 4 chữ số (`1.1.2.1`).
  - **Quy tắc gạch đầu dòng**: Không dùng chấm tròn (`•`, `●`, `○`); dùng `-` cho ý mức 1 và `+` cho ý mức 2.
  - **Quy tắc viết tắt & trích dẫn**: Chỉ viết tắt thuật ngữ dùng > 3 lần; phân nhóm tài liệu tham khảo theo ngôn ngữ, sắp xếp ABC (tác giả Việt theo tên, tác giả nước ngoài theo họ) và thụt lề `1 cm` từ dòng thứ 2.
- **Mẫu Bìa & Mẫu Mục lục**: Theo chuẩn Phụ lục C & D (HaUI).
- **Quy cách Slide báo cáo (`.pptx`)**: Tỉ lệ `16:9`, font thống nhất (`>= 22 pt` cho nội dung, `>= 26 pt` cho tiêu đề), `6–10` dòng/slide, cấu trúc slide đầu/giữa/cuối và hiệu ứng đơn giản, nhanh.

> Có thể kết hợp cùng các skill xử lý file như `docx` và `pptx` để AI tự động xuất ra file Word và PowerPoint hoàn chỉnh.

---

## Cài đặt

### Dùng `skills` CLI (Khuyên dùng)

```bash
# Cài đặt global cho Antigravity
npx skills add <github-username>/my-agent-skills --skill course-project-report -a antigravity -g -y

# Trên Windows PowerShell (nếu npx.ps1 bị chặn ExecutionPolicy)
npx.cmd skills add <github-username>/my-agent-skills --skill course-project-report -a antigravity -g -y
```

Để cài cho tất cả các agent được phát hiện trên máy:
```bash
npx skills add <github-username>/my-agent-skills --skill course-project-report -g -y
```

### Cài đặt thủ công

Copy thư mục `skills/course-project-report` vào thư mục skills global của agent bạn đang dùng:
- **Antigravity**: `~/.gemini/config/skills/course-project-report`
- **Claude Code**: `~/.claude/skills/course-project-report`
- **Gemini CLI**: `~/.gemini/skills/course-project-report`

---

## Cấu trúc thư mục

```text
my-agent-skills/
├── README.md
└── skills/
    └── course-project-report/
        └── SKILL.md
```
