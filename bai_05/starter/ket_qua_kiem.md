# Phiếu kết quả kiểm

Họ tên: Nguyễn Hải Anh
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium (phiên bản DevTools tích hợp)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm được: dịch vụ W3C đang offline do thông báo security incident (không xác nhận số 0) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm được: dịch vụ W3C đang offline do thông báo security incident (không xác nhận số 0) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159,2 px (kết quả đo khoảng 159 px) |
| 768 px: bố cục thẻ và chân trang so với mẫu | 2 thẻ mỗi dòng (4 dòng), thẻ rộng 348 px; 4 cột chân trang một hàng, cột rộng 162 px; không cuộn ngang |
| 1280 px: bố cục thẻ và chân trang so với mẫu | 4 thẻ mỗi dòng (2 dòng), thẻ rộng 290 px; 4 cột chân trang một hàng, cột rộng 290 px; không cuộn ngang |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (`#ffffff`). Bộ chọn `.footer-col h2` có độ đặc hiệu 0-1-1: 0 id, 1 lớp, 1 thẻ; bộ chọn `h1, h2, h3` có 0-0-1. Nên `.footer-col h2` thắng dù viết ở đầu tệp |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (`#1f5f8b`). Cả `h2` và `h1, h2, h3` đều có độ ưu tiên 0-0-1. Quy tắc `h1, h2, h3` viết sau trong tệp, vì vậy theo thứ tự khai báo nó thắng h2 đứng ở đầu |
