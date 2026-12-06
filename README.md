# AGENTS.md — Quy tắc vận hành cho AI agent
Viết lại luật chơi
Bộ quy tắc giúp AI agent làm việc **an toàn, trung thực, có kiểm chứng** trong dự án của bạn.

## Có gì

- **12 mục quy tắc + Definition of Done**, bao phủ: tính trung thực, tự chủ, môi trường, liên tục ngữ cảnh, phân loại nhiệm vụ, phạm vi, phê duyệt, quy trình, xử lý lỗi/rollback, đa agent, bảo mật chuỗi cung ứng, git & báo cáo.
- **Nhãn trạng thái chuẩn**: `PASSED` · `FAILED` (kể cả `FAILED (flaky)`) · `NOT RUN` · `BLOCKED` · `NOT VERIFIED` · `WAIVED BY HUMAN`.
- **Phân loại nhiệm vụ** Small / Standard / Complex, mỗi mức có độ kiểm tra tương ứng.
- **Danh sách hành động cần con người phê duyệt** (xóa dữ liệu, force-push, publish, tạo chi phí, đổi quy tắc…).
- **Quy trình 6 bước**: Frame → Inspect → Reproduce/Specify → Change → Verify → Review & Report.
- **Quy tắc bảo mật**: không lộ secret, không log dữ liệu cá nhân, kiểm tra dependency (license, advisory, typosquatting), validate input tại trust boundary.

## Giúp gì

- **An toàn**: chặn hành động nguy hiểm (xóa dữ liệu, đổi hạ tầng, publish…) khi chưa có phê duyệt rõ ràng của con người.
- **Trung thực**: mọi tuyên bố phải kèm bằng chứng (lệnh, exit code, output đã redact); không bịa kết quả, không "hardcode success".
- **Kiểm chứng được**: mỗi nhiệm vụ có tiêu chí hoàn thành và mức kiểm tra theo tier; thiếu test thì phải ghi `NOT VERIFIED`.
- **Khôi phục được**: ghi điểm rollback trước thay đổi rủi ro; không sửa production bằng tay; thay đổi `IRREVERSIBLE` cần phê duyệt.
- **Nhất quán khi xung đột**: thứ tự ưu tiên rõ ràng — an toàn & dữ liệu > phê duyệt mục 7 > yêu cầu người dùng > `AGENTS.md` lồng > file này > hiệu quả.

## Cách dùng

1. Đặt `AGENTS.md` ở gốc repo.
2. (Tùy chọn) Thêm `AGENTS.md` trong thư mục con để ghi đè quy tắc cho phạm vi đó.
3. Với nhiệm vụ nhiều phiên, agent sẽ tạo/cập nhật `PROJECT_STATE.md` (dưới 40 dòng) và ghi quyết định vào `DECISIONS.md`.
4. Con người chỉ cần can thiệp phê duyệt ở các hành động thuộc mục 7.

[![Featured on Chợ Dev](https://chodev.pro/api/badges/agent-model-md?theme=light)](https://chodev.pro/p/agent-model-md?utm_source=chodev_badge&utm_medium=readme&utm_campaign=featured_on_chodev&ref=badge-agent-model-md)
