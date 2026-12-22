# Three instruction sets, three fine-tuned robot policies / Ba bộ câu lệnh, ba model robot đã fine-tune

Same robot data, same model, same settings; **only the instruction text differs**. Question: what does a robot policy need
to see in training to follow languages it was never taught?
Cùng dữ liệu robot, cùng model, cùng cấu hình; **chỉ khác câu lệnh**. Câu hỏi: lúc train robot cần thấy gì để làm theo cả
những ngôn ngữ chưa từng được dạy?

| Model | Sentences / Câu lệnh | Notebook |
|---|---|---|
| `full_enpara` | varied English only / chỉ tiếng Anh đa dạng: [`data/en_goal_paraphrases.json`](data/en_goal_paraphrases.json) | [`notebooks/train_full_enpara.py`](notebooks/train_full_enpara.py) |
| `full_vi` | English + Vietnamese / Anh + Việt: [`data/vi_goal_paraphrases.json`](data/vi_goal_paraphrases.json) | [`notebooks/train_full_vi.py`](notebooks/train_full_vi.py) |
| `full_ko` | English + Korean / Anh + Hàn: [`data/ko_goal_paraphrases.json`](data/ko_goal_paraphrases.json) | [`notebooks/train_full_ko.py`](notebooks/train_full_ko.py) |

## What was done to the data / Đã làm gì với dữ liệu

1. **Robot data, unchanged / Dữ liệu robot, giữ nguyên:** LIBERO-Goal, 10 tasks, 428 demonstrations, 52,042 frames
   ([`IPEC-COMMUNITY/libero_goal_no_noops_1.0.0_lerobot`](https://huggingface.co/datasets/IPEC-COMMUNITY/libero_goal_no_noops_1.0.0_lerobot)).
   Images and actions are never modified; no new demonstration was recorded. / Ảnh và hành động không bị sửa, không thu thêm dữ liệu.
2. **20 new sentences per task and set (200 per set) / Mỗi bộ 20 câu mới cho mỗi task (200 câu):**
   - English: built by a script from synonyms and sentence frames. / Tiếng Anh: script ghép từ đồng nghĩa và khung câu.
   - Vietnamese, Korean: written by an AI model (Claude); **Korean was not checked by a native speaker**. / Tiếng Việt, tiếng
     Hàn: do AI (Claude) viết; **tiếng Hàn chưa có người bản ngữ kiểm**.
   - Sentences used for testing are excluded. / Đã loại các câu dùng để chấm.
3. **Mixed while training / Trộn trong lúc train:** each time a sample is loaded it keeps the original English sentence with
   probability 0.4, otherwise it gets a random new sentence of the same task. / Mỗi lần nạp một mẫu: 40% giữ câu tiếng Anh gốc,
   60% nhận một câu mới ngẫu nhiên của cùng task.
4. **Vietnamese only / Riêng tiếng Việt:** the 60% is split into normal (21%), no diacritics (18%), typos (12%), both (9%), to
   match how people type. / Phần 60% chia thành có dấu (21%), không dấu (18%), sai chính tả (12%), cả hai (9%).

## Training / Train

StarVLA QwenOFT (Qwen3-VL-2B + action head), whole model trained, batch 16, 10 epochs (32,530 steps), seed 0, one RTX Pro
6000 (about 65 GB used, about 6 h). / Train toàn bộ model, batch 16, 10 epoch, seed 0, khoảng 65 GB GPU, khoảng 6 giờ.

1. Import a notebook from `notebooks/` into [molab](https://molab.marimo.io) (GPU: RTX Pro 6000), or run `marimo edit` on a GPU
   machine. / Nhập notebook vào molab, hoặc chạy `marimo edit` trên máy có GPU.
2. Type **your own** Hugging Face write token and a repo name; checkpoints go there. / Tự nhập token và tên repo Hugging Face
   **của bạn**; checkpoint được lưu ở đó.
3. Press Setup, then Start. Try the smoke test first (60 steps). / Bấm Setup rồi Start; nên chạy thử 60 bước trước.

The sentence drawn for each sample is not tied to the seed, so a rerun gives a similar model, not an identical one.
Câu lệnh được chọn cho mỗi mẫu không theo seed, nên train lại sẽ ra model tương tự chứ không giống hệt.

## Results / Kết quả

Success rate in % on LIBERO-Goal, one training seed each. **Bold** = language seen in training.
Tỉ lệ thành công (%), mỗi model một seed. **In đậm** = ngôn ngữ có trong lúc train.

| Model | en | zh | es | vi | ar | ko | Episodes per language / Lượt mỗi tiếng |
|---|---|---|---|---|---|---|---|
| Original 10 English sentences only / Chỉ 10 câu tiếng Anh gốc | **97.0** | 80.6 | 39.5 | 25.6 | 39.0 | 40.0 | 500 (es, ar, ko: 200) |
| `full_enpara` | **97.8** | 90.6 | 79.8 | 68.4 | 61.2 | 48.0 | 500 |
| `full_vi` | **96.8** | 95.0 | 91.5 | **97.8** | 75.0 | 58.0 | 500 (es, ar, ko: 200) |
| `full_ko` | **98.4** | 92.6 | 88.4 | 67.0 | 58.0 | **97.2** | 500 |

Limits / Giới hạn: 10 tasks in one scene, one seed; a second seed of the first row moved ko and ar by 17-21 points, so small
differences mean little. / 10 task trong một cảnh, một seed; seed thứ hai của dòng đầu làm ko và ar lệch 17-21 điểm, nên chênh
lệch nhỏ chưa nói lên gì.
