# Báo cáo nhóm · Mổ xẻ một sự cố

Timeline và Phần A dưới đây là bản phân tích chặng 1 để bàn giao theo [TEAM.md](../../TEAM.md). Các phần có dấu chờ điền thuộc chặng 2 của Phương; báo cáo cả nhóm chưa sẵn sàng nộp. Nguồn và giả định được ghi riêng để người nhận có thể kiểm tra. Chấm theo [Rubric.md](../../Rubric.md).

- **Nhóm:** SaoBang
- **Thành viên:** Xem [TEAM.md](../../TEAM.md).
- **Ca nhóm chọn:** Mars Climate Orbiter (NASA, 1999).
- **Phạm vi:** ca NASA dùng cho timeline và Phần A; bản đồ vai trò CaseCo được làm trong tệp riêng.

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Nguồn chính: [NASA MIB, Phase I Report, 10/11/1999][N1]. Số trang in và số trang PDF của báo cáo này trùng nhau. Không gán ngày bắt đầu lỗi khi nguồn không cung cấp.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh/nhóm được nguồn nêu) | Nguồn |
|---|---|---|---|
| Trước khi dữ liệu AMD được đưa vào tính quỹ đạo; chưa xác định ngày lập trình lỗi | Phần mềm mặt đất xuất xung lực sai đơn vị so với đặc tả SIS. Nguồn không xác định ngày lỗi được đưa vào mã. | Nhóm phát triển phần mềm mặt đất | [N1], tr. 16–17 |
| 11/12/1998 | MCO được phóng; đây là mốc hành trình, không phải ngày đã xác nhận lỗi bắt đầu. | Dự án MCO | [N1], tr. 6 |
| Tháng 4/1999, không có ngày cụ thể | Sau khi sửa vấn đề định dạng, đội dẫn đường bắt đầu dùng tệp AMD; trong khoảng một tuần đã thấy dữ liệu bất thường và mô hình đánh giá thiếu tác động của các lần điều khiển. Chưa xác định được lỗi đơn vị. | Đội dẫn đường vận hành | [N1], tr. 17–18 |
| Mùa xuân và mùa hè 1999 | Các nghiệm dẫn đường cho kết quả khác nhau; sai lệch được báo không chính thức và chưa được giải quyết. | Đội dẫn đường vận hành | [N1], tr. 13 |
| 15/09/1999 và tuần kế tiếp | Thực hiện TCM-4; sau đó các ước tính độ cao cận điểm tiếp tục thay đổi. | Đội vận hành và dẫn đường | [N1], tr. 13 |
| 23/09/1999, 09:04:52 UTC | Mất tín hiệu sớm hơn dự kiến; không thu lại được tín hiệu sau khi tàu đi khuất sau sao Hỏa. Đây là phát hiện hậu quả, không phải ngày tìm ra lỗi đơn vị. | Đội điều khiển và dẫn đường | [N1], tr. 13 |
| Đến 25/09/1999 | Các nỗ lực tìm lại tín hiệu vẫn không thành công. Không có bằng chứng tàu đã được khôi phục. | Đội vận hành | [N1], tr. 13 |
| 27/09/1999 | Đội dẫn đường trao đổi với kỹ sư tàu về vấn đề mô hình hóa thay đổi vận tốc. | Đội dẫn đường và kỹ sư tàu | [N1], tr. 14 |
| 29/09/1999 | Xác định dữ liệu AMD dùng lbf·s thay vì N·s, dẫn tới sai hệ số khoảng 4,45. | Nhóm điều tra kỹ thuật liên quan | [N1], tr. 14 |
| 10/11/1999 | Công bố báo cáo Phase I và khuyến nghị cho MPL. Đây là hoạt động điều tra/khắc phục quy trình, không phải sửa được tàu MCO. | Hội đồng điều tra sự cố | [N1], bìa và tr. 6 |

**Thời gian phát hiện:** chưa tính được khoảng từ lúc lỗi được đưa vào mã tới lúc phát hiện vì thiếu ngày bắt đầu. Từ tín hiệu bất thường trong tháng 4 đến khi xác định lỗi đơn vị ngày 29/09 là **152–181 ngày**, nếu ngày đầu tiên nằm trong 01–30/04; đây là khoảng tính theo lịch, không phải thời gian đo được của một cảnh báo cụ thể. Không đồng nhất việc “đã thấy bất thường” với “đã biết nguyên nhân”.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng và căn cứ |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | MCO bị mất khi tới sao Hỏa ngày 23/09/1999 sau khi dữ liệu xung lực sai đơn vị được dùng trong mô hình dẫn đường, trong khi những bất thường trước đó chưa được giải quyết hiệu quả. | [N1], tr. 6 và 13; phần sau của câu được đối chiếu với tr. 22. |
| 2 | Lỗi gì tồn tại? | Tệp AMD do SM_FORCES trên mặt đất tạo chứa xung lực theo lbf·s; đặc tả SIS yêu cầu N·s nhưng phần mềm dẫn đường đọc dữ liệu như đã đúng hệ mét. Vì vậy tác động của xung lực bị đánh giá thiếu khoảng 4,45 lần. Đây là lỗi giao tiếp dữ liệu/phần mềm; không phải lỗi đổi đơn vị trong phần mềm trên tàu. | [N1], tr. 16–17, mục nguyên nhân gốc và mô tả luồng AMD. |
| 3 | Ai đã thấy, khi nào? | Đội dẫn đường vận hành nhận ra dữ liệu bất thường trong khoảng một tuần sau khi bắt đầu dùng tệp có định dạng sửa xong vào tháng 4/1999. Họ thấy dấu hiệu mô hình hóa sai, chưa biết đó là lỗi đơn vị; nguyên nhân đơn vị chỉ được xác định ngày 29/09. Nguồn không cho ngày phát hiện đầu tiên cụ thể trong tháng 4. | [N1], tr. 18, đoạn bắt đầu “Almost immediately”; ngày xác định lỗi ở tr. 14. |
| 4 | Quyết định nào đã không được ra? | Theo phân tích governance, còn thiếu việc chính thức đưa bất thường AMD vào quy trình ISA, giao trách nhiệm điều tra và quyết định có chấp nhận tiếp tục dùng dữ liệu đó cho dẫn đường hay không dựa trên kết quả xác minh. Chuỗi đứt ở bước chuyển từ “có người thấy” sang “quyết định được xử lý và khép lại chính thức”. Đây là kết luận phân tích; không khẳng định rằng toàn dự án không từng đưa ra quyết định nào. | [N1], tr. 22: khi dữ liệu mâu thuẫn, nhóm dựa vào email thay vì quy trình ISA và hệ thống theo dõi vấn đề. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Đề xuất **owner: Quản lý dự án vận hành Mars Surveyor (MSOP Project Manager)** giữ quyền chốt việc chấp nhận rủi ro sử dụng dữ liệu dẫn đường và yêu cầu xử lý bất thường. Một kỹ sư có thể điều tra hoặc sửa mã nhưng không tự thay thế quyền quyết định rủi ro ở cấp dự án. Đây là phân công trách nhiệm đề xuất cho quyết định ở câu 4, không phải kết luận quy trách nhiệm cá nhân của NASA. | Suy luận từ [N1], tr. 23: quản lý dự án phải thiết lập chính sách nâng cấp vấn đề tới cấp có thẩm quyền và theo tới khi khép lại. Vai trò owner được dùng theo khái niệm của bài học. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Gần nhất với **kiểu 2: chính sách không ai thực thi**: đặc tả đã có nhưng việc kiểm chứng đầu cuối và kiểm soát giao tiếp chưa đủ chặt. Dấu hiệu có thể kiểm tra trước là số giao tiếp phần mềm mặt đất quan trọng chưa có bằng chứng kiểm thử đầu cuối/chấp nhận theo SIS. Báo cáo chưa cung cấp con số đếm, nên không bịa một tỷ lệ. | [N1], tr. 25: SIS chưa được dùng đúng trong phát triển/kiểm thử; kiểm thử đầu cuối dường như chưa hoàn tất và kiểm soát giao tiếp chưa hoàn tất hoặc thiếu nghiêm ngặt. Tên kiểu lấy từ mục KIEU trong [lab HTML](../../docs/lab/lab-ngay-1.html). |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | Trực tiếp: mất tàu và khả năng thực hiện nhiệm vụ, dùng ngân sách phát triển công bố làm mốc tham chiếu quy mô vốn. Làm lại: điều tra, tái tính, kiểm thử và sửa quy trình; chỉ ước tính bằng kịch bản giả định tách riêng. Cơ hội: mất hoặc trì hoãn kết quả khoa học và chức năng chuyển tiếp dự kiến, chưa đủ căn cứ quy thành tiền. Chi tiết, khoảng và giới hạn ở bảng dưới. | [N2], tr. in 6/PDF 8 cho ngân sách; [N1], tr. 6 cho mục tiêu nhiệm vụ và tr. 14 cho việc điều tra lại. Các tham số giờ công bên dưới là giả định của bài phân tích. |

### Chi tiết câu 7: phạm vi chi phí và giả định

Đơn vị tiền là USD theo giá công bố thời kỳ đó; không quy đổi sang VND hoặc giá hiện tại.

| Loại | Khoản được xét | Số liệu hoặc khoảng | Nguồn, giả định và giới hạn |
|---|---|---|---|
| Trực tiếp | Mất tàu, không thực hiện được nhiệm vụ dự kiến | **80 triệu USD** là ngân sách phát triển MCO được NASA/JPL công bố, dùng làm mốc tham chiếu đầu tư vào tàu. | [N2], tr. in 6/PDF 8. Đây không phải báo cáo xác nhận mức tổn thất kế toán hoặc giá trị thu hồi bằng 0. Không cộng chi phí phát triển MPL. |
| Trực tiếp: phân tích độ nhạy | Nếu tính thêm một phần chi phí vận hành đã chi trước khi mất tàu | Mốc chi phí nhiệm vụ được xét **80–85 triệu USD**, với khoản vận hành đã chi giả định trong khoảng 0–5 triệu USD. | [N2] nêu ngân sách vận hành 5 triệu và tổng 85 triệu, chưa gồm tên lửa phóng. Khoảng này là kịch bản về phạm vi chi phí, không phải khoảng thiệt hại do NASA công bố; chưa có số thực chi. |
| Làm lại | Nhân lực bổ sung sau sự cố để truy lỗi, tái tính và kiểm chứng | **16.000–80.000 USD** = 4–8 người × 40–80 giờ/người × 100–125 USD/giờ. | Toàn bộ số người, giờ và đơn giá là **giả định minh họa**, không phải dữ liệu lương hay giờ công NASA. Chỉ tính phần việc tăng thêm sau sự cố và không trùng ngân sách vận hành đã cộng ở dòng trên. Không đại diện toàn bộ hoạt động điều tra thực tế. |
| Cơ hội bị lỡ | Kết quả quan trắc khí hậu và khả năng chuyển tiếp dữ liệu không đạt như kế hoạch MCO | **Chưa định lượng bằng tiền**, không mặc định bằng 0. | [N1], tr. 6 mô tả hai mục tiêu nhiệm vụ. Chưa có định giá lợi ích, phương án thay thế hoặc mức chậm có thể quy tiền. Không quy toàn bộ hậu quả của MPL cho việc mất MCO. |

Trong mô hình minh họa đã chọn, phần chi phí đầu tư/vận hành được xét cộng chi phí làm lại là **80,016–85,080 triệu USD**. Tổng này chưa bao gồm tên lửa phóng, giá trị cơ hội chưa định lượng và các khoản thực tế chưa có nguồn; vì vậy **không gọi đây là tổng thiệt hại lịch sử**. Không dùng số ngân sách của cả cặp MCO/MPL như thiệt hại riêng của MCO. Khi so chi phí với rủi ro ở Phần B, phải nói rõ đang dùng mốc đầu tư làm đại diện cho mức độ nghiêm trọng và kiểm tra độ nhạy của giả định.

### Nguồn cho chặng 1

- **[N1]** NASA, *Mars Climate Orbiter Mishap Investigation Board, Phase I Report*, 10/11/1999, tr. 6, 13–18, 22–25. [Bản PDF chính thức][N1]. Bản dùng để đối chiếu có 48 trang; trang in trùng trang PDF.
- **[N2]** NASA/JPL, *Mars Polar Lander / Deep Space 2 Press Kit*, mục Quick Facts, tr. in 6, trang PDF 8; dòng chi phí riêng cho Mars Climate Orbiter. [Bản PDF chính thức][N2].
- Hồ sơ đầu bài: [Mars Climate Orbiter](../../docs/ho-so-ca/mars-climate-orbiter.md). Khi bản tóm tắt không đủ ngày hoặc chi phí, phân tích trên đối chiếu tài liệu NASA và nêu giới hạn.

Các kết luận về quyết định và người giữ quyết định là lập luận governance dựa trên nguồn, không phải trích nguyên kết luận phân công vai trò của NASA. Một dữ kiện được nhắc lại để giữ mạch trình bày không được tự tính điểm nhiều lần ở các tiêu chí của rubric.

[N1]: https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf
[N2]: https://www.jpl.nasa.gov/news/press_kits/mplds2hq.pdf

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | … |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
