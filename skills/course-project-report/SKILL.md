---
name: course-project-report
description: >-
  Hướng dẫn cấu trúc, định dạng và trình bày quyển báo cáo bài tập lớn (.docx)
  và slide thuyết trình (.pptx) cho các học phần thuộc lĩnh vực Công nghệ thông
  tin (IT). Kích hoạt khi người dùng cần viết, định dạng, kiểm tra hoặc tạo
  báo cáo bài tập lớn, đề cương, tài liệu tham khảo hay slide bảo vệ bài tập lớn.
---

# Trình bày Báo cáo Bài tập lớn (Lĩnh vực IT)

Skill này đóng gói chuẩn trình bày **quyển báo cáo Bài tập lớn** và **slide báo cáo** cho các học phần thuộc lĩnh vực Công nghệ thông tin (IT).

> Khi cần xuất file `.docx` hoặc `.pptx` thực tế, kết hợp quy chuẩn trong skill này với các skill `docx` hoặc `pptx`.

---

## 1. Cấu trúc quyển báo cáo (đúng thứ tự)

- **Độ dài**: Tối thiểu **30 trang**, tối đa **70 trang**.
- **Thứ tự các phần**:
  1. **Bìa báo cáo**: Mặc định **1 trang bìa** trên file `.docx` (hoặc **2 trang**: bìa chính + bìa lót giống bìa chính khi đóng quyển in ấn / giảng viên yêu cầu). Khung viền trang bìa dùng **màu đen** (viền đôi); *"trang bìa màu xanh"* là quy ước loại giấy bìa khi in, **không** tô nền xanh hay đổi màu chữ/khung sang màu xanh trong file Word.
  2. **LỜI CAM ĐOAN** *(nếu có theo mẫu học phần)* & **LỜI CẢM ƠN**: Mỗi mục trên **1 trang riêng** (ngắn gọn, trang trọng).
  3. **MỤC LỤC**: Trình bày theo Phụ lục D; phần đầu đánh số trang bằng chữ số **La Mã viết thường (`i, ii, iii...`)**, trang bìa **không** đánh số; phần `MỞ ĐẦU` bắt đầu đánh số Ả Rập từ **trang 1**.
  4. **DANH MỤC CÁC THUẬT NGỮ, KÝ HIỆU VÀ CÁC CHỮ VIẾT TẮT** *(nếu có)*: Giải thích toàn bộ thuật ngữ, ký hiệu, chữ viết tắt được dùng **> 3 lần**, xếp theo thứ tự **ABC**.
  5. **DANH MỤC HÌNH VẼ** *(nếu có)*: Đánh chỉ số `Hình <chương>.<STT>. <Tên/giải thích>`, đặt **phía dưới** hình vẽ (VD: *Hình 2.1. Sơ đồ minh họa hoạt động của người dùng hệ thống ABC*).
  6. **DANH MỤC BẢNG BIỂU** *(nếu có)*: Đánh chỉ số `Bảng <chương>.<STT>. <Tên/giải thích>`, đặt **phía trên** bảng biểu (VD: *Bảng 2.1. Bảng tổng hợp số liệu người dùng*).
     *(Nếu học phần có mục **TÓM TẮT (ABSTRACT)**, đặt ngay sau các danh mục và vẫn thuộc phần đầu đánh số La Mã trước `MỞ ĐẦU`.)*
  7. **MỞ ĐẦU** *(tối đa **2 trang**, bắt đầu từ trang 1)* gồm 5 ý ngắn gọn:
     - Lý do chọn chủ đề/đề tài
     - Mục tiêu nghiên cứu (mỗi mục tiêu một gạch đầu dòng `-`)
     - Đối tượng và phạm vi nghiên cứu (mô hình, phương pháp, công cụ, thuật toán, ngôn ngữ, lý thuyết & vận dụng thực tế; phạm vi thời gian, không gian/địa điểm, lĩnh vực)
     - Kết quả mong muốn đạt được (gạch đầu dòng `-`)
     - Cấu trúc của báo cáo (số phần, số chương, tóm tắt nội dung từng chương)
  8. **Các chương nội dung (`Chương 1`, `Chương 2`, ...)**:
     - Đầu mỗi chương: **Phần giới thiệu chương** (3–5 câu nêu nội dung dự định trình bày).
     - Các mục/tiểu mục đánh số phân cấp (`1.1.`, `1.1.1.`, ...).
     - Cuối mỗi chương: **Phần kết luận chương** (trình bày kết quả đạt được trong chương).
  9. **KẾT LUẬN VÀ KIẾN NGHỊ**: Tách rõ 2 mục `Kết luận` và `Kiến nghị`.
  10. **TÀI LIỆU THAM KHẢO** *(và Phụ lục nếu có)*.

---

## 2. Quy cách định dạng quyển báo cáo (Word / `.docx`)

| Thuộc tính | Quy chuẩn bắt buộc |
| :--- | :--- |
| **Khổ giấy & in ấn** | A4 (`210 x 297 mm`), in trên 1 mặt giấy trắng |
| **Phông, cỡ & màu chữ** | `Times New Roman`, cỡ **14**, **màu chữ đen** (`#000000`) đồng nhất cho toàn bộ văn bản chính, các đề mục và nội dung bảng biểu (không dùng màu xanh/xám mặc định của Word Heading) |
| **Mật độ & dãn dòng** | Mật độ bình thường (không nén/kéo dãn chữ), dãn dòng **1.5 lines** (`w:line="360"`) |
| **Căn lề & thụt đầu dòng** | Trên: **2,5 cm** · Dưới: **2 cm** · Trái: **3,5 cm** · Phải: **2 cm**. Đoạn văn nội dung căn chỉnh đồng nhất (**Justify**), **thụt đầu dòng 1 tab** (`1,27 cm` / `720 dxa`) |
| **Ngoại lệ không thụt đầu dòng** | Trang bìa, tiêu đề chương/mục, chú thích hình/bảng, ảnh/sơ đồ căn giữa, nội dung trong ô bảng, Mục lục/Danh mục, Tài liệu tham khảo (hanging indent `1 cm`), chữ ký căn phải |
| **Đánh số trang** | Ở **giữa, phía trên đầu mỗi trang** (`<w:jc w:val="center"/>`, không dùng tab cố định vì lề trái 3,5 cm lệch tâm với lề phải 2 cm). Trang bìa không đánh số; phần đầu dùng La Mã thường (`i, ii...`); từ `MỞ ĐẦU` trở đi đánh số Ả Rập từ `1` (hiển thị cả trang đầu của `MỞ ĐẦU`, tắt `Different First Page`) |
| **Ngắt trang & đề mục** | Các mục phần đầu, `MỞ ĐẦU`, mỗi `CHƯƠNG`, `KẾT LUẬN VÀ KIẾN NGHỊ`, `TÀI LIỆU THAM KHẢO` bắt đầu ở trang mới (`pageBreakBefore`). Không đặt `pageBreakBefore` trên đoạn rỗng chứa `sectPr` |
| **Đánh số, phân cấp & in đậm đề mục** | Nhóm số tối đa **4 chữ số**, chữ số đầu chỉ số chương (VD: `1.1.2.1.`). **Các đề mục được in đậm** để phân cấp rõ ràng; **không tùy tiện in đậm các nội dung thông thường** trong đoạn văn. Tiêu đề cấp 2/3/4 (`1.1.`, `1.1.1.`, `1.1.1.1.`) đặt `left="0"`, `firstLine="0"` ở cả style và `numbering.xml` (xóa `<w:ind>` thừa trên đoạn) để cấp lớn không bị thụt sâu hơn cấp nhỏ; chỉ thụt bậc trong **Mục lục** (`TOC 1/2/3/4`) |
| **Nhãn Hình & Bảng** | Dùng **in nghiêng thường** (căn giữa, **không in đậm** phần `Hình X.Y.` / `Bảng X.Y.`). Đặt `keepNext` trên nhãn bảng (để dính với bảng) và trên đoạn chứa hình (để dính với nhãn hình). Ưu tiên style riêng (`Hình`, `Bảng`) + `TOC \t` thay cho `SEQ` field dễ dính số thừa khi nhấn `F9` |
| **Bảng/Hình khổ ngang** | Đầu bảng nằm ở phía lề trái của trang |
| **Kiểu bảng (Table layout)** | Dùng kiểu **Grid Table** (đầy đủ 6 cạnh viền lưới cho ô, hàng, cột), có padding trong ô (`tblCellMar`), bật `tblHeader` lặp lại hàng tiêu đề khi qua trang và `cantSplit` trên từng hàng; tổng chiều rộng vừa vùng in A4 (`≤ 15,5 cm` / `8788 dxa`) |

### Quy tắc gạch đầu dòng & liệt kê
- **Tuyệt đối không** sử dụng dấu chấm tròn (`•`, `●`, `○`) làm gạch đầu dòng hay ký hiệu mở đầu cho một ý.
- Dùng dấu gạch ngang **`-`** cho cấp nội dung thứ nhất (mức 1, lùi đồng bộ theo vị trí 1 tab, VD: `left="1080"`, `hanging="360"`).
- Dùng dấu cộng **`+`** cho cấp nội dung sâu hơn (mức 2 trở đi lồng trong mức 1, VD: `left="1440"`, `hanging="360"`).

### Văn phong, mạch lạc & nguyên tắc chỉnh sửa
- **Văn phong học thuật**: Chuyên nghiệp, khách quan, tự nhiên, rõ ràng và súc tích; sử dụng đúng thuật ngữ chuyên ngành IT; hạn chế diễn đạt sáo rỗng, dài dòng hoặc mang cảm giác văn bản do AI tạo ra.
- **Trình tự logic & liên kết**: Sắp xếp các nội dung theo trình tự logic, đảm bảo có sự liên kết tự nhiên giữa các đoạn văn và các đề mục.
- **Nguyên tắc chỉnh sửa báo cáo có sẵn**: Ưu tiên giữ nguyên nội dung, hình ảnh, bảng biểu và cấu trúc ban đầu; **không tự ý thêm, xóa hoặc thay đổi nội dung** nếu không được yêu cầu, chỉ điều chỉnh đúng những phần nằm trong phạm vi chỉnh sửa.

### Quy tắc viết tắt
- Không lạm dụng viết tắt; chỉ viết tắt từ/cụm từ/thuật ngữ dùng **trên 3 lần** trong báo cáo (chỉ đưa các từ dùng `> 3` lần vào Danh mục chữ viết tắt).
- Lần xuất hiện đầu tiên phải viết đầy đủ kèm chữ viết tắt trong ngoặc đơn `(...)`.
- Không viết tắt cụm từ dài hoặc cả mệnh đề.

### Quy tắc trích dẫn Tài liệu tham khảo
1. **Phân nhóm ngôn ngữ**: Xếp riêng theo từng ngôn ngữ (Việt, Anh, Pháp, Đức, Nga, Trung, Nhật...). Giữ nguyên văn tài liệu tiếng nước ngoài, không phiên âm hay dịch (ngôn ngữ ít người biết có thể kèm bản dịch tiếng Việt).
2. **Thứ tự ABC**:
   - Tác giả nước ngoài: xếp ABC theo **họ**.
   - Tác giả Việt Nam: xếp ABC theo **tên**, giữ nguyên thứ tự thông thường (không đảo tên lên trước họ).
   - Không có tên tác giả: xếp ABC theo chữ cái đầu tên cơ quan ban hành.
3. **Định dạng từng loại**:
   - **Sách / Giáo trình / Báo cáo**:
     `Tên tác giả hoặc cơ quan ban hành (Năm xuất bản), *Tên sách/giáo trình/báo cáo*, Nhà xuất bản, Nơi xuất bản.`
   - **Bài báo tạp chí / Bài trong sách**:
     `Tên các tác giả (Năm công bố), "Tên bài báo", *Tên tạp chí hoặc tên sách*, Tập(Số), trang đầu-trang cuối.`
   - **Văn bản pháp quy / Quy chuẩn**:
     `Cơ quan ban hành (Năm ban hành), *Tên/Số hiệu văn bản quy phạm*, Nơi ban hành.`
   - **Tài liệu trực tuyến / Website**:
     `Tác giả hoặc tổ chức (Năm), *Tên tài liệu/trang web*, URL.`
4. **Thụt lề**: Nếu mục dài hơn 1 dòng, từ dòng thứ 2 lùi vào **1 cm** so với dòng đầu (hanging indent `1 cm` = `567 dxa`).

---

## 3. Mẫu Bìa & Mẫu Mục lục (Phụ lục C & D)

### Mẫu bìa (Phụ lục C)
```text
ĐẠI HỌC CÔNG NGHIỆP HÀ NỘI          (In hoa, IN ĐẬM)
TRƯỜNG CÔNG NGHỆ THÔNG TIN VÀ TRUYỀN THÔNG   (In hoa, IN ĐẬM)
---------------------------------------      (Tách thoáng dưới chân chữ)
[Logo HaUI - School of Information & Communications Technology]

BÁO CÁO BÀI TẬP LỚN                  (In hoa, IN ĐẬM)
HỌC PHẦN: <MÃ – TÊN HỌC PHẦN>

TÊN CHỦ ĐỀ NGHIÊN CỨU                (In hoa, IN ĐẬM)

GVHD: ......... (Ghi học hàm, học vị chuẩn: ThS., TS., PGS.TS., Họ và tên)
Nhóm / Lớp: ................... Khóa: ...................
Sinh viên: Họ và tên – Mã SV

Hà Nội – Năm 202...                  (In đậm, đặt gần sát đáy khung bìa)
```

**Lưu ý dàn trang bìa Word (`.docx`)**:
- Toàn bộ nội dung trang bìa phải nằm **trọn trong 1 trang** bên trong khung viền đen (`pgBorders`), phân bố khoảng cách đều từ trên xuống dưới để dòng `Hà Nội – Năm 202...` nằm gần sát đáy khung mà **không tràn sang trang 2**.
- Lưu ý cơ chế gộp khoảng cách đoạn trong Word: giữa hai đoạn văn liền kề, khoảng cách thực tế là `max(after_trên, before_dưới)` (không cộng dồn), trong khi giữa đoạn văn và bảng (`<w:tbl>`) thì giữ nguyên; chỉ nên tăng `before` của dòng `Hà Nội – Năm 202...` ở mức vừa khít vùng in A4 (`14287 dxa`) sau khi đã trừ phần trên và bảng thông tin.
- Bật `<w:updateFields w:val="true"/>` trong `word/settings.xml` để Word tự cập nhật số trang khi mở file; nếu môi trường có Word/LibreOffice, luôn render ra ảnh/PDF để kiểm tra trực quan trang bìa và phân cấp mục lục trước khi bàn giao.

### Mẫu mục lục (Phụ lục D)
```text
MỤC LỤC                                                Trang
Lời cam đoan *(nếu có)* ................................... i
Lời cảm ơn ............................................... ii
Danh mục các thuật ngữ, ký hiệu và các chữ viết tắt ...... iv
Danh mục hình vẽ .......................................... v
Danh mục bảng biểu ....................................... vi
Tóm tắt (Abstract) *(nếu có)* ........................... vii
MỞ ĐẦU .................................................... 1
CHƯƠNG 1. ...
  1.1. ...
    1.1.1. ...
    1.1.2. ...
CHƯƠNG 2. ...
  2.1. ...
KẾT LUẬN VÀ KIẾN NGHỊ
TÀI LIỆU THAM KHẢO
```

---

## 4. Quy cách trình bày Slide báo cáo (`.pptx`)

- **Tỉ lệ khung hình**: **16:9** (On-screen Show).
- **Font & kích thước**: Thống nhất font & size toàn deck (VD `Arial`: nội dung tối thiểu **22 pt**, tiêu đề tối thiểu **26 pt**).
- **Mật độ chữ**: **6 đến 10 dòng** trên một slide (cô đọng, rành mạch, không nhồi quá nhiều chi tiết).
- **Thứ tự nội dung slide**:
  - **Slide 1**: Tên báo cáo/chủ đề nghiên cứu, người hướng dẫn, nhóm thực hiện (Họ và tên – Mã sinh viên), Lớp, địa điểm – tháng/năm (`Hà Nội, tháng ... năm ...`).
  - **Slide 2**: Đề mục các nội dung chính của báo cáo.
  - **Slide 3 trở đi**: Tóm lược chi tiết các nội dung nghiên cứu chính trong báo cáo.
  - **Slide cuối**: Kết luận và kiến nghị.
- **Hiệu ứng (Animations & Transitions)**: Sử dụng **đơn giản, thời gian chuyển nhanh**; tránh hiệu ứng quá chậm hoặc lạm dụng quá nhiều.
