## Project Foundation

Cyberware cộng tác trong [GitHub Organization Multition](https://github.com/Multition). Mobile, API, web, tài liệu và hạ tầng có repo riêng. Repo AI dành cho hướng mở rộng. [GitHub Project](https://github.com/orgs/Multition/projects/3) tập hợp công việc nghiên cứu, thiết kế, triển khai và pilot. Trạng thái, assignee và milestone được cập nhật ngay trên board và issue.

### Milestones

| Mốc | Kết quả bàn giao |
| --- | --- |
| [Discovery & Foundation](https://github.com/Multition/multition-docs/milestone/1) | Wiki, báo cáo và khảo sát truy cập được từ entry point. Quyết định MVP nối được đến issue. |
| [Validation](https://github.com/Multition/multition-docs/milestone/2) | Quan sát chọn hồ sơ và liên hệ, kiểm chứng A2 và các điều kiện của pilot. |
| [Design](https://github.com/Multition/multition-docs/milestone/3) | Prototype bao phủ ba luồng chính và các nhánh cần thiết. |
| Implementation · [Mobile](https://github.com/Multition/multition-mobile/milestone/1) và [API](https://github.com/Multition/multition-api/milestone/1) | Hoàn thiện luồng tìm/tuyển đội đầu cuối, chat văn bản và phân quyền. |
| [Pilot release](https://github.com/Multition/multition-mobile/milestone/2) | Thử với một cộng đồng cuộc thi và ghi nhận liên hệ, phản hồi, xác nhận và thời gian chốt đội. |

### Backlog và phân công

| Công việc | Người phụ trách | Mốc | Căn cứ |
| --- | --- | --- | --- |
| [multition-docs#1](https://github.com/Multition/multition-docs/issues/1) · Công bố Wiki và kết nối GitHub Project từ entry point | [tranbaoanh21](https://github.com/tranbaoanh21) | [Discovery & Foundation](https://github.com/Multition/multition-docs/milestone/1) | §2.12 và §3–4 của BTL 1 · Tài liệu và truy vết |
| [multition-docs#2](https://github.com/Multition/multition-docs/issues/2) · Kiểm chứng tín hiệu hồ sơ ảnh hưởng đến quyết định liên hệ | [quoctrung74](https://github.com/quoctrung74) | [Validation](https://github.com/Multition/multition-docs/milestone/2) | A2, A3, A4, A5 · S2, S4, S5 · US02–US03, US09 · Flow 1–2 |
| [multition-docs#3](https://github.com/Multition/multition-docs/issues/3) · Đối chiếu prototype với ứng tuyển, tuyển người và chat nhóm | [k1mhoangg](https://github.com/k1mhoangg) | [Design](https://github.com/Multition/multition-docs/milestone/3) | US04–US13 · Flow 1–3 |
| [multition-mobile#1](https://github.com/Multition/multition-mobile/issues/1) · Khám phá cuộc thi và lọc đội hoặc thành viên | [quoctrung74](https://github.com/quoctrung74) | [Implementation](https://github.com/Multition/multition-mobile/milestone/1) | A1 · S1 · US01, US05 · Flow 1 |
| [multition-mobile#2](https://github.com/Multition/multition-mobile/issues/2) · Thiết lập hồ sơ năng lực và quyền hiển thị minh chứng | [quoclaptrinh](https://github.com/quoclaptrinh) | [Implementation](https://github.com/Multition/multition-mobile/milestone/1) | S2 · A3 · US02–US03 · Flow 1–2 |
| [multition-mobile#3](https://github.com/Multition/multition-mobile/issues/3) · Đăng bài tuyển và cập nhật trạng thái vị trí | [quoclaptrinh](https://github.com/quoclaptrinh) | [Implementation](https://github.com/Multition/multition-mobile/milestone/1) | S1 · US04, US08 · Flow 1–2 |
| [multition-api#1](https://github.com/Multition/multition-api/issues/1) · Xử lý ứng tuyển, lời mời và xác nhận thành viên | [tranbaoanh21](https://github.com/tranbaoanh21) | [Implementation](https://github.com/Multition/multition-api/milestone/1) | S3 · US06–US07 · Flow 1–2 |
| [multition-api#2](https://github.com/Multition/multition-api/issues/2) · Bắt đầu chat 1–1 bằng yêu cầu trò chuyện | [k1mhoangg](https://github.com/k1mhoangg) | [Implementation](https://github.com/Multition/multition-api/milestone/1) | A3, A5 · S4 · US09–US11 · Flow 1–2 |
| [multition-api#3](https://github.com/Multition/multition-api/issues/3) · Chat nhóm theo quyền thành viên và thông báo sự kiện | [k1mhoangg](https://github.com/k1mhoangg) | [Implementation](https://github.com/Multition/multition-api/milestone/1) | A6, A7 · US12–US13 · Flow 1–3 |
| [multition-mobile#4](https://github.com/Multition/multition-mobile/issues/4) · Kiểm thử và chạy pilot cho luồng lập đội | [tranbaoanh21](https://github.com/tranbaoanh21) | [Pilot release](https://github.com/Multition/multition-mobile/milestone/2) | A2, A4, A5, A7 · US01–US13 · Flow 1–3 |

Phân công trên board là kế hoạch triển khai khởi điểm. Nhóm cập nhật khi nhận việc và khi có PR, prototype hoặc minh chứng được kiểm tra.

## Traceability

| Evidence hoặc giả định | User need | Requirement | Story và tính năng | Luồng | Issue |
| --- | --- | --- | --- | --- | --- |
| S1 · Thông tin mơ hồ, khó lọc | Nhìn thấy đội phù hợp và vị trí còn mở | Trường vai trò, kỹ năng, trạng thái và bộ lọc | US04, US05, US08 · Bài tuyển và lọc | Flow 1, 2 | [multition-mobile#3](https://github.com/Multition/multition-mobile/issues/3), [multition-mobile#1](https://github.com/Multition/multition-mobile/issues/1) |
| S2, A3 · Quyền chia sẻ | Đánh giá đồng đội và giữ riêng tư | Hiển thị bằng chứng theo quyền | US02–US03 · Hồ sơ | Flow 1, 2 | [multition-mobile#2](https://github.com/Multition/multition-mobile/issues/2) |
| A1 · Nhu cầu tìm đội | Chọn cuộc thi liên quan | Danh sách cuộc thi có nguồn | US01 · Khám phá cuộc thi | Flow 1 | [multition-mobile#1](https://github.com/Multition/multition-mobile/issues/1) |
| S3 · Chốt đội trước hạn | Theo dõi phản hồi của đúng đội | Trạng thái ứng tuyển, lời mời và thành viên | US06–US07 · Xác nhận đội | Flow 1, 2 | [multition-api#1](https://github.com/Multition/multition-api/issues/1) |
| A5, S4 · Hỏi trước khi chốt | Trao đổi với người chưa quen có kiểm soát | Gửi yêu cầu, chấp nhận, bỏ qua hoặc chặn | US09–US11 · Chat 1–1 | Flow 1, 2 | [multition-api#2](https://github.com/Multition/multition-api/issues/2) |
| A7 · Phối hợp sau khi lập đội | Trao đổi tiếp trong cùng đội | Chat nhóm theo quyền thành viên | US12 · Chat nhóm | Flow 3 | [multition-api#3](https://github.com/Multition/multition-api/issues/3) |
| A6 · Tác vụ ngắn trên mobile | Biết phản hồi đúng lúc | Thông báo điều hướng đúng sự kiện và cài đặt hội thoại | US13 · Thông báo | Flow 1–3 | [multition-api#3](https://github.com/Multition/multition-api/issues/3) |

Khi bằng chứng làm thay đổi một quyết định, cập nhật cùng lúc story, flow và issue liên quan. [Research and Decisions](https://github.com/Multition/multition-docs/wiki/Research-and-Decisions) · [User Stories and Flows](https://github.com/Multition/multition-docs/wiki/User-Stories-and-Flows)
