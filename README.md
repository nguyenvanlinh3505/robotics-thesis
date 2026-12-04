# Vietnamese VLA demo / Demo VLA tiếng Việt

Type a Vietnamese instruction and watch a simulated robot arm carry it out, with its hand path drawn live.
Gõ một câu lệnh tiếng Việt và xem cánh tay robot mô phỏng thực hiện, đường đi của tay được vẽ trực tiếp.

## Idea / Ý tưởng

- VLA policies trained on English instructions barely understand other languages: on LIBERO-Goal our English-trained
  StarVLA drops from 97% (English) to 10-26% (Vietnamese), close to the 11% it gets with an *empty* instruction.
  VLA học bằng tiếng Anh gần như không hiểu ngôn ngữ khác: trên LIBERO-Goal, StarVLA học tiếng Anh tụt từ 97% (tiếng
  Anh) xuống 10-26% (tiếng Việt), gần bằng 11% khi để câu lệnh *rỗng*.
- Fine-tuning with Vietnamese instruction augmentation (with and without diacritics, with typos) makes the policy
  follow Vietnamese as well as English.
  Fine-tune có tăng cường câu lệnh tiếng Việt (có dấu, không dấu, sai chính tả) giúp robot làm theo tiếng Việt tốt
  ngang tiếng Anh.

| LIBERO-Goal, n = 100 per row / mỗi dòng | English-only model / Model chỉ tiếng Anh | `full_vi` |
|---|---|---|
| English | 97 | 97 |
| Vietnamese (Google) / Tiếng Việt (Google) | 25 | 98 |
| Vietnamese, user style / Tiếng Việt kiểu người dùng | 26 | 98 |
| ... no diacritics / không dấu | 12 | 86 |
| ... typos / sai chính tả | 21 | 94 |
| ... no diacritics + typos / không dấu + sai chính tả | 10 | 90 |
| Empty instruction / Câu lệnh rỗng | 11 | 10 |

Test sentences are not in training but are close paraphrases of training sentences.
Câu test không có trong dữ liệu train nhưng khá giống câu train.

## Trained models / Các model đã train

StarVLA QwenOFT (Qwen3-VL-2B + OFT action head) trained on LIBERO-Goal, seed 0, in the Hugging Face model repo
`nvlinh1010/thesis-ft` (private for now: ask the owner for read access). Each run folder holds `config.yaml`,
`dataset_statistics.json` and `final_model/pytorch_model.pt` (~5 GB).
StarVLA QwenOFT (Qwen3-VL-2B + đầu hành động OFT) train trên LIBERO-Goal, seed 0, trong repo model HF
`nvlinh1010/thesis-ft` (hiện riêng tư: xin chủ repo quyền đọc).

| Run / Lần chạy | Recipe / Công thức |
|---|---|
| `full_vi_2B_s0` | Full fine-tune, English + Vietnamese augmentation (default in the demo) / Fine-tune toàn bộ, tiếng Anh + tăng cường tiếng Việt (mặc định của demo) |
| `full_2B_s0` | Full fine-tune, English only (baseline) / Fine-tune toàn bộ, chỉ tiếng Anh (mốc so sánh) |
| `frozen_llm_2B_s0` | LLM frozen; vision encoder + action head trained / Đóng băng LLM; train phần thị giác + đầu hành động |
| `lora_2B_s0` | LoRA (r 64) on the LLM; vision + action head trained; merged on download / LoRA trên LLM; tự gộp khi tải |

To load another model, type its run name in the **Run** field of section 2, and in section 3 set the checkpoint to
`ft_eval/<run>_final/checkpoints/final_pytorch_model.pt` (press Stop, then Start). Example: compare the same Vietnamese
instruction with `full_2B_s0` and `full_vi_2B_s0`.
Muốn dùng model khác, gõ tên lần chạy vào ô **Run** ở mục 2, và ở mục 3 đổi checkpoint thành
`ft_eval/<run>_final/checkpoints/final_pytorch_model.pt` (bấm Tắt rồi Bật lại). Ví dụ so sánh cùng một câu tiếng Việt
với `full_2B_s0` và `full_vi_2B_s0`.

## Run the demo / Chạy demo

Needs a GPU: a [molab](https://molab.marimo.io) GPU sandbox (tested on an RTX Pro 6000), or a Linux machine with an
NVIDIA GPU, `uv` and `marimo`. Cần GPU: sandbox GPU trên molab (đã thử RTX Pro 6000), hoặc máy Linux có GPU NVIDIA.

1. molab → **Import notebook** → upload `thesis_demo_vi.py` (it carries all the code it needs).
   molab → **Import notebook** → tải lên `thesis_demo_vi.py` (đã chứa sẵn toàn bộ code cần thiết).
2. **Compute** → GPU → **Apply and restart**, then run all cells. / Chọn GPU rồi chạy tất cả các ô.
3. Press **1 Setup**; wait for `SETUP_STARVLA_EVAL_OK` in the Monitor (~25 min, once per sandbox).
   Bấm **1 Setup**; chờ `SETUP_STARVLA_EVAL_OK` ở mục Theo dõi (~25 phút, một lần mỗi sandbox).
4. Section 2: type **your own** Hugging Face token (only while the repo is private), press **2 Download model**, wait
   for `CKPT=` (~3 min). Never paste a token in a chat, a commit or a code cell.
   Mục 2: gõ token Hugging Face **của bạn** (chỉ khi repo còn riêng tư), bấm **2 Download model**, chờ `CKPT=`. Không
   bao giờ dán token vào chat, commit hay ô code.
5. Section 3: press **3 Start demo** (~2-3 min until `ready`), type an instruction, pick a scene, press
   **▶ Run / Chạy**. **Show last video** replays the last episode.
   Mục 3: bấm **3 Start demo** (~2-3 phút đến khi `ready`), gõ lệnh, chọn cảnh, bấm **▶ Run / Chạy**. **Xem video lần
   cuối** để xem lại.

Live view / Khung trực tiếp: front camera | wrist camera | hand path from above (blue = start, orange = now; dot green =
gripper open, magenta = closed; right bar = height). / camera trước | camera cổ tay | đường đi của tay nhìn từ trên.

Try / Thử: `bật bếp lên đi`, `dat cai bat len dia`, `mo ngan keo tren cung, dat cai bat vao`, `mở ngăn kéo giữa`,
`để chai rượu lên giá`.

## Limits / Giới hạn

- Only the ten LIBERO-Goal tasks: many Vietnamese phrasings of them work, new tasks do not ("put the plate in the top
  drawer" fails; only the bowl goes in the drawer during training).
  Chỉ mười task LIBERO-Goal: nhiều cách nói tiếng Việt đều được, task mới thì không ("đặt cái đĩa vào ngăn trên cùng"
  thất bại; lúc train chỉ có cái bát được cho vào ngăn kéo).
- Words unseen in training (e.g. "kệ" for the drawer) may map to the wrong task.
  Từ chưa gặp lúc train (vd "kệ" thay cho ngăn kéo) có thể bị hiểu sang task khác.
- An episode stops early only when the selected scene's own task succeeds; otherwise it runs 300 steps (~40 s).
  Một lượt chỉ dừng sớm khi task gốc của cảnh đã chọn thành công; nếu không thì chạy đủ 300 bước (~40 giây).
