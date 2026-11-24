## Mục tiêu

Kiểm tra người dùng có tìm được thông tin cần thiết để chọn đội, hiểu trạng thái ứng tuyển và xử lý được lỗi chat hay không. Mời ít nhất **3 người ngoài nhóm**, ưu tiên sinh viên từng tìm hoặc tuyển đội cho cuộc thi. Có thể mời bạn cùng lớp không thuộc nhóm Cyberware.

## Kết quả kiểm tra hai tác vụ trên prototype

Hai tình huống dưới đây do nhóm ghi nhận khi rà luồng khám phá cuộc thi. Bản sửa đã được kiểm tra lại trên Figma Present ngày 24/11/2026.

### T4 · Lọc và mở cuộc thi từ Home

- **Quan sát.** Bấm chip lĩnh vực hoặc **Xem tất cả** chuyển người dùng sang tab Search. Mở cuộc thi nổi bật từ Home cũng làm tab Search được chọn, khiến người dùng mất ngữ cảnh danh sách đang duyệt.
- **Cải tiến đã thực hiện.** Chip lĩnh vực và **Xem tất cả** cập nhật danh sách ngay trên Home. Khi mở chi tiết cuộc thi từ Home rồi quay lại, tab và bộ lọc đang chọn được giữ.
- **Kết quả kiểm tra lại.** Chọn **Thiết kế**, mở RMIT Accessibility Design rồi quay lại. Tab Home vẫn được chọn và danh sách tiếp tục hiển thị theo bộ lọc Thiết kế. **Xem tất cả** và thẻ RMIT Hackathon nổi bật cũng hoạt động trong ngữ cảnh Home. [Thử luồng Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)

### T5 · Tìm cuộc thi theo lĩnh vực và tên

- **Quan sát.** Danh sách mẫu có hai cuộc thi và thao tác chạm ô tìm kiếm mở thẳng màn hình rỗng. Điều này làm luồng khám phá và lọc theo lĩnh vực khó kiểm tra với các ví dụ đại diện.
- **Cải tiến đã thực hiện.** Mở rộng lên **tám cuộc thi thuộc sáu lĩnh vực**, dùng hình ảnh từ ban tổ chức và thêm bộ lọc lĩnh vực cùng các từ khóa gợi ý. Trang chi tiết của các cuộc thi mới dẫn đến nguồn chính thức.
- **Kết quả kiểm tra lại.** Vào **Search → Cuộc thi**, mở ô tìm kiếm và chọn gợi ý **UOB**. Kết quả hiển thị đúng UOB Investment Challenge thuộc lĩnh vực Tài chính. Từ thẻ kết quả có thể mở trang chi tiết cuộc thi. [Thử luồng Search](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2)

![Đối chiếu trước và sau cho luồng Home, bộ lọc Search và trang chi tiết UOB](https://raw.githubusercontent.com/wiki/Multition/multition-docs/images/usability/discovery-iteration.png)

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

Gộp các khó khăn lặp lại theo tác vụ. Chọn ít nhất một vấn đề có ảnh hưởng đến khả năng hoàn thành tác vụ và lưu ảnh hoặc link Figma trước/sau, hành vi đã quan sát và lý do sửa. Có thể thử lại cùng tác vụ để xem thay đổi có giúp người dùng tự hoàn thành hay không. Ghi kết quả của các phiên với người ngoài nhóm trong Wiki và tóm tắt điều chỉnh dựa trên phản hồi trong case study.

[Kế hoạch thiết kế BTL 2](https://github.com/Multition/multition-docs/wiki/Assignment-2) · [Issue theo dõi](https://github.com/Multition/multition-docs/issues/4)
