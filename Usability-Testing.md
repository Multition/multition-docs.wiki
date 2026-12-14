## Phạm vi kiểm thử

Các kết quả dưới đây ghi nhận những phiên bản được kiểm thử trong BTL 2. Prototype hiện tại dùng Home cho cuộc thi nổi bật và Search theo từ khóa. Xem [luồng triển khai BTL 3](https://github.com/Multition/multition-docs/blob/main/architecture/assignment-3.md).

Ít nhất **3 người ngoài nhóm Cyberware** đã thao tác trên prototype tương tác. Phản hồi tập trung vào cách khám phá cuộc thi, lọc đội đang tuyển và tiếp tục sau khi gửi ứng tuyển.

## Kết quả usability testing và cải tiến

Ở vòng đầu, nhóm xử lý hai vấn đề dưới đây và kiểm tra lại trên Figma Present ngày 24/11/2026.

### T4 · Lọc và mở cuộc thi từ Home

- **Quan sát.** Bấm chip lĩnh vực hoặc **Xem tất cả** chuyển người dùng sang tab Search. Mở cuộc thi nổi bật từ Home cũng làm tab Search được chọn, khiến người dùng mất ngữ cảnh danh sách đang duyệt.
- **Cải tiến đã thực hiện.** Chip lĩnh vực và **Xem tất cả** cập nhật danh sách ngay trên Home. Khi mở chi tiết cuộc thi từ Home rồi quay lại, tab và bộ lọc đang chọn được giữ.
- **Kết quả kiểm tra lại.** Chọn **Thiết kế**, mở RMIT Accessibility Design rồi quay lại. Tab Home vẫn được chọn và danh sách tiếp tục hiển thị theo bộ lọc Thiết kế. **Xem tất cả** và thẻ RMIT Hackathon nổi bật cũng hoạt động trong ngữ cảnh Home. [Thử luồng Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)

### T5 · Tìm cuộc thi theo lĩnh vực và tên

- **Quan sát.** Danh sách mẫu có hai cuộc thi và thao tác chạm ô tìm kiếm mở thẳng màn hình rỗng. Điều này làm luồng khám phá và lọc theo lĩnh vực khó kiểm tra với các ví dụ đại diện.
- **Cải tiến đã thực hiện.** Mở rộng lên **tám cuộc thi thuộc sáu lĩnh vực**, dùng hình ảnh từ ban tổ chức và thêm bộ lọc lĩnh vực cùng các từ khóa gợi ý. Trang chi tiết của các cuộc thi mới dẫn đến nguồn chính thức.
- **Kết quả kiểm tra lại.** Vào **Search → Cuộc thi**, mở ô tìm kiếm và chọn gợi ý **UOB**. Kết quả hiển thị đúng UOB Investment Challenge thuộc lĩnh vực Tài chính. Từ thẻ kết quả có thể mở trang chi tiết cuộc thi. [Thử luồng Search](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2)

![Đối chiếu trước và sau cho luồng Home, bộ lọc Search và trang chi tiết UOB](https://raw.githubusercontent.com/wiki/Multition/multition-docs/images/usability/discovery-iteration.png)

## Vòng 2 · Cải tiến luồng tìm kiếm và ứng tuyển

| Phản hồi nhóm tổng hợp | Thay đổi trong prototype |
| --- | --- |
| Trang chủ cần phân biệt cuộc thi nổi bật với bài tuyển đồng đội. Nút nhắn tin ở góc trên khó nhận ra. | Home có hai mục **Cuộc thi nổi bật** và **Các bài tuyển hiện tại**. Nút **Tin nhắn** có nhãn rõ và tab **Cá nhân** dùng biểu tượng hình người. [Trang chủ](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| Luồng tìm thành viên làm Search khó hiểu. Khi đang xem một cuộc thi, người dùng muốn tiếp tục trong ngữ cảnh cuộc thi đó. | Search có hai tab **Đội** và **Cuộc thi**. Áp dụng bộ lọc giữ người dùng ở tab tương ứng. Từ chi tiết cuộc thi, thao tác xem đội đang tuyển cuộn tới bài tuyển trên cùng màn hình. [Tìm cuộc thi](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2) |
| Người dùng cần thấy điều kiện đã áp dụng và hiểu vì sao danh sách thay đổi. | Kết quả hiển thị điều kiện lọc. Tab **Đội** cập nhật số kết quả. Bổ sung 3 cuộc thi và 4 đội mô phỏng với lĩnh vực, hình thức, khu vực và vai trò khác nhau, nâng tổng số lên **11 cuộc thi và 6 đội**. Khi danh sách trống, người dùng có thể **Đặt lại bộ lọc**. [Tìm đội](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1023&starting-point-node-id=41754%3A2) |
| Nút **Đăng bài** ở màn hình sửa bài tuyển dễ gây nhầm với thao tác tạo bài mới. | Màn hình sửa dùng nút **Cập nhật bài đăng**. Sau khi cập nhật, người dùng quay về quản lý đội Orbit. [Sửa bài tuyển](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=42066-5623) |
| Người ứng tuyển muốn kiểm tra thông tin chính thức của cuộc thi và biết có thể làm gì sau khi gửi. | Luồng Nova cho phép mở thông tin chính thức về RMIT Hackathon rồi quay lại form. Hộp thoại gửi thành công có hai lựa chọn **Về Trang chủ** và **Xem ứng tuyển của tôi**. [Luồng ứng tuyển Nova](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1830&starting-point-node-id=41754%3A2) |

### Kiểm tra lại trên Figma Present

- **Lọc đội.** Từ 6 đội, chọn **Trực tiếp** và **TP.HCM** còn 1 kết quả là **Terra**. Chọn thêm **UI/UX Designer** hiện 0 kết quả và trạng thái trống. **Đặt lại bộ lọc** khôi phục đủ 6 đội.
- **Lọc cuộc thi.** Chọn **Marketing** và **Online**, mở chi tiết **Brand Strategy Cup**, rồi quay lại danh sách đang lọc.
- **Ứng tuyển.** Trong luồng Nova, mở trang thông tin RMIT Hackathon, quay lại form, gửi ứng tuyển và mở **Ứng tuyển của tôi** từ hộp thoại xác nhận.

Xử lý lỗi tải dữ liệu, tải lại và thử lại trong luồng tìm kiếm sẽ được hoàn thiện ở giai đoạn phát triển ứng dụng.

## Kịch bản thao tác trên prototype

Các kịch bản dưới đây giúp người đọc thử các luồng chính. T4 và T5 tương ứng với hai phát hiện ở vòng đầu.

| Tác vụ | Kịch bản đưa cho người tham gia | Dấu hiệu hoàn thành |
| --- | --- | --- |
| T1 · Tìm và ứng tuyển | Bạn muốn tìm một vai trò UI/UX trong một đội. Xem thông tin cần để quyết định và gửi ứng tuyển cho đội bạn chọn. | Người dùng tìm thấy vai trò, chỉ ra thông tin ảnh hưởng đến quyết định và nhận diện đúng trạng thái đang chờ trên hồ sơ đã gửi. [Mở luồng tìm đội](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T2 · Duyệt ứng viên | Bạn là trưởng đội Orbit. Xem hồ sơ ứng viên, xác định họ có phù hợp và xác nhận nếu muốn nhận người. | Người dùng tìm được hồ sơ, nêu tín hiệu năng lực hoặc lịch rảnh đã dùng và kiểm tra được trạng thái đội sau quyết định. [Mở luồng tuyển người](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172&starting-point-node-id=41755%3A3172) |
| T3 · Xử lý gián đoạn | Bạn đã vào Nova và cần gửi một cập nhật. Sau đó bạn rời đội và mở một thông báo chat Nova đã nhận trước đó. | Người dùng gửi lại tin sau khi thấy lỗi, nhận ra tin đã gửi, rồi hiểu vì sao nhóm chat bị khóa khi mở thông báo cũ. Điều phối viên mở sẵn [màn chat Nova](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2851) khi bắt đầu tác vụ. |
| T4 · Khám phá từ Home | Bạn muốn xem các cuộc thi Thiết kế. Hãy mở một cuộc thi rồi quay lại danh sách đang xem. | Home hiển thị đúng lĩnh vực và giữ bộ lọc khi quay lại. [Mở Home](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) |
| T5 · Tìm cuộc thi theo tên | Bạn muốn biết UOB Investment Challenge thuộc lĩnh vực nào. Hãy tìm cuộc thi và mở trang chi tiết. | Người tham gia tìm đúng thẻ UOB, xác định lĩnh vực Tài chính và mở đúng chi tiết. [Mở Search → Cuộc thi](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263&starting-point-node-id=41754%3A2) |

[Kế hoạch thiết kế BTL 2](https://github.com/Multition/multition-docs/wiki/Assignment-2) · [Issue theo dõi](https://github.com/Multition/multition-docs/issues/4) · [Case study trên Behance](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study)
