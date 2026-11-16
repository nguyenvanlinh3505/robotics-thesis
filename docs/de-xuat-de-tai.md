# Đề xuất đề tài Khóa luận tốt nghiệp — Lĩnh vực Robotics

> Người đề xuất: Giảng viên hướng dẫn
> Ngày: 16/11/2026
> Khung thời gian: **1 tháng** chốt tên đề tài + abstract → **6 tháng** thực hiện

## Nguyên tắc chọn đề tài

Một khóa luận đại học 6 tháng tốt cần thỏa 4 điều kiện:

1. **Câu hỏi nghiên cứu rõ, đo được** — có baseline, có metric (success rate, latency, mAP…).
2. **Khả thi về tài nguyên** — chạy được trên GPU miễn phí/rẻ (Kaggle 2×T4, Colab) hoặc 1 GPU 16–24 GB; ưu tiên **mô phỏng**; phần cứng thật (nếu có) phải rẻ.
3. **Có code nền mã nguồn mở** — không viết lại từ đầu, đóng góp nằm ở phần *mở rộng / phân tích*.
4. **Có "đường lui"** — nếu phần khó nhất thất bại, vẫn còn kết quả đủ để bảo vệ.

Mức độ: ⭐ dễ → ⭐⭐⭐⭐⭐ rất khó (với sinh viên năm cuối ngành AI).

---

## Nhóm A — Vision-Language-Action (VLA) & Robot Foundation Models

### Đề tài 1. Tinh chỉnh hiệu quả tham số (LoRA) cho mô hình VLA cỡ nhỏ trên tác vụ thao tác vật thể
**EN:** *Parameter-Efficient Fine-Tuning of Compact Vision-Language-Action Models for Robotic Manipulation*

- **Bối cảnh:** VLA lớn (OpenVLA 7B, RDT-1B, π0) đắt để fine-tune. Các mô hình gọn (SmolVLA, RDT-170M) mở ra khả năng huấn luyện trên GPU phổ thông.
- **Câu hỏi:** Với ngân sách tính toán cố định, LoRA / full fine-tune / chỉ fine-tune action head khác nhau thế nào về success rate và hiệu quả dữ liệu (10%, 25%, 50%, 100% demo)?
- **Phương pháp:** LeRobot / repo RDT → fine-tune trên **LIBERO** (4 suite) hoặc **SimplerEnv** → khảo sát rank LoRA, lượng dữ liệu, độ phân giải ảnh.
- **Đóng góp:** Bảng benchmark + khuyến nghị thực tiễn "fine-tune VLA với 1 GPU".
- **Tài nguyên:** GPU 16–24 GB; không cần phần cứng thật.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp–trung bình (môi trường LIBERO cài đặt hơi khó).

### Đề tài 2. Đánh giá và cải thiện độ bền vững (robustness) của VLA trước nhiễu thị giác và ngôn ngữ
**EN:** *Robustness Analysis of VLA Policies under Visual and Linguistic Perturbations*

- **Bối cảnh:** VLA thường sụp đổ khi đổi góc camera, ánh sáng, texture, hoặc diễn đạt lại câu lệnh.
- **Câu hỏi:** Loại nhiễu nào gây suy giảm nhiều nhất? Data augmentation / paraphrase augmentation khôi phục được bao nhiêu?
- **Phương pháp:** Xây bộ nhiễu có kiểm soát trên LIBERO/ManiSkill3 (camera pose, lighting, distractor, paraphrase do LLM sinh) → đánh giá 2–3 VLA mở → đề xuất augmentation và đo lại.
- **Đóng góp:** Bộ benchmark nhiễu + phân tích lỗi + phương pháp cải thiện đơn giản.
- **Tài nguyên:** chủ yếu inference → nhẹ hơn đề tài 1.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp (phần đánh giá luôn ra kết quả).

### Đề tài 3. VLA nhận biết không gian 3D: kết hợp depth/point cloud vào chính sách thao tác
**EN:** *Injecting 3D Spatial Representations into Vision-Language-Action Policies*

- **Bối cảnh:** Phần lớn VLA chỉ dùng ảnh RGB 2D; các công trình như 3D-VLA, SpatialVLA, PointVLA cho thấy thông tin 3D cải thiện khái quát hóa.
- **Câu hỏi:** Thêm depth / point cloud encoder nhẹ (vào policy nền) giúp được bao nhiêu khi thay đổi góc nhìn và chiều cao vật thể?
- **Phương pháp:** So sánh RGB-only vs RGB-D vs point cloud (kiểu **3D Diffusion Policy – DP3**) trên ManiSkill3/RLBench.
- **Độ khó:** ⭐⭐⭐⭐ — **Rủi ro:** trung bình (cần hiểu sâu kiến trúc).

## Nhóm B — Imitation Learning & Generative Policies

### Đề tài 4. So sánh Diffusion Policy và Flow Matching Policy: chất lượng hành động vs tốc độ suy luận
**EN:** *Diffusion vs. Flow-Matching Action Generation: Accuracy–Latency Trade-offs in Visuomotor Policies*

- **Bối cảnh:** Diffusion Policy rất mạnh nhưng chậm (nhiều bước khử nhiễu); flow matching / consistency distillation hứa hẹn 1–4 bước.
- **Câu hỏi:** Giảm số bước suy luận thì success rate giảm thế nào? Đâu là điểm cân bằng cho điều khiển thời gian thực?
- **Phương pháp:** Cài đặt chung một backbone, thay đầu sinh hành động (DDPM, DDIM, flow matching, consistency) → **robomimic** / Push-T / LIBERO.
- **Đóng góp:** Phân tích có hệ thống, đường cong Pareto accuracy–latency.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp. Rất "sạch" về mặt khoa học.

### Đề tài 5. Học bắt chước trên cánh tay robot giá rẻ (LeRobot SO-101) với số lượng demo nhỏ
**EN:** *Low-Cost Real-World Imitation Learning: ACT vs. Diffusion Policy on an Open-Source Robot Arm*

- **Bối cảnh:** Hệ sinh thái Hugging Face LeRobot + cánh tay SO-100/SO-101 (vài trăm USD) giúp làm robot thật ở quy mô sinh viên.
- **Câu hỏi:** Với 20/50/100 demo teleoperation, ACT, Diffusion Policy và SmolVLA khác nhau ra sao trên 2–3 tác vụ (pick-place, xếp khối, mở ngăn kéo)?
- **Phương pháp:** Lắp ráp + hiệu chuẩn → thu dữ liệu leader–follower → huấn luyện → đánh giá ≥20 lần thử/tác vụ.
- **Đóng góp:** Kết quả trên robot **thật** — điểm cộng lớn khi bảo vệ; dataset công bố lên HF Hub.
- **Tài nguyên:** cần mua kit + 2 webcam (~8–12 triệu VNĐ), in 3D.
- **Độ khó:** ⭐⭐⭐⭐ — **Rủi ro:** trung bình–cao (phần cứng, giao hàng, hiệu chuẩn). Chỉ chọn nếu có kinh phí và chịu được việc vặt phần cứng.

## Nhóm C — Lập kế hoạch bằng LLM/VLM

### Đề tài 6. Lập kế hoạch tác vụ dài hạn bằng LLM kết hợp thư viện kỹ năng và tự phát hiện lỗi
**EN:** *LLM-Based Long-Horizon Task Planning with Skill Libraries and VLM-Driven Failure Recovery*

- **Bối cảnh:** SayCan, Code-as-Policies, Inner Monologue: LLM chia nhỏ lệnh thành chuỗi kỹ năng, nhưng thường không biết khi nào kỹ năng thất bại.
- **Câu hỏi:** Thêm một VLM làm "người giám sát" (success detector) + replanning cải thiện tỉ lệ hoàn thành tác vụ dài bao nhiêu?
- **Phương pháp:** Kỹ năng nguyên thủy (pick/place/open) trong mô phỏng (ManiSkill/RoboCasa/PyBullet) → LLM sinh plan/code → VLM kiểm tra sau mỗi bước → replan.
- **Đóng góp:** Pipeline hoàn chỉnh + phân tích loại lỗi.
- **Tài nguyên:** API LLM hoặc model mở (Qwen-VL); GPU vừa phải.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp–trung bình. Phù hợp thế mạnh của sinh viên ngành AI.

### Đề tài 7. Phát hiện thất bại và ước lượng độ bất định cho chính sách robot khi vận hành
**EN:** *Runtime Failure Prediction for Learned Robot Policies via Uncertainty Estimation*

- **Câu hỏi:** Có thể dự đoán sớm (trước khi xảy ra) một lần thực thi sẽ thất bại không, chỉ dựa vào tín hiệu nội tại của policy (phương sai action, entropy, embedding OOD)?
- **Phương pháp:** Thu rollout thành công/thất bại từ policy có sẵn → trích đặc trưng → huấn luyện bộ dự đoán → so với VLM-as-judge. Metric: AUROC, thời gian cảnh báo sớm.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp. Chủ đề an toàn AI đang rất được quan tâm.

## Nhóm D — Di chuyển & Định vị

### Đề tài 8. Điều hướng tìm vật thể từ vựng mở (open-vocabulary object-goal navigation) với bản đồ ngữ nghĩa
**EN:** *Open-Vocabulary Object-Goal Navigation with Vision-Language Semantic Maps*

- **Bối cảnh:** Robot nhận lệnh "đi tìm cái ấm đun nước" — vật thể có thể chưa từng thấy khi huấn luyện.
- **Phương pháp:** Habitat-Sim (HM3D) + GroundingDINO/SAM/CLIP → bản đồ ngữ nghĩa 2D → chiến lược khám phá (frontier + điểm tương đồng ngôn ngữ) theo hướng VLFM. Metric: Success, SPL.
- **Độ khó:** ⭐⭐⭐⭐ — **Rủi ro:** trung bình (Habitat cài đặt và dữ liệu khá nặng).

### Đề tài 9. Học tăng cường cho robot bốn chân trong mô phỏng song song GPU và đánh giá sim-to-sim
**EN:** *GPU-Parallel Reinforcement Learning for Quadruped Locomotion with Sim-to-Sim Transfer Evaluation*

- **Phương pháp:** Isaac Lab hoặc MuJoCo Playground (MJX) → PPO cho Unitree Go2/A1 trên địa hình gồ ghề → domain randomization + curriculum → kiểm thử chéo **MuJoCo ↔ Isaac** thay cho robot thật.
- **Câu hỏi:** Thành phần randomization nào quan trọng nhất cho khả năng chuyển giao?
- **Độ khó:** ⭐⭐⭐⭐ — **Rủi ro:** trung bình (Isaac Lab cần GPU RTX; MJX chạy được trên Colab).

## Nhóm E — Thị giác cho thao tác

### Đề tài 10. Phát hiện tư thế gắp 6-DoF trong môi trường lộn xộn và tích hợp vào hệ thống gắp hoàn chỉnh
**EN:** *6-DoF Grasp Detection in Cluttered Scenes and Integration into an End-to-End Pick-and-Place Pipeline*

- **Phương pháp:** GraspNet-1Billion / Contact-GraspNet / AnyGrasp làm baseline → cải tiến (ví dụ: lọc grasp theo ngôn ngữ — "gắp cái cốc màu đỏ" bằng GroundingDINO + SAM) → tích hợp MoveIt/mô phỏng PyBullet hoặc ManiSkill.
- **Đóng góp:** Hệ thống gắp theo lệnh ngôn ngữ, đánh giá grasp success trong mô phỏng.
- **Độ khó:** ⭐⭐⭐ — **Rủi ro:** thấp–trung bình. Mang tính kỹ thuật hệ thống, dễ demo.

---

## Bảng tổng hợp

| # | Đề tài (rút gọn) | Nhóm | Độ khó | Rủi ro | GPU | Robot thật |
|---|---|---|---|---|---|---|
| 1 | LoRA fine-tune VLA cỡ nhỏ | VLA | ⭐⭐⭐ | Thấp–TB | 16–24 GB | Không |
| 2 | Robustness của VLA | VLA | ⭐⭐⭐ | Thấp | 16 GB | Không |
| 3 | VLA + 3D/point cloud | VLA | ⭐⭐⭐⭐ | TB | 24 GB | Không |
| 4 | Diffusion vs Flow Matching | IL | ⭐⭐⭐ | Thấp | 12–16 GB | Không |
| 5 | IL trên LeRobot SO-101 | IL | ⭐⭐⭐⭐ | TB–Cao | 16 GB | **Có** |
| 6 | LLM planner + VLM recovery | Planning | ⭐⭐⭐ | Thấp–TB | API / 16 GB | Không |
| 7 | Dự đoán thất bại của policy | Safety | ⭐⭐⭐ | Thấp | 12 GB | Không |
| 8 | Open-vocab ObjectNav | Navigation | ⭐⭐⭐⭐ | TB | 16 GB | Không |
| 9 | RL robot bốn chân, sim-to-sim | RL | ⭐⭐⭐⭐ | TB | RTX 12 GB+ | Không |
| 10 | 6-DoF grasp theo ngôn ngữ | Perception | ⭐⭐⭐ | Thấp–TB | 12 GB | Không |

## Khuyến nghị của giảng viên hướng dẫn

Dựa trên tài liệu em đã đọc (các bài về VLA, notebook chạy **RDT** trên Kaggle), thầy khuyến nghị theo thứ tự:

1. **Đề tài 1 hoặc 2** — nối tiếp trực tiếp những gì em đã đọc, tận dụng code RDT/LeRobot, khả thi trên GPU Kaggle. Có thể **ghép 1 + 2** thành một khóa luận: "fine-tune hiệu quả + đánh giá robustness".
2. **Đề tài 4** — nếu em muốn một đề tài "sạch", ít phụ thuộc môi trường, dễ ra kết quả.
3. **Đề tài 5** — chỉ khi có kinh phí phần cứng; bù lại ấn tượng nhất khi bảo vệ.

## Kế hoạch 7 tháng (gợi ý)

| Giai đoạn | Thời gian | Công việc | Sản phẩm |
|---|---|---|---|
| 0 | Tháng 0 | Đọc 15–20 bài, chạy thử baseline, chốt câu hỏi nghiên cứu | **Tên đề tài + Abstract** |
| 1 | Tháng 1 | Dựng môi trường, tái lập baseline (reproduce) | Kết quả baseline khớp paper ±5% |
| 2 | Tháng 2–3 | Cài đặt phương pháp đề xuất, thí nghiệm chính | Log thí nghiệm, bảng kết quả sơ bộ |
| 3 | Tháng 4 | Ablation study, phân tích lỗi | Hình/bảng hoàn chỉnh |
| 4 | Tháng 5 | Viết khóa luận (song song bổ sung thí nghiệm) | Bản nháp đầy đủ |
| 5 | Tháng 6 | Chỉnh sửa, video demo, slide, tập bảo vệ | Bản nộp cuối |

**Mốc kiểm tra quan trọng:** cuối tháng 1 phải **reproduce được baseline**. Nếu chưa được, cần thu hẹp phạm vi ngay.

## Việc cần làm trong tháng chuẩn bị

- [ ] Chọn 2 đề tài ưu tiên, chạy thử baseline mỗi đề tài 1 tuần
- [ ] Viết 1 trang: câu hỏi nghiên cứu, giả thuyết, metric, baseline
- [ ] Chốt tên đề tài (VN + EN) và abstract (~250 từ)
- [ ] Gặp giảng viên hướng dẫn để duyệt
