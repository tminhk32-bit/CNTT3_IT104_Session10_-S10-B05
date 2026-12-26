# Phiếu kết quả kiểm

Họ tên: Đào Tuấn Minh
Lớp: HN_K26_CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): coccoc://version

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | trang W3C bị lỗi |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | trang W3C bị lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | số thẻ mỗi dòng: 8, số cột chân trang:4 ,không |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | ` #ffffff ` vì .footer-col h2 có 1 lớp + 1 thẻ nên thắng bất kể thứ tự |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | ` #1f5f8b ` vì h2 và h1, h2, h3 đều có 0 lớp + 1 thẻ nên quy tắc viết sau thắng |
