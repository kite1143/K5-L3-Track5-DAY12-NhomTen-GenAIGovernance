# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình đã đăng trên website, không chứa dữ liệu cá nhân hay nội bộ |
| S2 | MAT | KHONG | Mã nguồn thuật toán là bí mật kinh doanh; CC1 chỉ được duyệt tới CONG_KHAI, nhà cung cấp có thể dùng để huấn luyện |
| S3 | HAN_CHE | CO_DIEU_KIEN | CC2 chỉ được duyệt tới NOI_BO; chỉ dùng sau khi đã xóa họ tên, số điện thoại và mọi thông tin nhận dạng khách |
| S4 | NOI_BO | DUOC | Ghi chú không có dữ liệu cá nhân; CC2 có hợp đồng và được duyệt tới NOI_BO |
| S5 | MAT | DUOC | Doanh thu chưa công bố thuộc lớp mật; CC3 chạy trên hạ tầng CaseCo, có phân quyền và được duyệt tới MAT |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp vượt mức MAT mà CC3 được duyệt |

- Quy tắc của nhóm cho chatbot công cộng: chỉ được nhập dữ liệu lớp CONG_KHAI đã đăng công khai; không dán, không tải lên bất kỳ dữ liệu NOI_BO, MAT hoặc HAN_CHE nào.
