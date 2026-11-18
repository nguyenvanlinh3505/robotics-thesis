# Quiz Notes — Week 1, Day 1 (16/11/2026): VLA Overview
# Ghi chú Quiz — Tuần 1, Ngày 1 (16/11/2026): Tổng quan VLA

Interactive Q&A to check understanding of Day 1 in [`ke-hoach-tuan-1.md`](ke-hoach-tuan-1.md) (Survey taxonomy, RT-2, OpenVLA).
Hỏi–đáp tương tác để kiểm tra mức hiểu Ngày 1 trong [`ke-hoach-tuan-1.md`](ke-hoach-tuan-1.md) (taxonomy của Survey, RT-2, OpenVLA).

---

## Summary / Tóm tắt

| Topic / Chủ đề | Result / Kết quả |
|---|---|
| Taxonomy (3 lines) / Taxonomy (3 nhánh) | ⚠️ Knew the idea, not the structure. Now fixed. / Nắm ý chung, chưa nắm cấu trúc. Đã sửa. |
| Planner vs. policy output / Đầu ra planner và policy | ✅ Good / Tốt |
| Pretrained VLM: pros and cons / VLM pretrained: ưu và nhược điểm | ✅ Good / Tốt |
| VLM vs. VLA | ✅ Mostly good / Phần lớn đúng |
| Problems of token-based actions / Vấn đề của hành động dạng token | ✅ Strong (spotted jitter) / Tốt (tự nhận ra jitter) |
| RT-2 / OpenVLA details / Chi tiết RT-2 / OpenVLA | ✅ Read and re-quizzed (round 2) / Đã đọc và quiz lại (vòng 2) |
| Thesis framing (novelty) / Lập luận tính mới cho khóa luận | ⚠️ Needs practice / Cần luyện thêm |

---

## Q1. Survey taxonomy / Taxonomy của Survey

**My answer / Câu trả lời của mình:** RT-2 and OpenVLA are foundation models pretrained for generalization.
RT-2 và OpenVLA là foundation model được pretrain để khái quát hóa.

**Correction / Sửa:** That describes *how they're built*. The taxonomy is about *what job they do*. The survey has 3 lines:
Câu đó mô tả *cách mô hình được xây dựng*. Taxonomy phân loại theo *mô hình làm việc gì*. Survey chia thành 3 nhánh:

| Line / Nhánh | Role / Vai trò | Examples / Ví dụ |
|---|---|---|
| 1. Components / Thành phần | Building blocks: visual representations, dynamics, world models, reasoning / Khối xây dựng: biểu diễn thị giác, động lực học, world model, suy luận | R3M, MVP |
| 2. Low-level control policies / Chính sách điều khiển mức thấp | Image + text → motor actions / Ảnh + văn bản → hành động động cơ | RT-1, **RT-2**, **OpenVLA**, Diffusion Policy, π0, **SmolVLA** |
| 3. High-level task planners / Bộ lập kế hoạch mức cao | Split a long task into sub-steps / Chia tác vụ dài thành các bước con | SayCan, Inner Monologue |

All my thesis topics are in line 2.
Mọi đề tài khóa luận của mình đều thuộc nhánh 2.

## Q2. Planner vs. policy output / Đầu ra của planner và policy

**My answer / Câu trả lời của mình:** Planner outputs natural language; low-level policy outputs a vector or matrix.
Planner xuất ra ngôn ngữ tự nhiên; policy mức thấp xuất ra vector hoặc ma trận.

**Correction / Sửa:**
- The planner outputs **sub-tasks**, not actions ("open drawer", "pick cup"). / Planner xuất ra **tác vụ con**, không phải hành động ("mở ngăn kéo", "nhặt cốc").
- SmolVLA outputs an **action chunk**: a matrix of about `(50, action_dim)`, e.g. rows `[Δx, Δy, Δz, Δroll, Δpitch, Δyaw, gripper]`. RT-2 outputs one action vector per step. / SmolVLA xuất ra **action chunk**: ma trận khoảng `(50, action_dim)`, mỗi hàng ví dụ `[Δx, Δy, Δz, Δroll, Δpitch, Δyaw, gripper]`. RT-2 chỉ xuất 1 vector hành động mỗi bước.

## Q3. How RT-2 tokenizes actions (not read yet) / RT-2 token hóa hành động thế nào (chưa đọc)

- Each action dimension is cut into **256 bins**, so a value becomes an integer. / Mỗi chiều hành động được chia thành **256 bin**, nên mỗi giá trị trở thành một số nguyên.
- One action ≈ 8 integers (7 motion/gripper + 1 terminate flag). / Một hành động ≈ 8 số nguyên (7 cho chuyển động/gripper + 1 cờ kết thúc).
- Integers map to existing vocabulary tokens (number tokens in PaLI-X; the 256 least-used tokens in PaLM-E and OpenVLA). / Các số nguyên được gán vào token có sẵn trong từ điển (token số trong PaLI-X; 256 token ít dùng nhất trong PaLM-E và OpenVLA).
- Key idea: **no new output head**, so actions become "text" and web knowledge carries over. / Ý chính: **không cần đầu ra mới**, hành động trở thành "văn bản" nên kiến thức từ web được giữ lại.

## Q4. Pros and cons of building on a pretrained VLM / Ưu và nhược điểm khi xây trên VLM pretrained

**My answer / Câu trả lời của mình:** It already has knowledge so it may perform better, but it has a high compute cost. ✅
Mô hình đã có sẵn kiến thức nên có thể tốt hơn, nhưng chi phí tính toán cao. ✅

**More precise / Chính xác hơn:**
- Advantage: **semantic knowledge** from the web leads to **generalization** to unseen objects and instructions (RT-2: "move banana to the sum of 2 + 1"). / Ưu điểm: **kiến thức ngữ nghĩa** từ web giúp **khái quát hóa** sang vật thể và câu lệnh chưa thấy (RT-2: "đặt quả chuối vào tổng của 2 + 1").
- Costs: (1) slow inference (RT-2 ~1–3 Hz vs. 10–50 Hz needed); (2) expensive fine-tuning, which is why LoRA and small models matter; (3) precision loss from binning. / Nhược điểm: (1) suy luận chậm (RT-2 ~1–3 Hz so với 10–50 Hz cần thiết); (2) fine-tune tốn kém, đó là lý do LoRA và mô hình nhỏ quan trọng; (3) mất độ chính xác do chia bin.
- SmolVLA tries to keep the advantage while cutting the costs. / SmolVLA cố giữ ưu điểm và giảm các chi phí trên.

## Q5. VLM vs. VLA

**My answer / Câu trả lời của mình:** Both take text + image. A VLM outputs text; a VLA outputs actions (maybe a plan). VLMs train on image-text pairs; VLAs on videos of good trajectories.
Cả hai nhận văn bản + ảnh. VLM xuất văn bản; VLA xuất hành động (có thể là kế hoạch). VLM học từ cặp ảnh–văn bản; VLA học từ video quỹ đạo tốt.

**Correction / Sửa:**
1. A model that outputs a plan is a **high-level planner**; a VLA outputs **motor actions**. / Mô hình xuất kế hoạch là **planner mức cao**; VLA xuất **hành động động cơ**.
2. VLA input often includes **robot state** (proprioception: joint angles, gripper). / Đầu vào của VLA thường có thêm **trạng thái robot** (proprioception: góc khớp, gripper).
3. Videos aren't enough. Training needs **(observation, action) pairs** from teleoperated demonstrations, which is **imitation learning / behavior cloning**. / Chỉ có video là không đủ. Cần **cặp (quan sát, hành động)** từ demo teleoperation, gọi là **imitation learning / behavior cloning**.
4. A VLA is usually **a VLM fine-tuned on robot demonstrations**. / VLA thường là **VLM được fine-tune trên demo robot**.

## Q6. Problems with token-based actions / Vấn đề của hành động dạng token

**My answer / Câu trả lời của mình:** Large model → latency; rounding → low precision and jitter. ✅
Mô hình lớn → độ trễ; làm tròn → kém chính xác và rung giật (jitter). ✅

**More precise / Chính xác hơn:** Latency also comes from **autoregressive decoding** (one forward pass per token). Jitter also comes from predicting **one step at a time**.
Độ trễ còn do **giải mã tự hồi quy** (mỗi token một lần forward). Jitter còn do dự đoán **từng bước một**.

| Problem / Vấn đề | Fix / Cách khắc phục | Used in / Dùng trong |
|---|---|---|
| One step at a time / Từng bước một | Action chunking | ACT, π0, SmolVLA |
| Token-by-token decoding / Giải mã từng token | Parallel decoding / Giải mã song song | OpenVLA-OFT |
| Rounding / Làm tròn | Continuous actions (diffusion, flow matching) / Hành động liên tục | Diffusion Policy, π0, SmolVLA |

## Q7. OpenVLA (not read yet) / OpenVLA (chưa đọc)

- Vision encoder: **SigLIP (semantic, "what") + DINOv2 (spatial, "where")**, fused. / Bộ mã hóa ảnh: **SigLIP (ngữ nghĩa, "cái gì") + DINOv2 (không gian, "ở đâu")**, ghép lại.
- MLP projector → **Llama 2 7B** → action tokens (256 bins, RT-2 style). / MLP projector → **Llama 2 7B** → token hành động (256 bin, kiểu RT-2).
- ~970k demos from Open X-Embodiment; beats RT-2-X (55B) while ~7× smaller; open-source. / ~970k demo từ Open X-Embodiment; vượt RT-2-X (55B) dù nhỏ hơn ~7 lần; mã nguồn mở.
- **LoRA**: ~1.4% of parameters, matches full fine-tuning, 1 GPU instead of 8. / **LoRA**: ~1.4% tham số, ngang full fine-tune, 1 GPU thay vì 8.

## Q8. Why is LoRA on SmolVLA still new? / Vì sao LoRA trên SmolVLA vẫn có tính mới?

**My answer / Câu trả lời của mình:** SmolVLA is general, LoRA can specialize it cheaply. ⚠️ True, but it doesn't say what's different from OpenVLA.
SmolVLA là mô hình tổng quát, LoRA giúp chuyên biệt hóa với chi phí thấp. ⚠️ Đúng, nhưng chưa nói được điểm khác so với OpenVLA.

**Stronger answer / Câu trả lời tốt hơn:**
1. SmolVLA **freezes its VLM** and trains only the action expert. Does LoRA on the frozen VLM help? OpenVLA can't answer this. / SmolVLA **đóng băng VLM**, chỉ huấn luyện action expert. Gắn LoRA vào VLM có giúp không? OpenVLA không trả lời được câu này.
2. SmolVLA is **tiny (~450M) and pruned** (half the layers, 64 visual tokens), so LoRA rank and placement may matter differently. / SmolVLA **rất nhỏ (~450M) và bị cắt gọn** (nửa số layer, 64 visual token), nên rank và vị trí LoRA có thể ảnh hưởng khác.
3. **Low-data setting** (10/25/50% of demos) was not studied by OpenVLA. / **Bối cảnh ít dữ liệu** (10/25/50% demo) chưa được OpenVLA nghiên cứu.

Habit: for every claim, ask "what's different from the closest prior paper?"
Thói quen: với mỗi luận điểm, hỏi "khác gì so với bài gần nhất trước đó?"

---

## Next steps / Bước tiếp theo

- [x] Read RT-2 and OpenVLA ("read carefully" parts), especially OpenVLA's LoRA experiment / Đọc RT-2 và OpenVLA (phần "đọc kỹ"), đặc biệt thí nghiệm LoRA của OpenVLA
- [x] Re-quiz on RT-2 / OpenVLA, then move on to Day 2 / Quiz lại RT-2 / OpenVLA, sau đó sang Ngày 2

---

# Round 2 (17/11/2026): after reading RT-2 and OpenVLA
# Vòng 2 (17/11/2026): sau khi đọc RT-2 và OpenVLA

| Question / Câu hỏi | Result / Kết quả |
|---|---|
| R1. RT-2 co-fine-tuning | ✅ Good, missed the "robot data only" failure / Tốt, thiếu ý "chỉ dùng dữ liệu robot" |
| R2. OpenVLA architecture / Kiến trúc OpenVLA | ✅ Correct / Đúng |
| R3. LoRA vs full fine-tune ⭐ | ✅ Numbers right, reason slightly off / Số liệu đúng, lý giải hơi lệch |
| R4. RT-2 vs OpenVLA | ⚠️ Missed "open-source" as the key reason / Thiếu ý "mã nguồn mở" là lý do chính |
| R5. Weaknesses of token actions / Điểm yếu của action token | ⚠️ Gave 1 of 2 weaknesses / Nêu được 1 trong 2 điểm yếu |

## R1. RT-2 co-fine-tuning

**My answer / Câu trả lời của mình:** Web data keeps spatial knowledge about objects and relations; co-fine-tuning improves both actions and text answers.
Dữ liệu web giữ kiến thức không gian về vật thể và quan hệ; co-fine-tuning cải thiện cả hành động lẫn câu trả lời văn bản.

**Correction / Sửa:**
- Robot data only → the model **forgets web knowledge** (catastrophic forgetting) and generalizes worse to unseen objects, backgrounds and instructions. / Chỉ dùng dữ liệu robot → mô hình **quên kiến thức web** (catastrophic forgetting), khái quát kém hơn với vật thể, nền và câu lệnh mới.
- The paper's main evidence is **generalization on robot tasks**: training from scratch < fine-tuning on robot data < co-fine-tuning. Be careful claiming it improves text answers; that is not the paper's main result. / Bằng chứng chính của bài là **khả năng khái quát trên tác vụ robot**: train từ đầu < fine-tune trên dữ liệu robot < co-fine-tuning. Cẩn thận khi nói nó cải thiện câu trả lời văn bản; đó không phải kết quả chính.

## R2. OpenVLA architecture / Kiến trúc OpenVLA

**My answer / Câu trả lời của mình:** SigLIP + DINOv2 → MLP projector → Llama 2 → least-used tokens as action tokens. ✅
SigLIP + DINOv2 → MLP projector → Llama 2 → các token ít dùng nhất làm token hành động. ✅

**Add / Bổ sung:** Unusual part: **two vision encoders** with features concatenated (SigLIP = semantics, DINOv2 = spatial detail). The vision encoder is **fine-tuned**, not frozen. Base VLM: Prismatic.
Điểm khác thường: **hai bộ mã hóa ảnh**, đặc trưng được nối lại (SigLIP = ngữ nghĩa, DINOv2 = chi tiết không gian). Bộ mã hóa ảnh được **fine-tune**, không đóng băng. VLM gốc: Prismatic.

## R3. LoRA vs full fine-tuning ⭐

**My answer / Câu trả lời của mình:** LoRA reaches about 97%+ of full fine-tuning while training 1.4% of parameters. Last-layer-only and frozen vision encoder do badly. ✅
LoRA đạt khoảng 97%+ so với full fine-tune, chỉ huấn luyện 1.4% tham số. Chỉ train layer cuối hoặc đóng băng bộ mã hóa ảnh cho kết quả kém. ✅

**Correction on the reason / Sửa phần lý giải:** It's not that the whole VLM lacks knowledge. The **vision features from web pretraining are not fine-grained enough for control**, so the vision side must be adapted too. Approximate numbers: full FT ~69.7%, LoRA (r=32) ~68.2%, sandwich ~62%, frozen vision ~47%, last layer only ~30%.
Không phải toàn bộ VLM thiếu kiến thức. **Đặc trưng ảnh từ pretrain trên web chưa đủ chi tiết cho điều khiển**, nên phần thị giác cũng phải được điều chỉnh. Số liệu xấp xỉ: full FT ~69.7%, LoRA (r=32) ~68.2%, sandwich ~62%, đóng băng vision ~47%, chỉ layer cuối ~30%.

**Thesis link / Liên hệ khóa luận:** SmolVLA **freezes its whole VLM**. OpenVLA shows that freezing vision hurts a lot. This is direct motivation for topic 1: add LoRA to SmolVLA's VLM.
SmolVLA **đóng băng toàn bộ VLM**. OpenVLA cho thấy đóng băng phần thị giác làm giảm mạnh kết quả. Đây là động lực trực tiếp cho đề tài 1: thêm LoRA vào VLM của SmolVLA.

## R4. RT-2 vs OpenVLA

**My answer / Câu trả lời của mình:** OpenVLA beats RT-2 and is lighter, so it runs at higher frequency. ✅ partly / ✅ một phần

**Add / Bổ sung:**
- Surprising because OpenVLA is **~7× smaller** (7B vs 55B) yet ~16.5% better in absolute success rate. Credited to more and cleaner data and the fused vision encoder. / Bất ngờ vì OpenVLA **nhỏ hơn ~7 lần** (7B so với 55B) nhưng cao hơn ~16.5% success rate tuyệt đối. Nhờ dữ liệu nhiều và sạch hơn, cùng bộ mã hóa ảnh ghép.
- Key reason for a thesis: OpenVLA is **open** (weights + code); RT-2 is closed, so you cannot fine-tune or study it. / Lý do chính cho khóa luận: OpenVLA **mở** (trọng số + code); RT-2 đóng, không thể fine-tune hay nghiên cứu.
- OpenVLA is still slow (~6 Hz). Wording: "higher frequency, **lower** inference time". / OpenVLA vẫn chậm (~6 Hz). Cách nói đúng: "tần số cao hơn, thời gian suy luận **thấp hơn**".

## R5. Weaknesses of discrete, one-step actions / Điểm yếu của hành động rời rạc, từng bước

**My answer / Câu trả lời của mình:** Binning loses precision; it was used because it reuses the LLM's text generation directly. SmolVLA's action expert with flow matching outputs continuous actions. ✅ (1 of 2)
Chia bin làm mất độ chính xác; được dùng vì tận dụng trực tiếp khả năng sinh văn bản của LLM. Action expert của SmolVLA dùng flow matching sinh hành động liên tục. ✅ (1 trong 2)

**Missing weakness / Điểm yếu còn thiếu:**
- **One action per step + token-by-token decoding** → low Hz, jerky motion. SmolVLA predicts a **chunk of 50 actions** at once. / **Một hành động mỗi bước + giải mã từng token** → Hz thấp, chuyển động giật. SmolVLA dự đoán **một chunk 50 hành động** cùng lúc.
- Bonus: cross-entropy treats bins as unrelated classes. Predicting bin 129 instead of 128 costs the same as predicting bin 0. / Thêm: cross-entropy coi các bin là các lớp không liên quan. Dự đoán bin 129 thay vì 128 bị phạt giống như dự đoán bin 0.

## Next steps / Bước tiếp theo

- [ ] Write 5-line notes for Survey, RT-2, OpenVLA in `docs/notes/` / Viết ghi chú 5 dòng cho Survey, RT-2, OpenVLA trong `docs/notes/`
- [ ] Day 2: ACT, Diffusion Policy, Flow Matching, π0 / Ngày 2: ACT, Diffusion Policy, Flow Matching, π0
