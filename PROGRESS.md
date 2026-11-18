# Tiến độ khóa luận

> Cập nhật lần cuối: 16/11/2026

## Thông tin chung

| Mục | Nội dung |
|---|---|
| Lĩnh vực | Robotics — Vision-Language-Action (VLA) |
| Hướng quan tâm | Đề tài 1 (LoRA fine-tune VLA), 2 (Robustness VLA), 3 (VLA + 3D) — xem [`docs/de-xuat-de-tai.md`](docs/de-xuat-de-tai.md) |
| Môi trường | **Chỉ mô phỏng** (không có robot thật) |
| Tính toán | **Molab** (GPU RTX PRO 6000, ưu tiên) → Kaggle (2×T4 / P100, dự phòng) |
| Hạn chốt tên đề tài + abstract | ~16/12/2026 |
| Thời gian thực hiện | 6 tháng sau khi duyệt đề tài |

## Định hướng đề xuất (gộp 1 + 2 + 3)

Ba đề tài bổ trợ nhau, có thể gộp thành **một khóa luận nhiều tầng**, mỗi tầng là một "đường lui":

| Tầng | Nội dung | Vai trò |
|---|---|---|
| Lõi (bắt buộc) | **Đề tài 1** — fine-tune VLA (LoRA vs full vs action-head) trên LIBERO, khảo sát lượng dữ liệu | Luôn có kết quả |
| Đánh giá (bắt buộc) | **Đề tài 2** — bộ nhiễu thị giác/ngôn ngữ, đo độ suy giảm của các mô hình ở tầng lõi | Đóng góp phân tích |
| Mở rộng (tùy chọn) | **Đề tài 3** — thêm depth/point cloud, kiểm tra có giảm suy giảm khi đổi góc camera không | Đóng góp phương pháp |

**Tên đề tài dự kiến (cần chốt):**
- VN: *Tinh chỉnh hiệu quả và đánh giá độ bền vững của mô hình Vision-Language-Action cho thao tác robot trong môi trường mô phỏng*
- EN: *Efficient Fine-Tuning and Robustness Evaluation of Vision-Language-Action Models for Simulated Robotic Manipulation*

**Ghi chú về GPU:** RTX PRO 6000 có bộ nhớ lớn (96 GB). Nếu Molab ổn định thì có thể fine-tune mô hình 7B (OpenVLA) bằng LoRA, không chỉ giới hạn ở mô hình nhỏ (SmolVLA, RDT-170M). Cần kiểm chứng giới hạn phiên và lưu trữ (xem `TASKS.md`).

## Mốc thời gian

| Giai đoạn | Thời gian | Mục tiêu | Trạng thái |
|---|---|---|---|
| 0 | 16/11 – 16/12/2026 | Đọc tài liệu, thử môi trường, chốt tên đề tài + abstract | 🟡 Đang làm |
| 1 | Tháng 1 | Dựng pipeline, **reproduce baseline** | ⚪ Chưa bắt đầu |
| 2 | Tháng 2–3 | Thí nghiệm đề tài 1 (fine-tune) + xây bộ nhiễu đề tài 2 | ⚪ |
| 3 | Tháng 4 | Đánh giá robustness, (tùy chọn) mở rộng 3D đề tài 3 | ⚪ |
| 4 | Tháng 5 | Ablation, phân tích lỗi, viết khóa luận | ⚪ |
| 5 | Tháng 6 | Hoàn thiện, slide, video demo, bảo vệ | ⚪ |

Chú thích: ⚪ chưa bắt đầu · 🟡 đang làm · 🟢 xong · 🔴 bị chặn

## Nhật ký tuần

### Tuần 1 (16/11 – 22/11/2026)
- Nhận danh sách 10 đề tài đề xuất, chọn quan tâm đề tài 1, 2, 3.
- Quyết định: chỉ dùng mô phỏng; GPU chính là Molab.
- Khởi tạo repo.
- Chọn **SmolVLA (Hugging Face)** làm mô hình nghiên cứu chính.
- Tìm, phân loại và tải 84 bài báo vào `papers/` (9 nhóm) → danh sách tại [`docs/papers.md`](docs/papers.md).

<!-- Mẫu cho tuần mới:
### Tuần N (dd/mm – dd/mm)
- Đã làm:
- Kết quả:
- Vướng mắc:
- Tuần sau:
-->
