# Task cần kiểm tra

Danh sách việc cần làm và cần **kiểm chứng** trước khi chốt đề tài. Đánh dấu `[x]` khi xong, ghi kết quả ngắn ngay dưới task.

## 1. Môi trường tính toán

### Molab (ưu tiên)
- [ ] Xác nhận GPU thực tế: chạy `nvidia-smi`, ghi lại model GPU, VRAM, CUDA driver
- [ ] Giới hạn phiên: thời gian tối đa mỗi phiên, có bị ngắt khi idle không, quota theo tuần
- [ ] Lưu trữ: dung lượng đĩa, dữ liệu có giữ lại giữa các phiên không (checkpoint, dataset)
- [ ] Có chạy được tiến trình nền dài (huấn luyện vài giờ) không
- [ ] Cài được `conda`/`uv` và Python 3.10 không
- [ ] Render headless (EGL/OSMesa) cho MuJoCo/robosuite có hoạt động không ← **quan trọng nhất cho LIBERO**
- [ ] Tốc độ tải từ Hugging Face Hub (model 1–7B, dataset vài chục GB)

### Kaggle (dự phòng)
- [ ] Xác nhận quota GPU/tuần và giới hạn 12h/phiên
- [ ] Kiểm tra render headless cho LIBERO trên Kaggle
- [ ] Phương án lưu checkpoint giữa các phiên (Kaggle Datasets / HF Hub)

## 2. Môi trường mô phỏng & benchmark

- [ ] **LIBERO**: cài đặt, chạy 1 episode, render ảnh camera
- [ ] **SimplerEnv**: cài đặt, chạy thử (dùng đánh giá model huấn luyện trên dữ liệu thật)
- [ ] **ManiSkill3**: cài đặt, kiểm tra camera RGB-D / point cloud (cho đề tài 3)
- [ ] So sánh và chọn benchmark chính (tiêu chí: dễ cài, có sẵn checkpoint, hỗ trợ thay đổi camera/ánh sáng)

## 3. Mô hình VLA ứng viên

Với mỗi mô hình: tải được không, chạy inference trên LIBERO được không, VRAM khi inference / fine-tune.

- [ ] **SmolVLA** (LeRobot)
- [ ] **RDT-170M / RDT-1B**
- [ ] **OpenVLA-7B / OpenVLA-OFT** (chỉ khi Molab đủ VRAM)
- [ ] **π0 / π0-FAST** (openpi) — kiểm tra license và yêu cầu phần cứng
- [ ] Chốt 2–3 mô hình cho thí nghiệm chính

## 4. Kiểm chứng khả thi từng đề tài

### Đề tài 1 — LoRA fine-tune
- [ ] Fine-tune thử 1 mô hình nhỏ trên 1 suite LIBERO, ít nhất 1000 bước
- [ ] Đo thời gian/bước và VRAM → ước lượng tổng giờ GPU cho toàn bộ thí nghiệm
- [ ] Kiểm tra checkpoint công bố có reproduce được success rate trong paper không (sai lệch ≤ ±5%)

### Đề tài 2 — Robustness
- [ ] Thay đổi được góc camera / ánh sáng / texture trong LIBERO hoặc ManiSkill bằng code không
- [ ] Thử 1 loại nhiễu, đo độ suy giảm success rate của 1 mô hình
- [ ] Tìm các benchmark robustness đã công bố để tránh trùng lặp (ví dụ các biến thể LIBERO có nhiễu)

### Đề tài 3 — VLA + 3D
- [ ] Lấy được depth / point cloud từ simulator
- [ ] Chạy thử baseline 3D (DP3 hoặc tương tự)
- [ ] Đánh giá: có đủ thời gian không, hay chỉ để làm phần mở rộng

## 5. Tài liệu & chốt đề tài

- [x] Tìm, phân loại, tải tài liệu — 84 bài, xem [`docs/papers.md`](docs/papers.md)
- [ ] Đọc hết các bài ★★★ theo lộ trình 4 tuần trong `docs/papers.md`, đánh dấu cột **Đọc**
- [ ] Ghi tóm tắt 3–5 dòng cho mỗi bài ★★★ (bài toán, phương pháp, benchmark, kết quả chính, hạn chế)
- [ ] Ghi lại: SmolVLA đã được đánh giá trên LIBERO chưa, với cấu hình nào → làm baseline
- [ ] Viết 1 trang: câu hỏi nghiên cứu, giả thuyết, metric, baseline
- [ ] Chốt tên đề tài (VN + EN)
- [ ] Viết abstract (~250 từ)
- [ ] Gửi GVHD duyệt — **hạn ~16/12/2026**
