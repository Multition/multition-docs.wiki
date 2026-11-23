## Business Canvas

<table>
  <tr>
    <td><strong>Problem</strong><br>Sinh viên cần chốt đội trước hạn và khó đánh giá kỹ năng, lịch rảnh, mục tiêu của người chưa quen.</td>
    <td><strong>Solution</strong><br>Hồ sơ và bài tuyển có cấu trúc, tìm/lọc, mời hoặc ứng tuyển, xác nhận đội và chat có kiểm soát.</td>
    <td><strong>Value</strong><br>Có căn cứ để chọn đồng đội, trao đổi kỳ vọng và phối hợp sau khi lập đội.</td>
  </tr>
  <tr>
    <td><strong>Customer / User</strong><br>Sinh viên tìm đội và sinh viên tuyển người. Thí điểm trong lớp, CLB hoặc cộng đồng cuộc thi.</td>
    <td><strong>Advantage</strong><br>Nối thông tin cuộc thi, quyền chia sẻ hồ sơ và trạng thái tuyển trong cùng quy trình. Lợi thế cần kiểm chứng.</td>
    <td><strong>Metrics</strong><br>Tỷ lệ xem hồ sơ → liên hệ → phản hồi → xác nhận đội, cùng thời gian chốt đội.</td>
  </tr>
  <tr>
    <td><strong>Channels</strong><br>Lớp, CLB, cộng đồng cuộc thi và giới thiệu giữa người tham gia.</td>
    <td><strong>Costs</strong><br>Phát triển, lưu trữ, chat, thông báo, nghiên cứu và hỗ trợ người dùng.</td>
    <td><strong>Revenue</strong><br>Pilot chưa thương mại hóa. Chỉ xem xét tài trợ hoặc dịch vụ khi có nhu cầu thật.</td>
  </tr>
</table>

Tiếp cận người đang tìm đội qua các cộng đồng có cuộc thi cụ thể. Hồ sơ, bài tuyển và chat văn bản giúp thử giá trị với chi phí vừa sức. Đo hành vi ghép đội trước khi xem xét doanh thu.

## MVP Scope

**Core value path** · Cuộc thi → bài tuyển/hồ sơ → liên hệ hoặc ứng tuyển → phản hồi → xác nhận thành viên → chat nhóm.

- Đăng nhập ở mức đủ quản lý danh tính và quyền.
- Danh sách cuộc thi kèm nguồn, hạn đăng ký khi có dữ liệu đáng tin.
- Hồ sơ vai trò, kỹ năng, mục tiêu, lịch rảnh và minh chứng có quyền hiển thị.
- Tạo, cập nhật, tìm và lọc đội, thành viên và bài tuyển theo cuộc thi.
- Ứng tuyển, lời mời, chấp nhận hoặc từ chối và cập nhật thành viên.
- Chat 1–1 văn bản theo yêu cầu trò chuyện. Người nhận có thể chấp nhận, bỏ qua hoặc chặn.
- Chat nhóm văn bản cho thành viên đã xác nhận, kiểm tra lại quyền khi mở từ thông báo cũ.
- Thông báo cơ bản và tùy chọn tắt thông báo hội thoại.

Chat giữ lịch sử và có trạng thái thử lại khi gửi lỗi. Cần kiểm thử quyền hồ sơ và quyền nhóm. Rủi ro chính là người dùng chưa đủ tin để liên hệ người lạ, khó gom đủ hai phía và chi phí triển khai chat/phân quyền.

## Impact–Effort Matrix

| | Effort thấp–vừa | Effort cao |
| --- | --- | --- |
| **Impact cao dự kiến** | Hồ sơ, bài tuyển có cấu trúc, quyền chia sẻ cơ bản, danh sách cuộc thi và bộ lọc. | Ứng tuyển, lời mời, xác nhận thành viên. Chat 1–1 và chat nhóm có lịch sử, thông báo và kiểm tra quyền. |
| **Impact thấp hoặc chưa rõ** | Tùy biến hiển thị, trang thông tin phụ. | Agent, AI matching, RAG, marketplace, gọi video và quản lý dự án chuyên sâu. |

S1 và S2 ưu tiên chất lượng hồ sơ, bài tuyển và lọc. Xác nhận thành viên hoàn tất giá trị ghép đội. Chat giữ ở mức text để thử A5 và A7. Phạm vi ngoài MVP gồm agent, AI matching, RAG, marketplace khóa học, quảng cáo, thanh toán, gamification, gọi video và quản lý dự án chuyên sâu.
