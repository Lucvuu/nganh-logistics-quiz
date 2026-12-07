# Nganh's Logistics Quiz

> **Anh Lực Vũ làm cho Nganh xinh gái ❤️**

Ứng dụng web trắc nghiệm từ vựng chuyên ngành **Logistics** (56 thuật ngữ tiếng Anh kèm nghĩa tiếng Việt) dành riêng cho Nganh (Trường Ngoại ngữ – Đại học Thái Nguyên, SFL TNU), tối ưu cho cả điện thoại và máy tính.

## Tính năng chính

- **Bộ gốc:** đúng 56 thuật ngữ và định nghĩa tiếng Anh trong file Nganh gửi (`Logistics_Glossary_Book_Format.docx`), không sửa chữ nào. Ba dạng: Định nghĩa → Từ, Từ → Định nghĩa, Trộn cả hai.
- **Bộ học thêm** (soạn dựa trên file gốc; nghĩa tiếng Việt và câu ví dụ là phần thêm, không có trong file gốc): Nghĩa Việt → Từ, Điền vào câu (56 câu ví dụ theo ngữ cảnh Logistics), Gõ từ (tự nhớ, chấp nhận viết tắt và sai 1 lỗi chính tả, có nút Gợi ý), và Thi thử trộn đủ 5 dạng.
- **Lọc linh hoạt:** Chọn 10 / 20 / 30 / Tất cả câu hỏi và chọn theo 7 nhóm chủ đề (*Đàm phán & Hợp đồng*, *Incoterms*, *Loại hàng & Tải trọng*, *Phương tiện đường bộ*, *Vận tải đường biển*, *Vận tải đường sắt*, *Hàng không & Đa phương thức*).
- **Trộn thông minh:** Trộn thứ tự câu hỏi và vị trí đáp án A/B/C/D bằng thuật toán Fisher–Yates; ưu tiên lấy đáp án nhiễu cùng chủ đề để luyện phân biệt chính xác.
- **Giải thích chi tiết sau khi chọn:** Hiện nghĩa tiếng Việt (chỉ hiện sau khi trả lời), định nghĩa đầy đủ, và đối chiếu với từ vừa chọn nhầm.
- **Cặp dễ nhầm:** 26 nhóm từ hay lẫn với nhau (CFR/CIF, CPT/CIP, FAS/FOB, DAP/DPU/DDP, Semi-trailer/Articulated Vehicle/Draw-bar Trailer…). Khi luyện, đáp án chỉ gồm các từ trong nhóm, sau mỗi câu có mẹo phân biệt bằng tiếng Việt. Có trang riêng để đọc trước từng nhóm và luyện riêng từng cặp. Mẹo phân biệt chỉ nhắc lại điểm khác nhau đã có trong định nghĩa gốc.
- **Phòng thi:** đồng hồ đếm ngược cho cả bài (45 / 30 / 20 giây mỗi câu), làm xong mới biết đúng sai, có nút Nộp bài sớm; hết giờ thì các câu chưa làm tính là sai và được liệt kê để ôn.
- **Hiệu ứng:** trả lời đúng có pháo giấy nhỏ bắn ra từ đáp án (tắt khi máy bật giảm chuyển động). Tab trình duyệt dùng logo SFL.
- **Phát âm:** nút loa đọc thuật ngữ và câu ví dụ bằng giọng tiếng Anh có sẵn trong trình duyệt (phím tắt P trên laptop).
- **Thống kê & Biểu đồ:** Điểm số tổng quan (biểu đồ tròn), tỷ lệ đúng theo chủ đề và theo dạng câu (xếp yếu nhất lên đầu, có nút luyện riêng dạng yếu nhất), lịch sử các lần làm bài, thời gian trung bình & 5 từ suy nghĩ lâu nhất, danh sách từ sai cần ôn.
- **Học thông minh:** Lưu tiến độ trên `localStorage`. **Ôn hôm nay** dùng lặp lại ngắt quãng (hộp Leitner): trả lời đúng thì từ được hẹn ôn lại sau 1, 2, 4, 7, 15 ngày; sai thì quay về ôn ngay. Có thêm **Ôn lại câu sai** và trang **Tiến độ** theo dõi 56 từ.

## Cách mở và sử dụng

1. **Mở trực tiếp trên máy tính / điện thoại:** Mở file `index.html` bằng trình duyệt (Chrome, Safari, Edge...). Không cần cài đặt hay chạy server.
2. **Mở qua GitHub Pages:** Bật **Settings → Pages** của repository (chọn branch `main` và thư mục `/ (root)`), sau đó mở đường dẫn GitHub Pages trên điện thoại hoặc laptop.

## Cách cập nhật danh sách từ vựng

1. Chỉnh sửa file dữ liệu gốc `terms.json` (mỗi phần tử gồm `"t"` là thuật ngữ tiếng Anh và `"d"` là định nghĩa tiếng Anh).
2. Mở file `index.html`, tìm mảng `const TERMS = [...]` trong thẻ `<script>` và cập nhật các mục tương ứng (`t`, `d`, nhóm chủ đề `g`, nghĩa tiếng Việt `vi`, và câu ví dụ `ex`, trong đó từ cần điền đặt trong dấu `{...}`).
