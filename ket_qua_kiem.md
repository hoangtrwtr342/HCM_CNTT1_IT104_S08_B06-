# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 150.0.7871.250 / Electron 43.8.13 (kết quả đo bằng Playwright)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được: dịch vụ W3C đang offline do thông báo hệ thống "System intrusion", validator HTML không thể truy cập lúc kiểm |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được: dịch vụ validation của W3C hiện đang offline, không thể gửi tệp CSS để kiểm |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px; chiều cao 388,59375 px; đệm 20 px ở 4 cạnh; viền 1 px; box-sizing: border-box |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng thẻ tăng thành 378 px; box-sizing chuyển thành content-box; có cuộn ngang (scrollWidth 397 px, clientWidth 375 px) |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên khoảng 13 px và mép phải khoảng 13 px; giá trị CSS là top/right 12 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn không còn neo theo thẻ: chạy gần góc trên bên phải vùng chứa trang, tọa độ khoảng (282 px, 12 px), và rời khỏi vị trí trong thẻ |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Khi cuộn: mép trên header vẫn ở 0 px, header cao 87,78125 px, nền trắng và z-index 10 chặn thẻ đè lên; khi tạm tắt z-index, điểm giữa vùng header che thấy phần ảnh thẻ sản phẩm, nghĩa là thẻ có thể đè lên header |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ nhãn trắng trên đỏ #b42318: 6,57 : 1; chữ giá #b42318 trên nền trắng: 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên K1: Quicksand (700); câu mô tả: Noto Sans (400) |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | 390 px: không cuộn ngang khi `box-sizing: border-box`; 1280 px: không cuộn ngang (scrollWidth bằng clientWidth khoảng 1265 px) |
