## Product Design, Prototyping, and Validation

Multition giúp sinh viên tìm đồng đội cho cuộc thi bằng bài tuyển có cấu trúc, hồ sơ có bằng chứng và quy trình xác nhận hai phía.

[Figma đã nộp](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-4) · [Behance](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study) · [Landing page](https://multition-web.vercel.app/) · [GitHub Project](https://github.com/orgs/Multition/projects/3)

Trang này lưu quyết định thiết kế của BTL 2. Prototype công khai tiếp tục được cập nhật theo [phạm vi BTL 3](https://github.com/Multition/multition-docs/blob/main/architecture/assignment-3.md).

## Đối chiếu với BTL 1

| Quyết định BTL 1 | Thiết kế BTL 2 | Lý do |
| --- | --- | --- |
| Thí điểm với sinh viên đại học cần tìm hoặc tuyển đồng đội | Tách kịch bản người ứng tuyển và trưởng đội. Landing page giới thiệu phạm vi sản phẩm cho cả học sinh và sinh viên. | Hai vai có mục tiêu và quyền thao tác khác nhau. Sinh viên đại học vẫn là nhóm ưu tiên cho pilot. |
| Bài tuyển và hồ sơ giúp đánh giá độ phù hợp | Đặt vai trò, kỹ năng, lịch rảnh và mục tiêu ở phần đọc nhanh. Thêm đường xem minh chứng, cài đặt quyền riêng tư và phương án khi lọc không ra kết quả. | S1 và S2 cho thấy khó tìm thông tin có cấu trúc và mức sẵn lòng chia sẻ hồ sơ khác nhau. |
| Xác nhận thành viên là kết quả chính | Mô phỏng gửi hồ sơ, đang chờ, rút hồ sơ và xử lý lời mời. Trưởng đội xem ứng viên, xác nhận người cuối cùng và đóng tuyển. | Trạng thái rõ giúp người tìm đội theo dõi phản hồi trước hạn và hiểu khi nào đã vào đội. |
| Chat văn bản để hỏi trước khi chốt và trao đổi sau khi vào đội | Tách yêu cầu chat 1–1 khỏi quyền vào chat nhóm. Mô phỏng giữ tin bị lỗi để thử lại, đồng thời xử lý mở thông báo cũ sau khi rời đội. | A5 và A7 cần kiểm chứng. Thử đủ nhánh có tác động đến việc trao đổi và quyền truy cập. |

[Tài liệu BTL 1](https://github.com/Multition/multition-docs/wiki/Home) · [Kết quả khảo sát discovery](https://github.com/Multition/multition-docs/wiki/Research-and-Decisions#user-and-market-research) · [Phạm vi MVP](https://github.com/Multition/multition-docs/wiki/MVP-and-Canvas#mvp-scope)

## Điểm bắt đầu và phạm vi prototype

- [Đăng nhập Google và tạo hồ sơ](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-487&starting-point-node-id=41755%3A487)
- [Tìm và ứng tuyển vào Nova](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)
- [Duyệt ứng viên và xác nhận thành viên Orbit](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172&starting-point-node-id=41755%3A3172)
- [Yêu cầu trò chuyện và chat nhóm](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2426&starting-point-node-id=41756%3A2426)

| Story BTL 1 | Màn hình và trạng thái trong Figma |
| --- | --- |
| US01, US05 · Khám phá cuộc thi | [Trang chủ](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2), [tìm cuộc thi](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1263) và [tìm đội đang tuyển](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-1023). |
| US02, US03 · Hồ sơ và quyền chia sẻ | [Chỉnh hồ sơ](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-2255), [thêm bằng chứng](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41758-3219) và [quyền riêng tư](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-2487). |
| US04, US08 · Đăng và đóng tuyển | [Đăng bài](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-2601), [quản lý đội](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172) và [đã đóng tuyển](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41762-3846). |
| US06, US07 · Ứng tuyển và xác nhận thành viên | [Hồ sơ đang chờ](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2030), [duyệt ứng viên](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3421) và [xác nhận thành viên](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2330). |
| US09–US11 · Chat 1–1 | [Yêu cầu trò chuyện](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2636) và [hội thoại văn bản](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2754). |
| US12, US13 · Chat nhóm và thông báo | [Gửi lỗi và thử lại](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41920-4896), [tin đã gửi](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41758-3621), [thông báo cũ](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41921-4937) và [từ chối quyền truy cập](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41921-4979). |

Figma có trang design system riêng với typography Inter, màu nhận diện, quy tắc lề và khoảng cách, icon, component và variants. [Design system](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-3)

## Điều chỉnh sau khi rà prototype

- Luồng gửi và theo dõi ứng tuyển dùng cùng đội Nova. Nút xem đội đưa về đúng trang Nova.
- Chat Nova có kịch bản gửi lỗi. Tin vẫn hiện với trạng thái **Chưa gửi**. **Thử lại** chuyển sang trạng thái đã gửi. Orbit cung cấp một kịch bản gửi thành công.
- Sau khi rời Nova, mở thông báo chat cũ hiện lý do hết quyền truy cập và nút quay về thông báo.
- Vùng chạm **Không đăng nhập được?** rộng 327 × 44 px và dẫn tới màn báo lỗi đăng nhập.

[Issue đối chiếu và kiểm tra prototype](https://github.com/Multition/multition-docs/issues/3)

## Sử dụng AI

Nhóm chọn tham chiếu Figma, nhận diện, nội dung sản phẩm và phạm vi MVP. Trong hoạt động Week 3, nhóm ghi nhận dùng Claude với skill frontend-design để phân tích template và Claude Design để thử điều chỉnh UI. Ở vòng 2, Codex hỗ trợ chỉnh prototype theo phản hồi nhóm tổng hợp, tạo dữ liệu và ảnh minh họa cho các cuộc thi mô phỏng, và kiểm tra các luồng đã sửa trong Figma Present. Nhóm chịu trách nhiệm rà nội dung nộp, giải thích quyết định thiết kế và thu thập bằng chứng từ người dùng.

## Usability testing

Ít nhất ba người ngoài nhóm đã thao tác trên prototype. Từ phản hồi, nhóm giữ việc duyệt và lọc cuộc thi trong đúng ngữ cảnh, làm rõ kết quả lọc ở hai tab **Đội** và **Cuộc thi**, cập nhật màn hình sửa bài tuyển và bổ sung lựa chọn sau khi gửi ứng tuyển. Wiki ghi lại từng thay đổi, ảnh trước/sau của vòng đầu và các luồng đã kiểm tra lại trong Figma Present. [Kết quả usability testing](https://github.com/Multition/multition-docs/wiki/Usability-Testing) · [Issue theo dõi](https://github.com/Multition/multition-docs/issues/4)
