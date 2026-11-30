# Bàn giao chặng 1 · SaoBang

Phạm vi bàn giao theo [TEAM.md](../../TEAM.md)

## Sản phẩm đã chuẩn bị

| Tệp | Phần chặng 1 đã có | Trạng thái |
|---|---|---|
| [REPORT.md](REPORT.md) | Timeline, phân biệt phát hiện bất thường với xác định nguyên nhân; đủ câu 1–7 của Phần A; bảng ba loại chi phí, phép tính và nguồn NASA/JPL có số trang | Sẵn sàng để Phương đọc, đối chiếu và phát triển Phần B |
| [ban-do-vai-tro.md](ban-do-vai-tro.md) | Cột bảng doanh thu theo kênh đủ 11 mục; chức danh, quyền quyết định và quy tắc được ghi là đề xuất; có căn cứ từ hồ sơ CaseCo và trích luật | Phương tiếp tục cột bảng dữ liệu chuyến đi và rà cả hai cột |
| [cam-ket-nhom.md](cam-ket-nhom.md) | Đủ 5 mục, gồm lịch tuần và cách xử lý bất đồng | Hai thành viên đã thống nhất; người dùng xác nhận ngày 30/11/2026 |

## Những điểm cần giữ khi viết tiếp

1. Tháng 4/1999 là mốc thấy dấu hiệu bất thường; 29/09/1999 là mốc xác định lỗi đơn vị. Nguồn không cho ngày lập trình lỗi hoặc ngày đầu tiên cụ thể trong tháng 4. Khoảng 152–181 ngày trong báo cáo chỉ nối tháng có tín hiệu với ngày xác định nguyên nhân.
2. Quyết định còn thiếu và việc đề xuất MSOP Project Manager làm owner là lập luận governance của bản phân tích. Không trình bày chúng như một kết luận NASA đã giao trách nhiệm pháp lý cho một cá nhân.
3. Chi phí phát triển MCO là mốc ngân sách 80 triệu USD trong press kit đã trích, không phải mức tổn thất kế toán được xác nhận. Phạm vi 80–85 triệu phụ thuộc giả định số vận hành đã chi; chi phí làm lại 16.000–80.000 USD hoàn toàn là kịch bản giờ công. Giá trị cơ hội và tên lửa phóng chưa được định lượng trong mô hình. Phương cần giữ các giới hạn này khi so chi phí với rủi ro.
4. NASA Phase I Report: trang in trùng trang PDF. Press kit: số ngân sách được trích ở **trang in 6, trang PDF 8**. Không dùng số trang PDF 6 cho dòng này.
5. Ca NASA và bản đồ CaseCo là hai sản phẩm khác nhau. Chức danh Giám đốc Tài chính trong bản đồ là đề xuất, vì hồ sơ CaseCo chưa chỉ định owner. Các quy tắc đối soát đề xuất chưa phải chính sách đang có.
6. Với bảng doanh thu tổng hợp, chưa có căn cứ xác nhận đã khử nhận dạng hoàn toàn. Phân loại vai trò theo Luật 91/2025 cần kiểm tra mức chi tiết và hoạt động thực tế.
7. Một bằng chứng có thể được nhắc lại để giải thích nhưng không tự cộng điểm cho nhiều tiêu chí. Không có số liệu thì nêu giới hạn hoặc ghi rõ giả định.

## Phần Phương thực hiện sau bàn giao

- [x] Đọc nguồn và rà timeline, Phần A, các tham số chi phí.
- [x] Viết đủ ba thẻ kiểm soát trong Phần B, mỗi thẻ đủ bốn tiêu chí; so chi phí với rủi ro và ghi giả định.
- [x] Viết đề xuất của nhóm, bảng việc cần làm và tóm tắt lãnh đạo tối đa ba câu sau cùng.
- [x] Hoàn thành cột bảng chuyến đi và tự kiểm toàn bộ bản đồ theo handout 06.
- [x] Hai thành viên đã thống nhất bản cam kết, gồm lịch tuần và quyền chốt khi bất đồng; xác nhận ngày 30/11/2026.
- [x] Rà rubric và chạy `python -c "import labkit as L; L.check_submission('capstone/SaoBang')"` sau khi điền xong nội dung cả nhóm.

Mục INDIVIDUAL ở TEAM.md: mỗi người tự ghi đóng góp thực tế và điều đã học.

## Kết quả rà chặng 1 (Phương, 30/11/2026)

Đối chiếu lại với bản PDF của [N1] và [N2]:

| Điểm kiểm | Kết quả |
|---|---|
| Ngày phóng 11/12/1998 (tr. 6), mất tín hiệu 09:04:52 UTC ngày 23/09 (tr. 13), sai lệch giữa các nghiệm dẫn đường trong xuân–hè 1999 chỉ được báo không chính thức (tr. 13) | Đúng trang |
| 27/09 hội ý với kỹ sư tàu; 29/09 xác định lbf·s thay N·s, hệ số 4,45 (tr. 14); SM_FORCES và SIS (tr. 16–17) | Đúng trang |
| Tháng 4/1999 bắt đầu dùng tệp đã sửa định dạng; "Almost immediately (within a week)" thấy bất thường (tr. 18) | Đúng trang |
| Dựa vào email thay vì quy trình ISA (tr. 22); khuyến nghị quản lý dự án lập chính sách đưa vấn đề lên và theo tới khi khép lại (tr. 23); SIS không được dùng đúng, kiểm thử đầu cuối dường như chưa làm (tr. 25) | Đúng trang |
| Chi phí MCO 80 triệu phát triển, 5 triệu vận hành, tổng 85 triệu USD | Đúng: [N2] tr. in 6, tr. PDF 8 |
| Số trang của [N1] | **Đã sửa**: bản PDF có 47 trang, không phải 48. Trang in trùng trang PDF. |

Phát hiện thêm dùng cho Phần B: [N1] tr. 22 ghi tàu tự tính và gửi về Δv của mỗi sự kiện AMD, và việc so sớm số này với dữ liệu theo dõi "có thể đã phát hiện" lỗi đơn vị (căn cứ cho thẻ 2). [N1] tr. 23 khuyến nghị lập chức danh Kỹ sư hệ thống nhiệm vụ (người ký thẻ 1).
