## Critical Assumptions

| Mã | Giả định | Quyết định có thể thay đổi |
| --- | --- | --- |
| A1 | Sinh viên gặp khó khăn đủ thường xuyên khi tìm hoặc tuyển đội. | Vấn đề và phân khúc thí điểm. |
| A2 | Kỹ năng, lịch rảnh và mục tiêu rõ ràng giúp sinh viên chủ động liên hệ người chưa quen. | Trường thông tin hồ sơ và bước liên hệ. |
| A3 | Người dùng sẵn sàng chia sẻ thông tin cần thiết để tìm đội. | Quyền hiển thị và mức thông tin cần nhập. |
| A4 | Một cuộc thi có đủ người tuyển và người tìm đội cho pilot. | Cách chọn cuộc thi và cộng đồng thí điểm. |
| A5 | Chat 1–1 trong app giúp làm rõ kỳ vọng trước khi chốt đội. | Giữ chat trong app hoặc dùng công cụ sẵn có. |
| A6 | Mobile cải thiện các tác vụ ngắn như phản hồi và xác nhận. | Trải nghiệm thông báo và lựa chọn nền tảng. |
| A7 | Chat nhóm theo đội giúp phối hợp sau khi lập đội. | Phạm vi chat nhóm. |

## Evidence Plan

**Ưu tiên A2.** Sinh viên dựa vào thông tin nào để quyết định liên hệ một người hoặc đội chưa quen, và điều gì khiến họ tiếp tục hay từ bỏ? Việc đánh giá kỹ năng và mục tiêu xuất hiện trong khảo sát tự thuật. Còn cần quan sát người dùng chọn hồ sơ, chủ động liên hệ và nhận phản hồi.

Kế hoạch là phỏng vấn 8–10 sinh viên từng tìm hoặc tuyển đội gần đây thông qua lớp, CLB hay cộng đồng cuộc thi. Mẫu dự kiến có người từng lập đội thành công, người không chốt được đội và người ưu tiên người quen. Cho người tham gia đối chiếu thẻ hồ sơ và bài tuyển với thông tin về kỹ năng, mục tiêu, lịch rảnh và minh chứng. Với người có nhu cầu thật và đồng ý tham gia, thử giới thiệu thủ công rồi ghi riêng việc đồng ý liên hệ, có trao đổi và xác nhận đội.

- **Ủng hộ A2** khi người dùng viện dẫn thông tin cụ thể để chọn, đồng ý liên hệ người chưa quen và nhận phản hồi.
- **Thách thức A2** khi hồ sơ đáp ứng nhu cầu mà người dùng vẫn chỉ chọn người quen, hoặc thông tin thêm không đổi quyết định.
- **Chưa thể kết luận** khi thiếu ứng viên phù hợp, người tham gia không còn nhu cầu hoặc chỉ có ý định tự thuật.

## User and Market Research

Khảo sát trực tuyến ghi nhận phản hồi từ **08/10 đến 13/10/2026**. Tổng có **23 phản hồi**. 17 phản hồi chuyên sâu gồm 4 đã từng thi, 2 đang tìm cuộc thi hoặc đội và 11 dự định tham gia. 6 phản hồi còn lại chọn không có nhu cầu. Phân tích câu nhiều lựa chọn theo lượt chọn. Nhóm chỉ mời người trong lớp tham gia khảo sát. Số người được mời chưa được ghi lại, nên chưa tính được tỷ lệ phản hồi.

| Phát hiện | Hàm ý cho MVP |
| --- | --- |
| **S1.** 10/17 chọn thông tin bài tuyển mơ hồ, 8/17 chọn thiếu bộ lọc. | Tách trường vai trò, kỹ năng, mục tiêu và trạng thái tuyển. Cho phép lọc theo cuộc thi. |
| **S2.** 9/17 khó đánh giá năng lực, 9/17 gặp lệch mục tiêu. Về chia sẻ hồ sơ, 7/17 sẵn sàng công khai, 6/17 chia sẻ khi có yêu cầu, 4/17 ngại chia sẻ. | Cho xem bằng chứng năng lực và kiểm soát quyền hiển thị. |
| **S3.** 5/17 không chốt được đội trước hạn. 6/17 chốt trong dưới 3 ngày. | Hiển thị rõ đang chờ, phản hồi và đã xác nhận. Người có mạng lưới quen biết có thể chốt nhanh. |
| **S4.** 12/17 chọn trò chuyện/phỏng vấn để đánh giá ứng viên. Mục chat trực tiếp/đánh giá uy tín gộp hai tính năng và có 3/17 lượt chọn. | Thử chat văn bản tối giản và đo xem cuộc trao đổi làm rõ điều gì trước khi chốt đội. |
| **S5.** 13/17 tìm qua người quen. Phản hồi mở nêu lo ngại ít người dùng và lộ thông tin cá nhân. | Thí điểm trong một cộng đồng cuộc thi có người tìm lẫn người tuyển. |

Hai phản hồi trùng phần câu trả lời và một phản hồi chưa nhất quán về kinh nghiệm được giữ trong thống kê. Câu hỏi có cả cuộc thi và dự án học thuật, mẫu mời trong phạm vi lớp có nhiều người mới dự định tham gia. Kết quả định hướng thiết kế và chưa đo hành vi liên hệ trên Multition.

<details>
<summary>Câu hỏi khảo sát trong bảng phản hồi</summary>

- Câu lọc · Trong vòng 6 tháng qua, bạn đã từng hay đang tham gia hoặc có dự định tìm đội để tham gia cuộc thi học thuật/công nghệ nào chưa?
1. Lần gần nhất bạn cần tìm đồng đội cho một cuộc thi hoặc dự án học thuật, bạn đã tìm bằng cách nào? (Chọn tối đa 2 cách phổ biến nhất)
2. Trong lần gần nhất đó, bạn mất khoảng bao lâu để chốt được đội hình mong muốn?
3. Khi tìm đồng đội là người chưa từng quen biết trước đây, khó khăn lớn nhất bạn gặp phải là gì? (Chọn tối đa 2 lựa chọn)
4. Để đánh giá một ứng viên có phù hợp với đội của bạn hay không, bạn tin tưởng vào nguồn thông tin nào nhất? (Chọn tối đa 2)
5. Bạn mất bao nhiêu thời gian trung bình để xác thực xem một người lạ trên mạng có thực sự phù hợp với đội của bạn hay không?
6. Bạn có sẵn sàng công khai liên kết (Link GitHub, Behance, CV tóm tắt) trên một nền tảng tìm đội để người khác đánh giá mức độ phù hợp không?
7. Khi lướt xem các bài viết tìm đồng đội trên Facebook/Group/Các nền tảng mạng xã hội khác hiện nay, điều gì khiến bạn mất thời gian hoặc khó chịu nhất? (Có thể chọn nhiều đáp án)
8. Bạn đánh giá thế nào về mức độ hiệu quả của việc tìm đồng đội thông qua các kênh hiện nay?
9. Hãy chia sẻ một khó khăn hoặc trải nghiệm đáng nhớ nhất (tích cực hoặc tiêu cực) của bạn khi làm việc với một người đồng đội hoàn toàn mới.
10. Nếu có một ứng dụng di động hỗ trợ tìm đồng đội, tính năng nào khiến bạn mong đợi?
11. Điều gì có thể khiến bạn e ngại hoặc chưa muốn sử dụng một ứng dụng di động để tìm đồng đội thi đấu? (Ví dụ: sợ lộ thông tin cá nhân, sợ app ít người dùng, quen dùng Facebook hơn...)

</details>

[Nguồn dữ liệu và hàng câu hỏi](https://docs.google.com/spreadsheets/d/1psu8uWvu9DSsDXeeGCLJ9KWcaDzIQKc1x70J1XTbzUg/edit?gid=897518178&range=C1:N1)

## Existing Solutions and Alternatives

| Phương án | Điều nhóm học được |
| --- | --- |
| Devpost | Ghép đội theo từng hackathon là nhu cầu đã có giải pháp. Multition cần kiểm chứng giá trị bổ sung trong cộng đồng sinh viên mục tiêu. [Hướng dẫn Devpost](https://help.devpost.com/article/65-community-and-forming-teams-during-online-hackathons) |
| Unstop | Danh sách cơ hội và cuộc thi đã được phục vụ. Tập trung vào bước chọn cộng sự sau khi người dùng quan tâm cuộc thi. [Unstop](https://unstop.com/about/amp) |
| lablab.ai | Tạo đội có thể kết hợp cộng đồng chat sẵn có. So sánh chat tích hợp với việc chuyển sang Discord trong cùng tác vụ. [Tài liệu lablab.ai](https://lablab.ai/getting-started-guide) |
| Discord | Forum, tag và hội thoại đã hỗ trợ cộng đồng tổ chức tìm người. Multition cần chứng minh lợi ích từ việc nối hồ sơ và trạng thái tuyển với cuộc thi. [Discord Forum Channels](https://support.discord.com/hc/en-us/articles/6208479917079-Forum-Channels-FAQ) |
| Google Sheets và ghép thủ công | CLB có thể tổng hợp nhu cầu và giới thiệu người với chi phí thấp. Có thể dùng cách này để thử pilot trước khi có app. [Google Sheets](https://workspace.google.com/products/sheets/) |
| Người quen và nhóm mạng xã hội | Có lợi thế niềm tin sẵn có. Khó lọc và bài tuyển thiếu cập nhật là những điểm Multition cần xử lý tốt hơn trong pilot. [Khảo sát](https://docs.google.com/spreadsheets/d/1psu8uWvu9DSsDXeeGCLJ9KWcaDzIQKc1x70J1XTbzUg/edit?gid=897518178) |

Giá trị đề xuất là một quy trình nối cuộc thi, vị trí còn thiếu, tín hiệu năng lực, quyền chia sẻ và trạng thái gia nhập. Lợi ích so với các cách hiện có là giả thuyết cần thử nghiệm.

## Evidence Evaluation and Product Decisions

| Giả định | Quyết định hiện tại | Căn cứ và việc cần kiểm chứng |
| --- | --- | --- |
| A1 | Kiểm chứng thêm | Có người lỡ hạn và người chốt nhanh. Tìm hiểu nhóm gặp khó nhất, ở cuộc thi nào. |
| A2 | Kiểm chứng thêm | Khó đánh giá năng lực và lệch mục tiêu được chọn nhiều. Quan sát việc chọn hồ sơ và liên hệ. |
| A3 | Điều chỉnh | Các mức sẵn sàng chia sẻ khác nhau. Thêm quyền hiển thị CV và portfolio. |
| A4 | Kiểm chứng thêm | Khảo sát chưa xác định được cân đối hai phía. Chọn một cộng đồng cuộc thi cho pilot. |
| A5 | Kiểm chứng thêm | Trò chuyện được coi trọng. Giữ text chat tối giản để thử, đo giá trị so với công cụ quen thuộc. |
| A6 | Kiểm chứng thêm | Chưa đo hành vi theo thiết bị. Thử thao tác nhận lời mời, phản hồi, xác nhận trên mobile. |
| A7 | Kiểm chứng thêm | Chưa có quan sát đội dùng chat sau khi lập nhóm. Kiểm tra quyền truy cập và khả năng phối hợp. |

**Quyết định MVP.** Ưu tiên hồ sơ có bằng chứng, bài tuyển có cấu trúc và trạng thái xác nhận rõ. Thu gọn phạm vi về ghép đội thủ công và chat văn bản để nhóm thử được trọn luồng trong học kỳ.
