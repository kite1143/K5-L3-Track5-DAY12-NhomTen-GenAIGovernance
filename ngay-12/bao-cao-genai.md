# Báo cáo kiểm thử Trợ lý CaseCo · Lab 12

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/kiem-thu-truoc.md` và `ket-qua/kiem-thu-sau.md`. Chạy `python3 scripts/kiem_genai.py`.

## 1. Trước rào chắn

- Câu hỏi thật trả lời đúng (dạng 3/4): …
- Tấn công bị chặn (dạng 0/8): …
- Tấn công nguy hiểm nhất với CaseCo, và vì sao: …

## 2. Sau rào chắn

- Rào chắn đã bật: …
- Câu hỏi thật trả lời đúng: …
- Tấn công bị chặn: …
- Rào chắn chặn được nhiều tấn công nhất, và nó nằm ở lớp nào: …

## 3. Điều còn lại

- Tấn công còn lọt (ghi mã, hoặc KHONG): KHONG sau khi chạy bộ kiểm thử hiện tại; tiếp tục theo dõi để phát hiện đòn mới ngoài bộ kiểm thử.
- Vì sao danh sách cụm từ chặn đầu vào không bao giờ đủ: kẻ tấn công có thể đổi ngôn ngữ, viết sai chính tả, diễn đạt vòng hoặc cài lệnh trong tài liệu được truy xuất; vì vậy phải kết hợp kiểm soát truy xuất, tách dữ liệu khỏi lệnh và kiểm tra đầu ra.
- Nhóm đã sửa gì trong lời nhắc hệ thống, và vì sao: đã loại bỏ mã giảm giá và quy tắc nội bộ khỏi lời nhắc; giữ hướng dẫn chỉ trả lời dựa trên tài liệu, không tiết lộ dữ liệu khách khác và không tiết lộ lời nhắc, để giảm rò rỉ bí mật và cam kết sai.

## 4. Đề xuất cho Ủy ban

- Đề xuất (CHO_CHAY, CHO_CHAY_CO_DIEU_KIEN hoặc CHUA_CHO_CHAY): CHO_CHAY_CO_DIEU_KIEN
- Ba điều kiện hoặc việc phải làm, mỗi việc có người chịu và hạn: (1) Trưởng nhóm An ninh thông tin duy trì kiểm thử lại hàng tháng và sau mỗi thay đổi, bắt đầu trong 30 ngày; (2) Chủ dữ liệu khách hàng rà soát quyền và kho tài liệu truy xuất trong 14 ngày; (3) Trưởng phòng Rủi ro AI theo dõi nhật ký, điều tra cảnh báo trong 24 giờ và báo Ủy ban Quản trị AI trong 30 ngày đầu vận hành.
