# Kế hoạch Tuần 1 (17/11 – 23/11/2026): Nắm vững SmolVLA

## Mục tiêu cuối tuần

1. Hiểu SmolVLA đủ sâu để **giải thích lại bằng lời của mình**: kiến trúc, cách huấn luyện, điểm yếu.
2. **Chạy được** SmolVLA trên LIBERO trong Molab (ít nhất inference, tốt nhất là fine-tune ngắn).
3. Viết được **1 trang câu hỏi nghiên cứu** để mang đi trao đổi với GVHD.

Tuần này chỉ đọc **13 bài**. Các bài còn lại trong [`papers.md`](papers.md) để dành cho các tuần sau. Thời lượng dự kiến khoảng 5–6 giờ/ngày.

## Cách đọc một bài báo (áp dụng cho mọi bài)

| Lượt | Thời gian | Đọc gì | Mục tiêu |
|---|---|---|---|
| 1. Lướt | 10 phút | Abstract, Hình 1, tiêu đề các mục, Conclusion | Bài giải quyết vấn đề gì, đóng góp chính là gì |
| 2. Hiểu | 45–90 phút | Phần **Method** và các bảng kết quả chính | Vẽ lại được sơ đồ kiến trúc, biết baseline và metric |
| 3. Phản biện | chỉ với bài cốt lõi | Ablation, Limitations, phụ lục siêu tham số | Điều gì chưa được kiểm chứng, đâu là khoảng trống để mình làm |

**Thường bỏ qua được:** Related Work (trừ khi cần tìm bài khác), chứng minh toán học, chi tiết phần cứng robot thật, mô tả từng tác vụ thực tế, phần lớn phụ lục.

**Sau mỗi bài,** ghi 5 dòng vào `docs/notes/<tên-bài>.md`: Bài toán · Phương pháp · Benchmark và kết quả chính · Hạn chế · Liên quan gì đến đề tài của mình.

---

## Ngày 1 (Thứ Ba 17/11): Bức tranh tổng quan về VLA

| Bài | Đọc kỹ | Đọc lướt | Bỏ qua |
|---|---|---|---|
| **Survey VLA** (2405.14093) | Phần mở đầu, sơ đồ phân loại (taxonomy) | Mục về các dòng VLA chính | Danh sách chi tiết từng mô hình, phần dataset |
| **RT-2** (2307.15818) | Ý tưởng **biểu diễn hành động thành token văn bản**, co-fine-tuning với dữ liệu web | Bảng kết quả chính | Thí nghiệm "emergent capabilities", chi tiết robot |
| **OpenVLA** (2406.09246) | Kiến trúc (vision encoder + Llama 2 + action token), **thí nghiệm fine-tuning hiệu quả tham số (LoRA)** | Dữ liệu Open X-Embodiment | Đánh giá trên robot thật, chi tiết hạ tầng huấn luyện |

**Câu hỏi phải trả lời được:**
- VLA khác một VLM bình thường ở điểm nào?
- Hành động được biểu diễn thế nào: token rời rạc hay giá trị liên tục?
- LoRA trên OpenVLA đạt kết quả ra sao so với full fine-tune?

## Ngày 2 (Thứ Tư 18/11): Sinh hành động: Action Chunking, Diffusion, Flow Matching

| Bài | Đọc kỹ | Đọc lướt | Bỏ qua |
|---|---|---|---|
| **ACT** (2304.13705) | **Action chunking** và temporal ensembling | Kiến trúc CVAE | Toàn bộ phần phần cứng ALOHA |
| **Diffusion Policy** (2303.04137) | Công thức diffusion cho hành động, vì sao xử lý được phân phối **đa mode**, receding horizon | So sánh CNN và Transformer | Chi tiết từng tác vụ thực tế |
| **Flow Matching** (2210.02747) | **Chỉ phần trực giác**: nội suy giữa nhiễu và dữ liệu, hàm loss conditional flow matching | Hình minh họa đường đi xác suất | Toàn bộ chứng minh, thí nghiệm sinh ảnh |
| **π0** (2410.24164) | **Action expert** và flow matching loss, cách nối với VLM | Hỗn hợp dữ liệu tiền huấn luyện | Post-training, các tác vụ dài trên robot thật |

**Câu hỏi phải trả lời được:**
- Vì sao dự đoán **cả chuỗi hành động** (chunk) tốt hơn từng bước một?
- Flow matching khác diffusion ở đâu, và vì sao suy luận nhanh hơn?
- Tự viết lại công thức: `A^τ = τ·A + (1−τ)·ε`, mô hình học vận tốc `ε − A`. (Đây là công thức SmolVLA dùng.)

## Ngày 3 (Thứ Năm 19/11): ⭐ SmolVLA, bài quan trọng nhất

| Bài | Đọc kỹ | Đọc lướt | Bỏ qua |
|---|---|---|---|
| **SmolVLM** (2504.05299) | Kiến trúc, **pixel shuffle** (giảm số visual token) | Các lựa chọn thiết kế cho mô hình nhỏ | Bảng benchmark VLM, phần video |
| **SmolVLA** (2506.01844) | Xem bảng bên dưới | | |

**Đọc SmolVLA theo từng mục:**

| Mục | Mức độ | Cần nắm |
|---|---|---|
| 1 Introduction | Đọc kỹ | 4 lựa chọn thiết kế chính |
| 2 Related work | Bỏ qua | |
| **3.1 Model architecture** | **Đọc rất kỹ** | Bỏ nửa sau các layer của VLM (chỉ dùng 16 layer đầu); chỉ **64 visual token/frame**; state được chiếu thành 1 token; action expert **xen kẽ cross-attention và causal self-attention**; flow matching |
| 3.2 Pretraining data | Đọc lướt | Dữ liệu cộng đồng (SO-100), cách chuẩn hóa câu lệnh |
| 3.3 Asynchronous inference | **Bỏ qua** | Chỉ cần cho robot thật; em làm mô phỏng |
| 4.1 Experimental setup | Đọc kỹ | LIBERO + Meta-World, metric là success rate |
| 4.2 Robots | Bỏ qua | |
| **4.3 Implementation details** | **Đọc rất kỹ** | **VLM bị đóng băng, chỉ huấn luyện action expert**; 450M tham số (~100M là action expert); chunk 50 hành động; 10 bước flow matching; fine-tune mô phỏng: 100k bước, batch 64 |
| 4.4 Baselines | Đọc lướt | π0 (3.3B), ACT (80M) |
| **4.5 Main results** | Đọc kỹ **Bảng 2** (mô phỏng) | Bỏ qua Bảng 3–4 (robot thật) |
| 4.6 Async inference | Bỏ qua | |
| **4.7 Ablation** | **Đọc rất kỹ** (Bảng 6–13) | Cross/self-attention, số layer bỏ qua, độ rộng action expert, flow matching vs regression, kích thước chunk. **Đây là nguồn ý tưởng cho khóa luận** |
| 5.1 Limitations | Đọc kỹ | Khoảng trống em có thể khai thác |
| Appendix | Chỉ xem siêu tham số | |

**Câu hỏi phải trả lời được:**
- Tự vẽ lại Hình 1 của SmolVLA mà không nhìn bài.
- SmolVLA nhỏ và nhanh nhờ những yếu tố nào? Kể đủ 4.
- **Câu hỏi then chốt cho đề tài 1:** VLM bị đóng băng hoàn toàn khi huấn luyện. Vậy nếu thêm **LoRA vào VLM** (thay vì chỉ huấn luyện action expert) thì kết quả có tốt hơn không, đặc biệt khi dữ liệu ít?

## Ngày 4 (Thứ Sáu 20/11): Benchmark + dựng môi trường

**Đọc buổi sáng:**

| Bài | Đọc kỹ | Bỏ qua |
|---|---|---|
| **LIBERO** (2306.03310) | 4 bộ tác vụ (Spatial, Object, Goal, Long) mỗi bộ kiểm tra điều gì; giao thức đánh giá | Các thuật toán lifelong learning (ER, EWC, PackNet): không liên quan đến đề tài |
| **LeRobot** (2602.22818) | Định dạng dataset, cách gọi train/eval | Phần phần cứng, teleoperation |

**Thực hành buổi chiều (Molab):** làm theo mục 1–2 trong [`TASKS.md`](../TASKS.md)
- [ ] `nvidia-smi`: ghi lại GPU, VRAM, phiên bản driver
- [ ] Ghi lại giới hạn phiên và việc dữ liệu có còn giữ sau mỗi phiên không
- [ ] Cài `lerobot` cùng các gói phụ thuộc cho LIBERO
- [ ] **Render headless (EGL)**: chạy 1 episode LIBERO, lưu được ảnh từ camera ← nếu bước này lỗi thì báo GVHD ngay

## Ngày 5 (Thứ Bảy 21/11): Chạy SmolVLA + công thức fine-tune

**Thực hành:**
- [ ] Tải checkpoint SmolVLA từ Hugging Face Hub. Kiểm tra xem đã có bản fine-tune sẵn cho LIBERO chưa; nếu chưa thì dùng `smolvla_base`
- [ ] Chạy đánh giá trên 1 bộ LIBERO (ví dụ LIBERO-Spatial). Ghi lại success rate, thời gian chạy, VRAM
- [ ] So với số liệu ở Bảng 2 của bài SmolVLA

**Đọc buổi tối:**

| Bài | Đọc kỹ | Bỏ qua |
|---|---|---|
| **LoRA** (2106.09685) | Mục phương pháp (`W = W₀ + BA`), các ablation: **nên gắn LoRA vào ma trận nào, chọn rank bao nhiêu** | Thí nghiệm trên GPT-3/RoBERTa |
| **OpenVLA-OFT** (2502.19645) | "Công thức" fine-tune: giải mã song song, action chunking, hành động liên tục, loss L1; các ablation trên LIBERO | Thí nghiệm ALOHA trên robot thật |

## Ngày 6 (Chủ Nhật 22/11): Fine-tune thử + đọc về Robustness và 3D

**Thực hành:**
- [ ] Fine-tune SmolVLA khoảng 1.000–2.000 bước trên 1 bộ LIBERO. Đo **giây/bước** và **VRAM đỉnh**
- [ ] Ước lượng: 100k bước sẽ tốn bao nhiêu giờ GPU, và có vừa với giới hạn của Molab không

**Đọc (lượt 1–2):**

| Bài | Đọc kỹ | Bỏ qua |
|---|---|---|
| **LIBERO-Plus** (2510.13626) | Các loại nhiễu được thử, **kết luận chính** (mô hình nhạy với loại nhiễu nào nhất) | Bảng chi tiết của từng mô hình |
| **PointVLA** (2503.07511) | Hình kiến trúc: point cloud được đưa vào VLA có sẵn bằng cách nào | Thí nghiệm robot thật |

## Ngày 7 (Thứ Hai 23/11): Tổng hợp và chốt hướng

- [ ] Hoàn thiện ghi chú 5 dòng cho cả 13 bài
- [ ] Viết **1 trang** gồm: câu hỏi nghiên cứu, giả thuyết, baseline (SmolVLA gốc với VLM đóng băng), metric (success rate trên 4 bộ LIBERO, VRAM, thời gian huấn luyện), kế hoạch thí nghiệm
- [ ] Chọn phạm vi:
  - Chỉ đề tài 1
  - Đề tài 1 + 2 (fine-tune rồi đo robustness)
  - Thêm đề tài 3 làm phần mở rộng
- [ ] Cập nhật [`PROGRESS.md`](../PROGRESS.md) (nhật ký tuần) và [`TASKS.md`](../TASKS.md)
- [ ] Gửi GVHD trước buổi gặp

### Gợi ý câu hỏi nghiên cứu (rút ra từ bài SmolVLA)

1. **Đề tài 1:** SmolVLA đóng băng VLM. Gắn LoRA vào VLM (với các rank và vị trí khác nhau) có cải thiện success rate trên LIBERO không, và cần trả giá bao nhiêu VRAM/thời gian? Kết quả thay đổi thế nào khi chỉ có 10%, 25% hay 50% số demo?
2. **Đề tài 2:** SmolVLA chỉ dùng 64 visual token/frame và bỏ nửa số layer của VLM. Việc nén mạnh như vậy có khiến mô hình **kém bền vững hơn** trước nhiễu camera/ánh sáng so với VLA lớn không? Fine-tune bằng LoRA làm tăng hay giảm độ bền vững?
3. **Đề tài 3:** Thêm 1 token depth/point cloud vào chỗ "state token" có giúp SmolVLA chịu được thay đổi góc camera không?

## Checklist cuối tuần

- [ ] Đã đọc 13 bài, mỗi bài có ghi chú 5 dòng
- [ ] Vẽ lại được kiến trúc SmolVLA mà không nhìn bài
- [ ] SmolVLA chạy được trên LIBERO trong Molab
- [ ] Có số đo thực tế về thời gian/bước và VRAM
- [ ] Có bản nháp 1 trang câu hỏi nghiên cứu
