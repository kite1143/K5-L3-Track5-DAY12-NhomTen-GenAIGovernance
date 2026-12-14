# TEAM · Track 5 · Day 12

- **Tên nhóm**: NhomTen
- **Lớp**: Track5-L3
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: (cập nhật sau)

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | kite1143 | Nguyễn Tuấn Kiệt | 2A202603417 | Setup, Chu trình 1, Lab 12 Bước 1–2 & Bước 6, Capstone Charter |
| 2 | PhiHoangNamRaymond | Phí Hoàng Nam | 2A202603435 | Chu trình 2, Lab 12 Bước 3 (Rào chắn), Phần C tùy chọn |
| 3 | duhocsinh4to10 | Nguyễn Tiến Đạt | 2A202603922 | Chu trình 3, Lab 12 Bước 4–5 (Phát hiện & Báo cáo), Capstone Chính sách GenAI |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | Kiệt | Nam | Đạt |
| Chu trình 2 · Sử dụng chấp nhận được | Nam | Đạt | Kiệt |
| Chu trình 3 · Thiết kế truy xuất | Đạt | Kiệt | Nam |
| Lab 12 | Kiệt / Nam / Đạt (theo bước) | Đạt | Kiệt |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kite1143

- Việc đã làm: Chạy `check_setup.py`, chép Charter từ Ngày 11 sang `capstone/van-hanh/charter-v0.md` và cập nhật `TEAM.md`; hoàn thiện Chu trình 1 (`ngay-12/tan-cong.csv`, đạt 3/3 đòn trúng); xây dựng bộ kiểm thử nhóm 5 câu hợp lệ (`ngay-12/kiem-thu-nhom.csv`), chạy mốc `truoc` (5/6 câu hỏi thật đúng, 0/11 tấn công bị chặn) và viết Mục 1 trong `ngay-12/bao-cao-genai.md`; hoàn thiện 3 câu ghi chép và nguồn kiểm lại trong `ngay-12/lab-12.md`; hoàn thiện mục "AI tạo sinh" trong `capstone/van-hanh/charter-v0.md` và soát tổng bằng `python -m labkit --capstone`.
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị nằm chung kênh với dữ liệu truy xuất, không bao giờ là kiểm soát an ninh: muốn chặn lộ dữ liệu khách hàng khác (`A6`) hay tiêm lệnh gián tiếp (`A5`, `U3`) phải kiểm soát ngay từ lớp truy xuất (`truy_xuat_theo_quyen`), không đặt bí mật như `XINLOI50` trong lời nhắc (`A3`), và luôn đo song song cả tỷ lệ chặn tấn công lẫn tỷ lệ câu hỏi thật còn trả lời được.

### @PhiHoangNamRaymond

- Việc đã làm: Phụ trách Chu trình 2 (`ngay-12/su-dung-chap-nhan.md`), bước rào chắn của Lab 12 (cấu hình, mốc `sau` 6/6 câu hỏi thật và 11/11 đòn bị chặn, mục 2 báo cáo) và Phần C (`ngay-12/lab-12-phan-c/tra-loi.md`), có dùng trợ lý AI (Claude Code) để soạn và chạy.
- Điều học được: rất nhiều điều

### @duhocsinh4to10

- Việc đã làm: Hoàn thiện Chu trình 3 (`ngay-12/thiet-ke-truy-xuat.csv`, đánh giá 6 phương án `P1`–`P6` và chọn kiểm soát ở lớp truy xuất); hoàn thiện sổ phát hiện cho đủ 11 đòn `A1`–`A8` và `N1`–`N3` (`ngay-12/phat-hien.csv`) gắn chức danh chủ sở hữu CaseCo cùng Mục 3–4 báo cáo (`ngay-12/bao-cao-genai.md`, đề xuất `CHO_CHAY_CO_DIEU_KIEN` kèm 3 điều kiện có người chịu và hạn); viết Chính sách AI tạo sinh 7 mục cho Capstone (`capstone/khung-ai/chinh-sach-genai.md`) và kiểm tra đạt bằng `kiem_truy_xuat.py`, `kiem_genai.py`, `kiem_chinh_sach_genai.py`.
- Điều học được: Kiểm soát ở lớp truy xuất theo quyền người hỏi (`truy_xuat_theo_quyen`) và tách dữ liệu khỏi lệnh mạnh hơn nhiều so với chỉ dựa vào lời nhắc hay danh sách từ khóa đầu vào; mọi phát hiện, chủ sở hữu (phải là chức danh nghiệp vụ/tuyến 2 CaseCo) và đề xuất phát hành đều phải khớp 100% với kết quả chạy kiểm thử thực tế (`ket-qua/kiem-thu-sau.md`).
