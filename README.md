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

## Model / Model

The demo model `full_vi_2B_s0` is public on Hugging Face, so no token is needed:
[`nvlinh1010/starvla-qwen3vl-2b-libero-goal-vi`](https://huggingface.co/nvlinh1010/starvla-qwen3vl-2b-libero-goal-vi)
(StarVLA QwenOFT = Qwen3-VL-2B + OFT action head, full fine-tune on LIBERO-Goal, seed 0, ~5 GB).
Model của demo `full_vi_2B_s0` đã công khai trên Hugging Face nên không cần token (StarVLA QwenOFT = Qwen3-VL-2B + đầu
hành động OFT, fine-tune toàn bộ trên LIBERO-Goal, seed 0, ~5 GB).

Other runs (`full_2B_s0` English only, `frozen_llm_2B_s0`, `lora_2B_s0`) stay in the private repo `nvlinh1010/thesis-ft`;
with read access, put that repo, the run name and your own token in section 2, and in section 3 set the checkpoint to
`ft_eval/<run>_final/checkpoints/final_pytorch_model.pt` (Stop, then Start).
Các lần chạy khác (`full_2B_s0` chỉ tiếng Anh, `frozen_llm_2B_s0`, `lora_2B_s0`) vẫn ở repo riêng tư
`nvlinh1010/thesis-ft`; nếu có quyền đọc, điền repo đó, tên lần chạy và token của bạn ở mục 2, và ở mục 3 đổi checkpoint
thành `ft_eval/<run>_final/checkpoints/final_pytorch_model.pt` (Tắt rồi Bật lại).

## Run the demo / Chạy demo

Needs a GPU: a [molab](https://molab.marimo.io) GPU sandbox (tested on an RTX Pro 6000), or a Linux machine with an
NVIDIA GPU, `uv` and `marimo`. Cần GPU: sandbox GPU trên molab (đã thử RTX Pro 6000), hoặc máy Linux có GPU NVIDIA.

1. molab → **Import notebook** → upload `thesis_demo_vi.py` (it carries all the code it needs).
   molab → **Import notebook** → tải lên `thesis_demo_vi.py` (đã chứa sẵn toàn bộ code cần thiết).
2. **Compute** → GPU → **Apply and restart**, then run all cells. / Chọn GPU rồi chạy tất cả các ô.
3. Press **1 Setup**; wait for `SETUP_STARVLA_EVAL_OK` in the Monitor (~25 min, once per sandbox).
   Bấm **1 Setup**; chờ `SETUP_STARVLA_EVAL_OK` ở mục Theo dõi (~25 phút, một lần mỗi sandbox).
4. Section 2: keep the defaults, press **2 Download model**, wait for `CKPT=` (~3 min). No token needed.
   Mục 2: giữ nguyên mặc định, bấm **2 Download model**, chờ `CKPT=` (~3 phút). Không cần token.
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
