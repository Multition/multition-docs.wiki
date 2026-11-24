## Phạm vi kiểm thử

Ít nhất **3 người ngoài nhóm Cyberware** đã thao tác trên prototype tương tác. Qua các lượt thử, nhóm ghi nhận hai vấn đề trong quá trình khám phá và tìm kiếm cuộc thi.

## Kết quả usability testing và cải tiến

Nhóm đã sửa hai vấn đề dưới đây. Bản sửa được kiểm tra lại trên Figma Present ngày 24/11/2026.

### T4 · Lọc và mở cuộc thi từ Home

- **Quan sát.** Bấm chip lĩnh vực hoặc **Xem tất cả** chuyển người dùng sang tab Search. Mở cuộc thi nổi bật từ Home cũng làm tab Search được chọn, khiến người dùng mất ngữ cảnh danh sách đang duyệt.
- **Cải tiến đã thực hiện.** Chip lĩnh vực và **Xem tất cả** cập nhật danh sách ngay trên Home. Khi mở chi tiết cuộc thi từ Home rồi quay lại, tab và bộ lọc đang chọn được giữ.
- **Kết quả kiểm tra lại.** Chọn **Thiết kế**, mở RMIT Accessibility Design rồi quay lại. Tab Home vẫn được chọn và danh sách tiếp tục hiển thị theo bộ lọc Thiết kế. **Xem tất cả** và thẻ RMIT Hackathon nổi bật cũng hoạt động trong ngữ cảnh Home. [Thử luồng Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)

### T5 · Tìm cuộc thi theo lĩnh vực và tên

- **Quan sát.** Danh sách mẫu có hai cuộc thi và thao tác chạm ô tìm kiếm mở thẳng màn hình rỗng. Điều này làm luồng khám phá và lọc theo lĩnh vực khó kiểm tra với các ví dụ đại diện.
- **Cải tiến đã thực hiện.** Mở rộng lên **tám cuộc thi thuộc sáu lĩnh vực**, dùng hình ảnh từ ban tổ chức và thêm bộ lọc lĩnh vực cùng các từ khóa gợi ý. Trang chi tiết của các cuộc thi mới dẫn đến nguồn chính thức.
- **Kết quả kiểm tra lại.** Vào **Search → Cuộc thi**, mở ô tìm kiếm và chọn gợi ý **UOB**. Kết quả hiển thị đúng UOB Investment Challenge thuộc lĩnh vực Tài chính. Từ thẻ kết quả có thể mở trang chi tiết cuộc thi. [Thử luồng Search](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2)

![Đối chiếu trước và sau cho luồng Home, bộ lọc Search và trang chi tiết UOB](https://raw.githubusercontent.com/wiki/Multition/multition-docs/images/usability/discovery-iteration.png)

## Kịch bản thao tác trên prototype

Các kịch bản dưới đây giúp người đọc thử các luồng chính. T4 và T5 tương ứng với hai phát hiện đã ghi nhận.

| Tác vụ | Kịch bản đưa cho người tham gia | Dấu hiệu hoàn thành |
| --- | --- | --- |
| T1 · Tìm và ứng tuyển | Bạn muốn tìm một vai trò UI/UX trong một đội. Xem thông tin cần để quyết định và gửi ứng tuyển cho đội bạn chọn. | Người dùng tìm thấy vai trò, chỉ ra thông tin ảnh hưởng đến quyết định và nhận diện đúng trạng thái đang chờ trên hồ sơ đã gửi. [Mở luồng tìm đội](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T2 · Duyệt ứng viên | Bạn là trưởng đội Orbit. Xem hồ sơ ứng viên, xác định họ có phù hợp và xác nhận nếu muốn nhận người. | Người dùng tìm được hồ sơ, nêu tín hiệu năng lực hoặc lịch rảnh đã dùng và kiểm tra được trạng thái đội sau quyết định. [Mở luồng tuyển người](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172&starting-point-node-id=41755%3A3172) |
| T3 · Xử lý gián đoạn | Bạn đã vào Nova và cần gửi một cập nhật. Sau đó bạn rời đội và mở một thông báo chat Nova đã nhận trước đó. | Người dùng gửi lại tin sau khi thấy lỗi, nhận ra tin đã gửi, rồi hiểu vì sao nhóm chat bị khóa khi mở thông báo cũ. Điều phối viên mở sẵn [màn chat Nova](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2851) khi bắt đầu tác vụ. |
| T4 · Khám phá từ Home | Bạn muốn xem các cuộc thi Thiết kế. Hãy mở một cuộc thi rồi quay lại danh sách đang xem. | Home hiển thị đúng lĩnh vực và giữ bộ lọc khi quay lại. [Mở Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T5 · Tìm cuộc thi theo tên | Bạn muốn biết UOB Investment Challenge thuộc lĩnh vực nào. Hãy tìm cuộc thi và mở trang chi tiết. | Người tham gia tìm đúng thẻ UOB, xác định lĩnh vực Tài chính và mở đúng chi tiết. [Mở Search → Cuộc thi](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2) |

[Kế hoạch thiết kế BTL 2](https://github.com/Multition/multition-docs/wiki/Assignment-2) · [Issue theo dõi](https://github.com/Multition/multition-docs/issues/4) · [Case study trên Behance](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study)
