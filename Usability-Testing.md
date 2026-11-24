## Mục tiêu

Kiểm tra người dùng có tìm được thông tin cần thiết để chọn đội, hiểu trạng thái ứng tuyển và xử lý được lỗi chat hay không. Mời ít nhất **3 người ngoài nhóm**, ưu tiên sinh viên từng tìm hoặc tuyển đội cho cuộc thi. Có thể mời bạn cùng lớp không thuộc nhóm Cyberware.

## Tác vụ

| Tác vụ | Kịch bản đưa cho người tham gia | Dấu hiệu hoàn thành |
| --- | --- | --- |
| T1 · Tìm và ứng tuyển | Bạn muốn tìm một vai trò UI/UX trong một đội. Xem thông tin cần để quyết định và gửi ứng tuyển cho đội bạn chọn. | Người dùng tìm thấy vai trò, chỉ ra thông tin ảnh hưởng đến quyết định và nhận diện đúng trạng thái đang chờ trên hồ sơ đã gửi. [Mở luồng tìm đội](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T2 · Duyệt ứng viên | Bạn là trưởng đội Orbit. Xem hồ sơ ứng viên, xác định họ có phù hợp và xác nhận nếu muốn nhận người. | Người dùng tìm được hồ sơ, nêu tín hiệu năng lực hoặc lịch rảnh đã dùng và kiểm tra được trạng thái đội sau quyết định. [Mở luồng tuyển người](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172&starting-point-node-id=41755%3A3172) |
| T3 · Xử lý gián đoạn | Bạn đã vào Nova và cần gửi một cập nhật. Sau đó bạn rời đội và mở một thông báo chat Nova đã nhận trước đó. | Người dùng gửi lại tin sau khi thấy lỗi, nhận ra tin đã gửi, rồi hiểu vì sao nhóm chat bị khóa khi mở thông báo cũ. Điều phối viên mở sẵn [màn chat Nova](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2851) khi bắt đầu tác vụ. |
| T4 · Khám phá từ Home | Bạn muốn xem các cuộc thi Thiết kế. Hãy mở một cuộc thi rồi quay lại danh sách đang xem. | Home hiển thị đúng lĩnh vực và giữ bộ lọc khi quay lại. [Mở Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T5 · Tìm cuộc thi theo tên | Bạn muốn biết UOB Investment Challenge thuộc lĩnh vực nào. Hãy tìm cuộc thi và mở trang chi tiết. | Người tham gia tìm đúng thẻ UOB, xác định lĩnh vực Tài chính và mở đúng chi tiết. [Mở Search → Cuộc thi](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2) |

## Cách ghi nhận

Cho người tham gia thao tác trên điện thoại. Đọc kịch bản và quan sát trước khi gợi ý. Ghi lại bước đầu tiên, điểm dừng, thao tác nhầm, cách họ tự xử lý và phản hồi sau tác vụ. Dùng mã như P01, P02 và P03. Chỉ lưu hình ảnh hoặc bản ghi khi có sự đồng ý.

| Mã người tham gia | Tác vụ | Kết quả | Bước gặp khó và hành vi quan sát được | Phản hồi sau tác vụ |
| --- | --- | --- | --- | --- |
| Ghi mã ẩn danh | T1–T5 | Tự hoàn thành, cần trợ giúp hoặc chưa hoàn thành | Ghi màn hình và hành động cụ thể | Tóm tắt đúng ý người tham gia |

## Phân tích và cập nhật

Gộp các khó khăn lặp lại theo tác vụ. Chọn ít nhất một vấn đề có ảnh hưởng đến khả năng hoàn thành tác vụ và lưu ảnh hoặc link Figma trước/sau, hành vi đã quan sát và lý do sửa. Có thể thử lại cùng tác vụ để xem thay đổi có giúp người dùng tự hoàn thành hay không. Sau khi có kết quả, ghi phân tích ở đây và tóm tắt điều chỉnh trong case study.

## Thay đổi từ lần rà prototype ngày 24/11/2026

### Lọc và mở cuộc thi từ Home

- **Trước.** Các chip lĩnh vực và **Xem tất cả** đều dẫn sang Search. Thẻ nổi bật mở chi tiết với Search được chọn, khiến người đang duyệt Home mất ngữ cảnh.
- **Sau.** Các chip và **Xem tất cả** cập nhật danh sách ngay tại Home. Thẻ nổi bật mở chi tiết với Home được chọn và thao tác quay lại giữ bộ lọc.
- **Kiểm tra trên Figma Present.** Chọn **Thiết kế**, mở RMIT Accessibility Design, rồi quay lại. Home vẫn hiển thị đúng lĩnh vực. Lần kiểm tra cũng xác nhận **Xem tất cả** và thao tác mở RMIT Hackathon nổi bật vẫn ở Home. [Thử luồng Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)

### Tìm cuộc thi theo lĩnh vực và tên

- **Trước.** Danh sách mẫu có hai cuộc thi. Chạm ô tìm kiếm trong mục Cuộc thi mở thẳng màn hình không có kết quả.
- **Sau.** Bổ sung sáu cuộc thi có hình ảnh từ ban tổ chức, nâng danh sách mẫu lên **tám cuộc thi thuộc sáu lĩnh vực**. Người dùng có thể lọc theo lĩnh vực hoặc chọn một trong bốn từ khóa gợi ý. Các cuộc thi mới có trang chi tiết dẫn đến nguồn chính thức.
- **Kiểm tra trên Figma Present.** Mở **Search → Cuộc thi**, chạm ô tìm kiếm và chọn **UOB**. Kết quả hiển thị đúng UOB Investment Challenge trong lĩnh vực Tài chính. [Thử luồng Search](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2)

![Đối chiếu trước và sau cho luồng Home, bộ lọc Search và trang chi tiết UOB](https://raw.githubusercontent.com/wiki/Multition/multition-docs/images/usability/discovery-iteration.png)

Hai mục trên ghi nhận thay đổi thiết kế và kiểm tra thao tác trên prototype. Bảng ghi nhận phía trên dành cho quan sát và phản hồi của người tham gia ngoài nhóm.

[Kế hoạch thiết kế BTL 2](https://github.com/Multition/multition-docs/wiki/Assignment-2) · [Issue theo dõi](https://github.com/Multition/multition-docs/issues/4)
