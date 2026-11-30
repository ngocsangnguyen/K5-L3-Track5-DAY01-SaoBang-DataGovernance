# Báo cáo nhóm · Mổ xẻ một sự cố

Timeline và Phần A do Sang làm ở chặng 1; Phương rà lại với bản PDF NASA, viết Phần B, đề xuất và tóm tắt lãnh đạo ở chặng 2 (phân công theo [TEAM.md](../../TEAM.md)). Nguồn và giả định được ghi riêng để người đọc có thể kiểm tra. Chấm theo [Rubric.md](../../Rubric.md).

- **Nhóm:** SaoBang
- **Thành viên:** Xem [TEAM.md](../../TEAM.md).
- **Ca nhóm chọn:** Mars Climate Orbiter (NASA, 1999).
- **Phạm vi:** ca NASA dùng cho timeline và Phần A; bản đồ vai trò CaseCo được làm trong tệp riêng.

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận:** Từ tháng 4/1999 đã có người thấy dữ liệu AMD bất thường, nhưng không ai chính thức đưa vấn đề vào quy trình ISA, giao người điều tra và quyết định có được tiếp tục dùng dữ liệu đó cho dẫn đường hay không; vì vậy dữ liệu lbf·s thay cho N·s (lệch khoảng 4,45 lần) vẫn được dùng đến khi tàu mất ngày 23/09/1999.
- **Con số đáng chú ý nhất:** Từ lúc thấy tín hiệu bất thường đến lúc xác định nguyên nhân mất 152–181 ngày; mốc đầu tư gắn với nhiệm vụ bị mất là 80–85 triệu USD (chưa gồm tên lửa phóng và giá trị khoa học), trong khi kiểm soát nhóm đề cử ước tốn 8.250–22.500 USD theo các giả định ở Phần B.
- **Đề nghị:** Quản lý dự án vận hành Mars Surveyor phê duyệt trước 24/11/1999, tức trước khi MPL tới sao Hỏa ngày 03/12/1999, hai kiểm soát: kiểm thử chấp nhận đơn vị tự động ở cửa nạp tệp AMD (thẻ 1) và cổng khóa lệnh điều khiển khi còn phiếu bất thường dẫn đường chưa được ký (thẻ 3).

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
| 4 | Quyết định nào đã không được ra? | **Không ai quyết định có tiếp tục dùng dữ liệu AMD cho dẫn đường hay không sau khi thấy bất thường từ tháng 4/1999, vì bất thường chưa từng được đưa vào quy trình ISA.** Chuỗi đứt ở bước chuyển từ “có người thấy” sang “quyết định chính thức”. | [N1], tr. 22: khi dữ liệu mâu thuẫn, nhóm dựa vào email thay vì quy trình ISA và hệ thống theo dõi vấn đề. |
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

- **[N1]** NASA, *Mars Climate Orbiter Mishap Investigation Board, Phase I Report*, 10/11/1999, tr. 6, 13–18, 22–25. [Bản PDF chính thức][N1]. Bản dùng để đối chiếu có 47 trang PDF; trang in trùng trang PDF (Phương đã đối chiếu lại tr. 6, 13–14, 16–18, 22–25 ngày 30/11/2026).
- **[N2]** NASA/JPL, *Mars Polar Lander / Deep Space 2 Press Kit*, mục Quick Facts, tr. in 6, trang PDF 8; dòng chi phí riêng cho Mars Climate Orbiter; tr. PDF 5 cho ngày MPL dự kiến tới sao Hỏa (03/12/1999). [Bản PDF chính thức][N2].
- Hồ sơ đầu bài: [Mars Climate Orbiter](../../docs/ho-so-ca/mars-climate-orbiter.md). Khi bản tóm tắt không đủ ngày hoặc chi phí, phân tích trên đối chiếu tài liệu NASA và nêu giới hạn.

Các kết luận về quyết định và người giữ quyết định là lập luận governance dựa trên nguồn, không phải trích nguyên kết luận phân công vai trò của NASA. Một dữ kiện được nhắc lại để giữ mạch trình bày không được tự tính điểm nhiều lần ở các tiêu chí của rubric.

[N1]: https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf
[N2]: https://www.jpl.nasa.gov/news/press_kits/mplds2hq.pdf

## Phần B · Thẻ kiểm soát

Ba thẻ chặn ở ba điểm khác nhau trên chuỗi *lỗi tồn tại → có người thấy → quyết định chính thức*: thẻ 1 chặn lỗi ngay tại chỗ bàn giao dữ liệu, thẻ 2 làm lỗi lộ ra khi dữ liệu đã chạy, thẻ 3 buộc bất thường phải đến tay người có quyền quyết định. Chức danh và quy trình dưới đây là **đề xuất của nhóm**, có căn cứ từ khuyến nghị của NASA, không phải kiểm soát MCO từng có.

**Giả định dùng chung cho phần "Đáng làm không"**

- Đơn giá nhân công **100–125 USD/giờ**: dùng lại giả định minh họa ở câu 7, không phải dữ liệu lương NASA.
- Thiệt hại nếu sự cố xảy ra: **80–85 triệu USD**, là mốc đầu tư đã nêu ở câu 7 ([N2], tr. in 6/PDF 8). Đây là đại diện cho mức nghiêm trọng, không phải tổn thất kế toán. Số này chưa gồm tên lửa phóng và giá trị cơ hội, nên rủi ro thật còn lớn hơn.
- Xác suất một lỗi dữ liệu ở giao tiếp dẫn đường quan trọng đi tới lệnh điều khiển mà không bị chặn, nếu không có kiểm soát: **giả định 1–5% mỗi nhiệm vụ**. Rủi ro kỳ vọng khi đó là 0,8–4,25 triệu USD.
- Mức hiệu quả của mỗi thẻ (tỷ lệ sự cố loại này bị chặn) là giả định riêng, ghi trong từng thẻ.

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chặn nạp tệp AMD nếu không qua kiểm thử chấp nhận đơn vị N·s theo SIS. |
| Đặt ở đâu | Bước **bàn giao dữ liệu** giữa phần mềm mặt đất SM_FORCES và phần mềm dẫn đường: cửa nạp tệp AMD, cộng một lần kiểm thử chấp nhận trước lần dùng vận hành đầu tiên. Đây là chỗ hở ở câu 2; [N1] tr. 25 ghi SIS không được dùng đúng khi phát triển và kiểm thử, và kiểm thử đầu cuối dường như chưa được thực hiện. |
| Ngưỡng hoặc điều kiện | Không đạt nếu có **một trong hai**: (a) tệp thiếu trường khai báo đơn vị xung lực hoặc trường này khác "N·s"; (b) ở bộ ca kiểm thử chuẩn có giá trị tham chiếu tính độc lập theo N·s, bất kỳ ca nào lệch quá **±1%**. Lỗi lbf·s tạo ra giá trị nhỏ hơn tham chiếu khoảng 4,45 lần (lệch khoảng 78%), nên chắc chắn bị chặn. Ngưỡng ±1% là giả định để chừa sai số làm tròn. |
| Người ký (một chức danh) | **Kỹ sư hệ thống nhiệm vụ (Mission Systems Engineer)**: ký biên bản chấp nhận kiểm thử và mọi ngoại lệ. Lý do: đây là người giữ định nghĩa giao tiếp giữa tàu và hệ thống mặt đất (vai trò steward của đặc tả SIS). [N1] tr. 23 khuyến nghị lập chức danh này làm cầu nối giữa hệ thống tàu, thiết bị và hệ thống mặt đất. Ngoại lệ cho phép dùng tệp không đạt phải đi qua thẻ 3. |
| Tự động thế nào | Bộ ca kiểm thử chuẩn chạy trong quy trình build mỗi khi SM_FORCES có phiên bản mới. Kiểm tra (a) chạy trên mọi tệp AMD trước khi phần mềm dẫn đường đọc. Tệp không đạt bị đưa vào thư mục cách ly, không được nạp, và hệ thống tự mở phiếu ISA. Không phụ thuộc email hay việc có người nhớ kiểm tra. |
| Bằng chứng để lại | Log mỗi tệp gồm tên tệp, mã băm, thời điểm, kết quả (a), (b) và mức lệch; biên bản chấp nhận kiểm thử có chữ ký số của Kỹ sư hệ thống nhiệm vụ; danh sách tệp bị cách ly kèm mã phiếu ISA. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Chi phí:** xây dựng 80–160 giờ (giả định) × 100–125 USD = 8.000–20.000 USD. Chạy tự động mỗi build (giả định 10–20 lần) và mỗi tệp AMD (giả định 100–300 tệp); chi phí máy coi như bằng 0. Xem xét các lần không đạt: giả định 5–20 lần × 0,5–1 giờ = 250–2.500 USD. **Tổng 8.250–22.500 USD.** **Rủi ro giảm được:** giả định hiệu quả 80–95% × 0,8–4,25 triệu = **0,64–4,04 triệu USD**. Chi phí cao nhất vẫn nhỏ hơn mức giảm thấp nhất khoảng 28 lần. Điểm hòa vốn: thẻ đáng làm khi xác suất sự cố lớn hơn 22.500 / (80 triệu × 80%) ≈ **0,035%**. **Kết luận: đáng làm.** |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Tự mở phiếu ISA khi Δv do tàu tự tính lệch với Δv mô hình hóa từ tệp AMD, hoặc khi các nghiệm dẫn đường độc lập lệch nhau. |
| Đặt ở đâu | Bước **sử dụng dữ liệu để tính quỹ đạo**: sau mỗi sự kiện AMD và sau mỗi lần xác định quỹ đạo. Căn cứ: [N1] tr. 22 ghi tàu thường xuyên tính và gửi về Δv của các sự kiện AMD, và việc so sớm số liệu này với dữ liệu theo dõi "có thể đã phát hiện" lỗi đơn vị. [N1] tr. 13 ghi nghiệm chỉ dùng Doppler liên tục cho quỹ đạo gần hành tinh hơn, nhưng sai lệch không được giải quyết. |
| Ngưỡng hoặc điều kiện | Không đạt nếu có **một trong hai**: (a) tỷ số giữa Δv tàu gửi về và Δv phần mềm dẫn đường dùng từ tệp AMD nằm ngoài **0,9–1,1** ở 2 sự kiện AMD liên tiếp (lỗi đơn vị cho tỷ số khoảng 4,45); (b) độ cao điểm tiếp cận sao Hỏa dự báo giữa nghiệm chỉ dùng Doppler và nghiệm Doppler + range lệch quá **10 km** ở 2 lần xác định quỹ đạo liên tiếp. Cả 0,9–1,1 và 10 km là **giả định**; Trưởng nhóm dẫn đường vận hành hiệu chỉnh lại bằng dữ liệu hành trình. |
| Người ký (một chức danh) | **Trưởng nhóm dẫn đường vận hành (Navigation Team Lead)**: ký phương án xử lý trên phiếu: tạm ngừng dùng mô hình AMD, sửa dữ liệu, hoặc chuyển lên Quản lý dự án. Lý do: đây là người chịu trách nhiệm kỹ thuật cho nghiệm dẫn đường ([N1] tr. 24 nêu trước MOI, dẫn đường MCO do trưởng nhóm dẫn đường và một navigator đảm nhận). Quyền chấp nhận rủi ro ở cấp dự án vẫn thuộc owner ở thẻ 3. |
| Tự động thế nào | Một bước kiểm tra gắn vào quy trình xác định quỹ đạo sẽ tự tính hai chỉ số sau mỗi lần chạy. Khi không đạt, hệ thống **tự tạo phiếu ISA** loại "Dẫn đường", gắn biểu đồ và số liệu, giao cho Trưởng nhóm dẫn đường vận hành. Email chỉ dùng để thông báo, không thay phiếu, vì [N1] tr. 22 cho thấy dựa vào email đã để vấn đề "lọt qua khe hở". |
| Bằng chứng để lại | Log mỗi lần xác định quỹ đạo có hai chỉ số và kết quả đạt/không đạt; phiếu ISA có mã, thời điểm mở, dữ liệu gắn kèm, người ký, phương án và thời điểm đóng. |
| Đáng làm không | **Chi phí:** xây dựng 120–240 giờ (giả định, gồm so Δv và so các nghiệm) × 100–125 USD = 12.000–30.000 USD. Chạy tự động sau mỗi sự kiện AMD và mỗi lần xác định quỹ đạo, chi phí máy coi như bằng 0. Báo động giả: giả định 10–20 lần × 2–4 giờ = 2.000–10.000 USD. **Tổng 14.000–40.000 USD.** **Rủi ro giảm được:** giả định hiệu quả 70–90%, vì phát hiện muộn hơn thẻ 1 và còn phụ thuộc người xử lý phiếu: **0,56–3,83 triệu USD**. Hòa vốn khi xác suất lớn hơn 40.000 / (80 triệu × 70%) ≈ **0,071%**. **Kết luận: đáng làm**, và thẻ này còn bắt được các lỗi mô hình hóa khác ngoài lỗi đơn vị. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Khóa phát hành lệnh điều khiển quan trọng khi còn phiếu bất thường dẫn đường chưa được ký khép lại hoặc ký chấp nhận rủi ro. |
| Đặt ở đâu | Bước **ra quyết định**: trước khi phê duyệt và gửi lệnh TCM hoặc MOI lên tàu. Đây là chỗ chuỗi đứt ở câu 4: có người thấy, nhưng không có quyết định chính thức. |
| Ngưỡng hoặc điều kiện | (a) Còn **từ 1 phiếu ISA** loại "Dẫn đường" mức nghiêm trọng chưa có chữ ký đóng hoặc chữ ký chấp nhận rủi ro thì hệ thống không cho phát hành lệnh TCM/MOI. Mức nghiêm trọng do Trưởng nhóm dẫn đường vận hành gán khi mở phiếu; phiếu do thẻ 1 hoặc thẻ 2 tự mở mặc định là nghiêm trọng và chỉ Quản lý dự án được hạ mức. (b) Phiếu mở **quá 7 ngày** (giả định) mà chưa có phương án được ký thì tự chuyển cấp lên Quản lý dự án. |
| Người ký (một chức danh) | **Quản lý dự án vận hành Mars Surveyor (MSOP Project Manager)**: người duy nhất được mở khóa bằng chữ ký đóng phiếu hoặc chấp nhận rủi ro. Lý do: đây là owner được đề xuất ở câu 5, giữ quyền chấp nhận rủi ro dùng dữ liệu dẫn đường ở cấp dự án. [N1] tr. 23 khuyến nghị quản lý dự án lập chính sách để mọi lo ngại được đưa lên đủ cao và theo tới khi khép lại chính thức. |
| Tự động thế nào | Hệ thống phát hành lệnh truy vấn hệ thống ISA trước mỗi lệnh TCM/MOI và tự khóa nếu điều kiện (a) đúng. Quy tắc (b) chạy hằng ngày và tự chuyển phiếu quá hạn. Việc mở khóa chỉ có hiệu lực khi có chữ ký trong hệ thống, không thể mở bằng một cuộc họp hay email. |
| Bằng chứng để lại | Bản ghi mỗi lần khóa và mở khóa kèm mã lệnh và mã phiếu; chữ ký chấp nhận rủi ro có lý do bằng văn bản; lịch sử chuyển cấp với thời điểm. |
| Đáng làm không | **Chi phí:** cấu hình trên hệ thống ISA và hệ thống phát hành lệnh đã có: 40–80 giờ (giả định) × 100–125 USD = 4.000–10.000 USD. Mỗi lần chạy là một lần Quản lý dự án xem xét: giả định 5–8 lệnh TCM/MOI và 2–6 lần chuyển cấp, mỗi lần 1–2 giờ = 700–3.500 USD. **Tổng 4.700–13.500 USD.** **Rủi ro giảm được:** nếu đứng một mình, hiệu quả giả định chỉ 0–50%, vì thẻ chỉ khóa được khi đã có phiếu, mà ở MCO bất thường chỉ được trao đổi qua email ([N1] tr. 22); mức giảm là 0–2,13 triệu USD. Khi đi cùng thẻ 1 hoặc thẻ 2 thì phiếu được tạo tự động, và thẻ 3 bảo đảm phiếu đó dẫn tới một quyết định. **Kết luận: đáng làm khi kết hợp với thẻ 1 hoặc thẻ 2**; đứng một mình thì rẻ nhưng không chắc chặn được. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do:

Nhóm đề cử **thẻ 1: chặn nạp tệp AMD nếu không qua kiểm thử chấp nhận đơn vị N·s**. Thẻ này tốn ước 8.250–22.500 USD và **tự mình** chặn được sự cố MCO: lỗi lbf·s lệch khoảng 4,45 lần, vượt rất xa ngưỡng ±1%. Thẻ bắt lỗi trước khi dữ liệu sai được dùng lần nào, tức trước tháng 4/1999, nên không cần chờ ai thấy bất thường rồi tự đưa lên. Thẻ 3 có chi phí thấp hơn (4.700–13.500 USD) nhưng chỉ khóa được khi đã có phiếu; ở MCO, vấn đề chỉ nằm trong email, nên thẻ 3 đứng một mình sẽ không có gì để khóa. Thẻ 2 đắt hơn (14.000–40.000 USD) và chỉ phát hiện sau khi dữ liệu sai đã chạy. Vì vậy nhóm làm thẻ 1 trước. Thẻ 3 đi kèm để mọi bất thường mà thẻ 1 hoặc thẻ 2 phát hiện đều dẫn tới một quyết định có chữ ký, đúng với quyết định còn thiếu ở câu 4.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Bổ sung trường khai báo đơn vị vào SIS cho tệp AMD; xây bộ ca kiểm thử chuẩn theo N·s; chạy cho phiên bản SM_FORCES đang dùng và ký biên bản chấp nhận (thẻ 1) | Kỹ sư hệ thống nhiệm vụ | 24/11/1999 | Cao |
| Gắn bước kiểm tra vào cửa nạp tệp AMD, cách ly tệp không đạt và tự mở phiếu ISA (thẻ 1) | Kỹ sư hệ thống nhiệm vụ | 24/11/1999 | Cao |
| Cấu hình khóa lệnh TCM/MOI theo phiếu ISA "Dẫn đường" và quy tắc chuyển cấp sau 7 ngày (thẻ 3) | Quản lý dự án vận hành Mars Surveyor | 24/11/1999 | Cao |
| Xây bước so Δv tàu gửi về với Δv từ tệp AMD và so các nghiệm dẫn đường, tự mở phiếu ISA (thẻ 2) | Trưởng nhóm dẫn đường vận hành | 30/11/1999 | Vừa |
| Hiệu chỉnh ngưỡng 0,9–1,1, 10 km và 7 ngày bằng dữ liệu hành trình; ghi lại tỷ lệ báo động giả | Trưởng nhóm dẫn đường vận hành | 31/03/2000 | Thấp |

Các hạn là đề xuất của nhóm: ba việc ưu tiên cao xong trong hai tuần sau khi báo cáo Phase I công bố (10/11/1999) và trước khi MPL tới sao Hỏa ngày 03/12/1999 ([N2], tr. PDF 5). Việc hiệu chỉnh ngưỡng dành cho các nhiệm vụ sau.
