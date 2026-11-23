## User Stories

| ID | User story | Cơ sở |
| --- | --- | --- |
| US01 | As a student, I want to view available competitions, so that I can choose a context for finding a team. | A1 |
| US02 | As a team seeker, I want to describe my skills and role, so that recruiters can assess my fit. | S1, S2 |
| US03 | As a user, I want to control who can view my CV/portfolio, so that I can protect my personal information. | S2, A3 |
| US04 | As a recruiter, I want to describe an open role and its requirements, so that candidates can judge whether they fit. | S1 |
| US05 | As a team seeker, I want to filter by competition and skills, so that I can find relevant opportunities. | S1 |
| US06 | As a team seeker, I want to apply and track my application, so that I know its current status. | S3 |
| US07 | As a recruiter, I want to invite or approve candidates, so that I can confirm suitable team members. | S3 |
| US08 | As a recruiter, I want to close a filled recruitment post, so that people avoid contacting a team that no longer needs that role. | S1 |
| US09 | As a user, I want to request a conversation from a profile or post, so that I can clarify questions before deciding. | A5 |
| US10 | As a message recipient, I want to accept, ignore or block requests, so that I can control contact from strangers. | A3, A5 |
| US11 | As a conversation participant, I want to view text message history, so that I can review what we agreed on. | A5 |
| US12 | As a team member, I want to use my team's group chat, so that we can coordinate after confirming membership. | A7 |
| US13 | As a user, I want notifications about invitations and responses, so that I do not miss a team decision. | A6 |

## Critical User Flows

### Flow 1 — Người tìm đội ứng tuyển

```mermaid
flowchart TD
  A["Chọn cuộc thi và mở danh sách đội"] --> B["Lọc theo vai trò hoặc kỹ năng"]
  B --> C{"Có đội phù hợp?"}
  C -->|Không| C1["Điều chỉnh bộ lọc hoặc quay lại sau"]
  C -->|Có| D["Xem hồ sơ, hỏi thêm qua yêu cầu chat nếu cần"]
  D --> E{"Bài còn tuyển?"}
  E -->|Không| E1["Xem trạng thái đã đóng"]
  E -->|Có| F["Hoàn thiện hồ sơ và gửi ứng tuyển"]
  F --> G{"Kết quả xét?"}
  G -->|Đang chờ| G1["Theo dõi hoặc rút ứng tuyển"]
  G -->|Từ chối| G2["Xem kết quả và tìm đội khác"]
  G -->|Chấp nhận| H["Hai bên xác nhận và mở quyền chat nhóm"]
```

Ứng viên theo dõi trạng thái của đúng đội và vị trí đã chọn. Ứng viên có thể nộp hồ sơ khi đủ điều kiện dù yêu cầu trò chuyện còn đang chờ.

### Flow 2 — Đội trưởng tuyển thành viên

```mermaid
flowchart TD
  A["Chọn cuộc thi, tạo đội và bài tuyển"] --> B["Nêu vai trò, kỹ năng, mục tiêu và lịch"]
  B --> C["Xem ứng viên theo quyền xem hồ sơ"]
  C --> D{"Cần hỏi thêm?"}
  D -->|Có| D1["Gửi yêu cầu chat và chờ đồng ý"]
  D1 -->|Tiếp tục tuyển| E["Gửi lời mời hoặc duyệt ứng tuyển"]
  D -->|Không| E
  E --> F{"Hai bên xác nhận?"}
  F -->|Từ chối hoặc quá hạn| F1["Tiếp tục tìm ứng viên"]
  F -->|Có| G["Cập nhật thành viên và quyền chat nhóm"]
  G --> H{"Đã đủ người?"}
  H -->|Chưa| H1["Tiếp tục tuyển vị trí còn thiếu"]
  H -->|Đủ| I["Đóng vị trí tuyển"]
```

Trạng thái tuyển được cập nhật theo số vị trí còn mở. Yêu cầu chat có thể được bỏ qua hoặc chặn. Xác nhận đội là một bước riêng.

### Flow 3 — Trao đổi trong nhóm của đội

```mermaid
flowchart TD
  A["Mở chat từ trang đội hoặc thông báo"] --> B{"Còn là thành viên?"}
  B -->|Không| B1["Hiển thị không còn quyền truy cập"]
  B -->|Có| C["Xem lịch sử và soạn tin văn bản"]
  C --> D{"Gửi thành công?"}
  D -->|Không| D1["Hiện tin chưa gửi và cho thử lại"]
  D1 --> C
  D -->|Có| E["Lưu tin trong hội thoại"]
  E --> F{"Đã rời hoặc bị loại khỏi đội?"}
  F -->|Có| G["Thu hồi quyền xem và gửi"]
  F -->|Không| H["Tiếp tục trao đổi hoặc tắt thông báo"]
```

Chỉ thành viên đã xác nhận có thể xem và gửi tin. Mở từ thông báo cũ vẫn kiểm tra quyền. Tin đã gửi vẫn nằm trong lịch sử chung khi người dùng rời đội.

[Truy vết đến issue triển khai](https://github.com/Multition/multition-docs/wiki/Project-Plan#traceability)
