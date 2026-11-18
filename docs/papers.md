# Danh sách tài liệu tham khảo — hướng SmolVLA / VLA

> Cập nhật: 16/11/2026. Mọi bài đã được kiểm tra tồn tại trên arXiv (tên, tác giả, năm lấy trực tiếp từ arXiv API).
> Bấm **📄 PDF** để mở file đã tải trên máy (`papers/<nhóm>/<arxiv-id>_<tên-ngắn>.pdf`). PDF không đẩy lên GitHub, nên trên GitHub hãy dùng link tên bài (arXiv).

**Mức ưu tiên:** ★★★ đọc kỹ ngay · ★★ đọc trong tháng chuẩn bị · ★ tham khảo khi cần

**Lưu ý:** phần lớn bài năm 2025–2026 là **preprint chưa qua bình duyệt**. Kết quả cần đọc với tinh thần phản biện, ưu tiên bài có code công bố.

Cột **Đọc** để em tự đánh dấu: `[ ]` chưa đọc · `[~]` đọc lướt · `[x]` đọc kỹ.

## Lộ trình đọc gợi ý

1. **Tuần 1:** Survey VLA → RT-2 → OpenVLA → Diffusion Policy → Flow Matching → π0
2. **Tuần 2:** SmolVLM → **SmolVLA** → LeRobot → ACT → LIBERO
3. **Tuần 3:** OpenVLA-OFT → VLA-Adapter → LoRA → các bài LoRA cho VLA (đề tài 1)
4. **Tuần 4:** LIBERO-Plus → LIBERO-X → LIBERO-Para (đề tài 2), DP3 → PointVLA (đề tài 3) → chốt hướng

## Khảo sát tổng quan (Surveys)

Thư mục: `papers/00_Surveys/` — 3 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [A Survey on Vision-Language-Action Models for Embodied AI](https://arxiv.org/abs/2405.14093) | [📄 PDF](../papers/00_Surveys/2405.14093_Survey_VLA_Embodied_AI.pdf) | Yueen Ma et al. | 2024 | Tổng quan VLA, đọc đầu tiên để nắm bức tranh chung |
| [ ] | ★★★ | [A Survey on Efficient Vision-Language-Action Models](https://arxiv.org/abs/2510.24795) | [📄 PDF](../papers/00_Surveys/2510.24795_Survey_Efficient_VLA.pdf) | Zhaoshu Yu et al. | 2025 | Tổng quan VLA hiệu quả (nén, tinh chỉnh, suy luận nhanh) — sát đề tài 1 |
| [ ] | ★★ | [Vision-Language-Action in Robotics: A Survey of Datasets, Benchmarks, and Data Engines](https://arxiv.org/abs/2604.23001) | [📄 PDF](../papers/00_Surveys/2604.23001_Survey_VLA_Datasets_Benchmarks.pdf) | Ziyao Wang et al. | 2026 | Tổng quan dataset & benchmark cho VLA |

## SmolVLA & hệ sinh thái LeRobot

Thư mục: `papers/01_SmolVLA_Core/` — 10 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [SmolVLM: Redefining small and efficient multimodal models](https://arxiv.org/abs/2504.05299) | [📄 PDF](../papers/01_SmolVLA_Core/2504.05299_SmolVLM.pdf) | Andrés Marafioti et al. | 2025 | Backbone VLM của SmolVLA |
| [ ] | ★★★ | [SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844) | [📄 PDF](../papers/01_SmolVLA_Core/2506.01844_SmolVLA.pdf) | Mustafa Shukor et al. | 2025 | Bài chính: kiến trúc, dữ liệu cộng đồng, async inference |
| [ ] | ★★★ | [LeRobot: An Open-Source Library for End-to-End Robot Learning](https://arxiv.org/abs/2602.22818) | [📄 PDF](../papers/01_SmolVLA_Core/2602.22818_LeRobot.pdf) | Remi Cadene et al. | 2026 | Thư viện LeRobot dùng để huấn luyện/đánh giá SmolVLA |
| [ ] | ★★ | [SmolVLA-MoE: Sparse Mixture-of-Experts for Efficient Multi-Task Robotic Manipulation](https://arxiv.org/abs/2610.30732) | [📄 PDF](../papers/01_SmolVLA_Core/2610.30732_SmolVLA-MoE.pdf) | Shiyang Zhang et al. | 2026 | Mở rộng SmolVLA bằng Mixture-of-Experts |
| [ ] | ★★ | [Full-Weight VLA Fine-Tuning Without an fp32 Master Copy Silently Erases Most Updates](https://arxiv.org/abs/2610.31859) | [📄 PDF](../papers/01_SmolVLA_Core/2610.31859_FullWeight_FT_fp32_MasterCopy.pdf) | Shubham Singh | 2026 | Lỗi tinh tế khi full fine-tune VLA không có fp32 master — cảnh báo thực nghiệm |
| [ ] | ★★ | [From 12 to 200 Demonstrations: How ACT, Diffusion Policy, SmolVLA and $π_{0.5}$ Scale on a Low-Cost Arm](https://arxiv.org/abs/2610.37170) | [📄 PDF](../papers/01_SmolVLA_Core/2610.37170_ACT_DP_SmolVLA_pi05_Scaling.pdf) | Simon Cowling | 2026 | So sánh ACT/DP/SmolVLA/π0.5 theo số demo (12→200) |
| [ ] | ★★ | [Does Validation Loss Predict Real-Robot Success? Evidence from Four Imitation-Learning Policies on a Low-Cost Arm](https://arxiv.org/abs/2611.00283) | [📄 PDF](../papers/01_SmolVLA_Core/2611.00283_ValLoss_vs_Success.pdf) | Simon Cowling | 2026 | Validation loss có dự đoán success rate không — quan trọng khi chọn checkpoint |
| [ ] | ★ | [Per-Group Error, Not Total MSE: Fine-Tuning Vision-Language-Action Models for 11-DoF Mobile Manipulation](https://arxiv.org/abs/2606.00253) | [📄 PDF](../papers/01_SmolVLA_Core/2606.00253_PerGroup_Error_FT_11DoF.pdf) | Pau Montagut Bofi et al. | 2026 | Fine-tune VLA cho mobile manipulation 11-DoF |
| [ ] | ★ | [!Imperio, smolVLA: The Implications of Data Poisoning on Open Source Robotics](https://arxiv.org/abs/2607.04146) | [📄 PDF](../papers/01_SmolVLA_Core/2607.04146_DataPoisoning_SmolVLA.pdf) | Stefan Bühler et al. | 2026 | Tấn công đầu độc dữ liệu lên SmolVLA (góc an toàn) |
| [ ] | ★ | [ROS2SmolVLA: Enabling Small Vision-Language-Action Models for Integration into Industrial-Grade Lightweight Robots](https://arxiv.org/abs/2608.23320) | [📄 PDF](../papers/01_SmolVLA_Core/2608.23320_ROS2SmolVLA.pdf) | Nils Mandischer et al. | 2026 | Tích hợp SmolVLA với ROS2 |

## Các VLA nền tảng (baseline để so sánh)

Thư mục: `papers/02_Foundation_VLA/` — 10 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) | [📄 PDF](../papers/02_Foundation_VLA/2307.15818_RT-2.pdf) | Anthony Brohan et al. | 2023 | VLA đầu tiên kế thừa tri thức web |
| [ ] | ★★★ | [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) | [📄 PDF](../papers/02_Foundation_VLA/2406.09246_OpenVLA.pdf) | Moo Jin Kim et al. | 2024 | VLA 7B mã nguồn mở — baseline phổ biến nhất |
| [ ] | ★★★ | [$π_0$: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) | [📄 PDF](../papers/02_Foundation_VLA/2410.24164_pi0.pdf) | Kevin Black et al. | 2024 | Flow-matching action expert — SmolVLA kế thừa ý tưởng này |
| [ ] | ★★ | [Octo: An Open-Source Generalist Robot Policy](https://arxiv.org/abs/2405.12213) | [📄 PDF](../papers/02_Foundation_VLA/2405.12213_Octo.pdf) | Octo Model Team et al. | 2024 | Generalist policy mở (transformer + diffusion head) |
| [ ] | ★★ | [RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation](https://arxiv.org/abs/2410.07864) | [📄 PDF](../papers/02_Foundation_VLA/2410.07864_RDT-1B.pdf) | Songming Liu et al. | 2024 | Diffusion foundation model hai tay (em đã chạy trên Kaggle) |
| [ ] | ★★ | [FAST: Efficient Action Tokenization for Vision-Language-Action Models](https://arxiv.org/abs/2501.09747) | [📄 PDF](../papers/02_Foundation_VLA/2501.09747_FAST.pdf) | Karl Pertsch et al. | 2025 | Action tokenization bằng DCT |
| [ ] | ★★ | [$π_{0.5}$: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054) | [📄 PDF](../papers/02_Foundation_VLA/2504.16054_pi0.5.pdf) | Physical Intelligence et al. | 2025 | π0.5: tổng quát hóa thế giới mở |
| [ ] | ★ | [GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734) | [📄 PDF](../papers/02_Foundation_VLA/2503.14734_GR00T_N1.pdf) | NVIDIA et al. | 2025 | Foundation model humanoid của NVIDIA |
| [ ] | ★ | [InstructVLA: Vision-Language-Action Instruction Tuning from Understanding to Manipulation](https://arxiv.org/abs/2507.17520) | [📄 PDF](../papers/02_Foundation_VLA/2507.17520_InstructVLA.pdf) | Shuai Yang et al. | 2025 | Instruction tuning cho VLA |
| [ ] | ★ | [VLA-0: Building State-of-the-Art VLAs with Zero Modification](https://arxiv.org/abs/2510.13054) | [📄 PDF](../papers/02_Foundation_VLA/2510.13054_VLA-0.pdf) | Ankit Goyal et al. | 2025 | VLA không sửa kiến trúc VLM |

## Kiến thức nền: chính sách sinh hành động & LoRA

Thư mục: `papers/03_Policy_Basics/` — 4 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | [📄 PDF](../papers/03_Policy_Basics/2106.09685_LoRA.pdf) | Edward J. Hu et al. | 2021 | Bài gốc LoRA |
| [ ] | ★★★ | [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) | [📄 PDF](../papers/03_Policy_Basics/2210.02747_Flow_Matching.pdf) | Yaron Lipman et al. | 2022 | Nền tảng flow matching (action expert của SmolVLA/π0) |
| [ ] | ★★★ | [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) | [📄 PDF](../papers/03_Policy_Basics/2303.04137_Diffusion_Policy.pdf) | Cheng Chi et al. | 2023 | Nền tảng chính sách sinh hành động bằng diffusion |
| [ ] | ★★★ | [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705) | [📄 PDF](../papers/03_Policy_Basics/2304.13705_ACT_ALOHA.pdf) | Tony Z. Zhao et al. | 2023 | Action Chunking Transformer — baseline trong LeRobot |

## Đề tài 1 — Tinh chỉnh hiệu quả & VLA cỡ nhỏ

Thư mục: `papers/04_Efficient_FineTuning/` — 15 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://arxiv.org/abs/2502.19645) | [📄 PDF](../papers/04_Efficient_FineTuning/2502.19645_OpenVLA-OFT.pdf) | Moo Jin Kim et al. | 2025 | Công thức fine-tune VLA tối ưu tốc độ & success (LIBERO) |
| [ ] | ★★★ | [VLA-Adapter: An Effective Paradigm for Tiny-Scale Vision-Language-Action Model](https://arxiv.org/abs/2509.09372) | [📄 PDF](../papers/04_Efficient_FineTuning/2509.09372_VLA-Adapter.pdf) | Yihao Wang et al. | 2025 | VLA cỡ nhỏ với adapter — đối thủ trực tiếp của SmolVLA |
| [ ] | ★★★ | [On the Efficiency of LoRA Fine-Tuning for Vision-Language-Action Models in Industrial Robotic Manipulation](https://arxiv.org/abs/2607.10172) | [📄 PDF](../papers/04_Efficient_FineTuning/2607.10172_LoRA_Efficiency_Industrial.pdf) | Finn Ferchau et al. | 2026 | Hiệu quả LoRA cho VLA — sát đề tài 1 |
| [ ] | ★★ | [EdgeVLA: Efficient Vision-Language-Action Models](https://arxiv.org/abs/2507.14049) | [📄 PDF](../papers/04_Efficient_FineTuning/2507.14049_EdgeVLA.pdf) | Paweł Budzianowski et al. | 2025 | VLA hiệu quả cho thiết bị biên |
| [ ] | ★★ | [Actions as Language: Fine-Tuning VLMs into VLAs Without Catastrophic Forgetting](https://arxiv.org/abs/2509.22195) | [📄 PDF](../papers/04_Efficient_FineTuning/2509.22195_Actions_as_Language.pdf) | Asher J. Hancock et al. | 2025 | Fine-tune VLM thành VLA không quên kiến thức |
| [ ] | ★★ | [Evo-1: Lightweight Vision-Language-Action Model with Preserved Semantic Alignment](https://arxiv.org/abs/2511.04555) | [📄 PDF](../papers/04_Efficient_FineTuning/2511.04555_Evo-1.pdf) | Tao Lin et al. | 2025 | VLA nhẹ giữ căn chỉnh ngữ nghĩa |
| [ ] | ★★ | [Robust Finetuning of Vision-Language-Action Robot Policies via Parameter Merging](https://arxiv.org/abs/2512.08333) | [📄 PDF](../papers/04_Efficient_FineTuning/2512.08333_Robust_FT_Parameter_Merging.pdf) | Yajat Yadav et al. | 2025 | Fine-tune bền vững bằng trộn tham số |
| [ ] | ★★ | [Towards Accessible Physical AI: LoRA-Based Fine-Tuning of VLA Models for Real-World Robot Control](https://arxiv.org/abs/2512.11921) | [📄 PDF](../papers/04_Efficient_FineTuning/2512.11921_LoRA_Accessible_PhysicalAI.pdf) | Abdullah Yahya Abdullah Omaisan et al. | 2025 | LoRA fine-tune VLA trên robot thật chi phí thấp |
| [ ] | ★★ | [Adaptive Capacity Allocation for Vision Language Action Fine-tuning](https://arxiv.org/abs/2603.07404) | [📄 PDF](../papers/04_Efficient_FineTuning/2603.07404_Adaptive_Capacity_Allocation.pdf) | Donghoon Kim et al. | 2026 | Phân bổ rank/capacity thích nghi khi fine-tune VLA |
| [ ] | ★★ | [VLA-GSE: Boosting Parameter-Efficient Fine-Tuning in VLA with Generalized and Specialized Experts](https://arxiv.org/abs/2605.06175) | [📄 PDF](../papers/04_Efficient_FineTuning/2605.06175_VLA-GSE.pdf) | Yuhua Jiang et al. | 2026 | PEFT với expert tổng quát + chuyên biệt |
| [ ] | ★ | [FLaRe: Achieving Masterful and Adaptive Robot Policies with Large-Scale Reinforcement Learning Fine-Tuning](https://arxiv.org/abs/2409.16578) | [📄 PDF](../papers/04_Efficient_FineTuning/2409.16578_FLaRe.pdf) | Jiaheng Hu et al. | 2024 | RL fine-tune quy mô lớn |
| [ ] | ★ | [ConRFT: A Reinforced Fine-tuning Method for VLA Models via Consistency Policy](https://arxiv.org/abs/2502.05450) | [📄 PDF](../papers/04_Efficient_FineTuning/2502.05450_ConRFT.pdf) | Yuhui Chen et al. | 2025 | RL fine-tune qua consistency policy |
| [ ] | ★ | [CO-RFT: Efficient Fine-Tuning of Vision-Language-Action Models through Chunked Offline Reinforcement Learning](https://arxiv.org/abs/2508.02219) | [📄 PDF](../papers/04_Efficient_FineTuning/2508.02219_CO-RFT.pdf) | Dongchi Huang et al. | 2025 | Fine-tune VLA bằng offline RL theo chunk |
| [ ] | ★ | [XS-VLA: Teaching Tiny Vision-Language-Action Models with Spatial Supervision and Demonstration Conditioning](https://arxiv.org/abs/2607.04171) | [📄 PDF](../papers/04_Efficient_FineTuning/2607.04171_XS-VLA.pdf) | Iok Tong Lei et al. | 2026 | VLA siêu nhỏ với giám sát không gian |
| [ ] | ★ | [Dense to MoE Adaptation for Compact Vision Language Action Policies](https://arxiv.org/abs/2609.16503) | [📄 PDF](../papers/04_Efficient_FineTuning/2609.16503_Dense_to_MoE_Compact_VLA.pdf) | Muchun Niu et al. | 2026 | Chuyển dense → MoE cho VLA gọn |

## Đề tài 2 — Độ bền vững (Robustness) & bất định

Thư mục: `papers/05_Robustness/` — 19 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models](https://arxiv.org/abs/2510.13626) | [📄 PDF](../papers/05_Robustness/2510.13626_LIBERO-Plus.pdf) | Senyu Fei et al. | 2025 | Phân tích robustness VLA theo nhiều loại nhiễu — bài nền cho đề tài 2 |
| [ ] | ★★★ | [LIBERO-X: Robustness Litmus for Vision-Language-Action Models](https://arxiv.org/abs/2602.06556) | [📄 PDF](../papers/05_Robustness/2602.06556_LIBERO-X.pdf) | Guodong Wang et al. | 2026 | Benchmark robustness VLA |
| [ ] | ★★★ | [LIBERO-Para: A Diagnostic Benchmark and Metrics for Paraphrase Robustness in VLA Models](https://arxiv.org/abs/2603.28301) | [📄 PDF](../papers/05_Robustness/2603.28301_LIBERO-Para.pdf) | Chanyoung Kim et al. | 2026 | Robustness với câu lệnh diễn đạt lại |
| [ ] | ★★ | [RobustVLA: On Robustness of Vision-Language-Action Model against Multi-Modal Perturbations](https://arxiv.org/abs/2510.00037) | [📄 PDF](../papers/05_Robustness/2510.00037_RobustVLA_MultiModal.pdf) | Jianing Guo et al. | 2025 | Robustness trước nhiễu đa phương thức |
| [ ] | ★★ | [Do You Know Where Your Camera Is? View-Invariant Policy Learning with Camera Conditioning](https://arxiv.org/abs/2510.02268) | [📄 PDF](../papers/05_Robustness/2510.02268_Camera_Conditioning_ViewInvariant.pdf) | Tianchong Jiang et al. | 2025 | Học policy bất biến góc nhìn |
| [ ] | ★★ | [Enhancing Linguistic Generalization of VLA: Fine-Tuning OpenVLA via Synthetic Instruction Augmentation](https://arxiv.org/abs/2603.16044) | [📄 PDF](../papers/05_Robustness/2603.16044_Synthetic_Instruction_Augmentation.pdf) | Dongik Shin | 2026 | Tăng cường câu lệnh tổng hợp cho OpenVLA |
| [ ] | ★★ | [Lights, Camera, Malfunction: When Illumination Robustness Leaves VLA Models Blind to Color](https://arxiv.org/abs/2607.14698) | [📄 PDF](../papers/05_Robustness/2607.14698_Lights_Camera_Malfunction.pdf) | Marino Watanabe et al. | 2026 | Robustness ánh sáng làm VLA mù màu (có dùng SmolVLA) |
| [ ] | ★★ | [Cross-View Action Consistency for Camera-Robust Vision-Language-Action Policies](https://arxiv.org/abs/2608.06965) | [📄 PDF](../papers/05_Robustness/2608.06965_CrossView_Action_Consistency.pdf) | Bingqi Huang et al. | 2026 | Policy bền vững với thay đổi camera |
| [ ] | ★★ | [LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness of Robotic Foundation Models](https://arxiv.org/abs/2609.24350) | [📄 PDF](../papers/05_Robustness/2609.24350_LIBERO-VPro.pdf) | Huiqiong Li et al. | 2026 | Robustness thị giác vòng kín |
| [ ] | ★★ | [VLA-GAUGE: Systematically Evaluating Generalization and Robustness in Vision-Language-Action Models](https://arxiv.org/abs/2610.16567) | [📄 PDF](../papers/05_Robustness/2610.16567_VLA-GAUGE.pdf) | Jun Xiao et al. | 2026 | Đánh giá hệ thống generalization & robustness |
| [ ] | ★★ | [LIBERO-RIG: A Hardware-Setup Robustness Benchmark for Vision-Language-Action Models](https://arxiv.org/abs/2610.18843) | [📄 PDF](../papers/05_Robustness/2610.18843_LIBERO-RIG.pdf) | Andrea Yaoyun Cui et al. | 2026 | Robustness theo cấu hình phần cứng (camera...) |
| [ ] | ★★ | [LIBERO-Pro2.0: A Benchmark for Evaluating the Robustness of Embodied Foundation Models](https://arxiv.org/abs/2610.24587) | [📄 PDF](../papers/05_Robustness/2610.24587_LIBERO-Pro2.0.pdf) | Xueyang Zhou et al. | 2026 | Benchmark robustness foundation models |
| [ ] | ★ | [Improving Robustness of Vision-Language-Action Models by Restoring Corrupted Visual Inputs](https://arxiv.org/abs/2602.01158) | [📄 PDF](../papers/05_Robustness/2602.01158_Restoring_Corrupted_Visual_Inputs.pdf) | Daniel Yezid Guarnizo Orjuela et al. | 2026 | Phục hồi ảnh hỏng để tăng robustness |
| [ ] | ★ | [Robust Skills, Brittle Grounding: Diagnosing Restricted Generalization in Vision-Language Action Policies via Multi-Object Picking](https://arxiv.org/abs/2602.24143) | [📄 PDF](../papers/05_Robustness/2602.24143_Robust_Skills_Brittle_Grounding.pdf) | David Emukpere et al. | 2026 | Chẩn đoán lỗi grounding khi gắp nhiều vật |
| [ ] | ★ | [Red-Teaming Vision-Language-Action Models via Quality Diversity Prompt Generation for Robust Robot Policies](https://arxiv.org/abs/2603.12510) | [📄 PDF](../papers/05_Robustness/2603.12510_RedTeaming_VLA_QD_Prompts.pdf) | Siddharth Srikanth et al. | 2026 | Red-teaming VLA bằng sinh prompt đa dạng |
| [ ] | ★ | [StableVLA: Towards Robust Vision-Language-Action Models without Extra Data](https://arxiv.org/abs/2605.18287) | [📄 PDF](../papers/05_Robustness/2605.18287_StableVLA.pdf) | Yiyang Fu et al. | 2026 | Robust không cần thêm dữ liệu |
| [ ] | ★ | [Are Vision-Language-Action Models Robust to One-Step Observation Perturbations?](https://arxiv.org/abs/2609.32550) | [📄 PDF](../papers/05_Robustness/2609.32550_OneStep_Observation_Perturbation.pdf) | Shojiro Yamabe et al. | 2026 | Nhiễu một bước quan sát |
| [ ] | ★ | [Post-hoc Epistemic Uncertainty for Vision-Language-Action Policies](https://arxiv.org/abs/2610.29730) | [📄 PDF](../papers/05_Robustness/2610.29730_PostHoc_Epistemic_Uncertainty.pdf) | Johannes Keller et al. | 2026 | Ước lượng bất định hậu nghiệm cho VLA |
| [ ] | ★ | [RAFT: Reasoning-Aligned Fine-Tuning Improves Robustness of VLA Post-Training](https://arxiv.org/abs/2611.04368) | [📄 PDF](../papers/05_Robustness/2611.04368_RAFT_Reasoning_Aligned_FT.pdf) | Shresth Grover et al. | 2026 | Fine-tune căn chỉnh lập luận tăng robustness |

## Đề tài 3 — VLA + 3D / không gian

Thư mục: `papers/06_3D_Spatial/` — 16 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations](https://arxiv.org/abs/2403.03954) | [📄 PDF](../papers/06_3D_Spatial/2403.03954_3D_Diffusion_Policy_DP3.pdf) | Yanjie Ze et al. | 2024 | Policy dùng point cloud đơn giản — baseline 3D |
| [ ] | ★★★ | [SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model](https://arxiv.org/abs/2501.15830) | [📄 PDF](../papers/06_3D_Spatial/2501.15830_SpatialVLA.pdf) | Delin Qu et al. | 2025 | Biểu diễn không gian cho VLA |
| [ ] | ★★★ | [PointVLA: Injecting the 3D World into Vision-Language-Action Models](https://arxiv.org/abs/2503.07511) | [📄 PDF](../papers/06_3D_Spatial/2503.07511_PointVLA.pdf) | Chengmeng Li et al. | 2025 | Chèn point cloud vào VLA có sẵn — sát đề tài 3 |
| [ ] | ★★ | [3D Diffuser Actor: Policy Diffusion with 3D Scene Representations](https://arxiv.org/abs/2402.10885) | [📄 PDF](../papers/06_3D_Spatial/2402.10885_3D_Diffuser_Actor.pdf) | Tsung-Wei Ke et al. | 2024 | Diffusion policy với biểu diễn cảnh 3D |
| [ ] | ★★ | [3D-VLA: A 3D Vision-Language-Action Generative World Model](https://arxiv.org/abs/2403.09631) | [📄 PDF](../papers/06_3D_Spatial/2403.09631_3D-VLA.pdf) | Haoyu Zhen et al. | 2024 | World model VLA 3D |
| [ ] | ★★ | [3D CAVLA: Leveraging Depth and 3D Context to Generalize Vision Language Action Models for Unseen Tasks](https://arxiv.org/abs/2505.05800) | [📄 PDF](../papers/06_3D_Spatial/2505.05800_3D-CAVLA.pdf) | Vineet Bhat et al. | 2025 | Depth + ngữ cảnh 3D cho tác vụ chưa thấy |
| [ ] | ★★ | [GeoVLA: Empowering 3D Representations in Vision-Language-Action Models](https://arxiv.org/abs/2508.09071) | [📄 PDF](../papers/06_3D_Spatial/2508.09071_GeoVLA.pdf) | Lin Sun et al. | 2025 | Biểu diễn 3D cho VLA |
| [ ] | ★★ | [Spatial Forcing: Implicit Spatial Representation Alignment for Vision-language-action Model](https://arxiv.org/abs/2510.12276) | [📄 PDF](../papers/06_3D_Spatial/2510.12276_Spatial_Forcing.pdf) | Fuhao Li et al. | 2025 | Căn chỉnh biểu diễn không gian ngầm |
| [ ] | ★★ | [DepthVLA: Enhancing Vision-Language-Action Models with Depth-Aware Spatial Reasoning](https://arxiv.org/abs/2510.13375) | [📄 PDF](../papers/06_3D_Spatial/2510.13375_DepthVLA.pdf) | Tianyuan Yuan et al. | 2025 | VLA với lập luận không gian dựa trên depth |
| [ ] | ★★ | [GeoBridge-VLA: Geometry-Aware Residual Adaptation for Vision-Language-Action Models](https://arxiv.org/abs/2610.05026) | [📄 PDF](../papers/06_3D_Spatial/2610.05026_GeoBridge-VLA.pdf) | Hyun Song et al. | 2026 | Adapter residual nhận biết hình học (thử trên SmolVLA) |
| [ ] | ★ | [RoboSpatial: Teaching Spatial Understanding to 2D and 3D Vision-Language Models for Robotics](https://arxiv.org/abs/2411.16537) | [📄 PDF](../papers/06_3D_Spatial/2411.16537_RoboSpatial.pdf) | Chan Hee Song et al. | 2024 | Dạy hiểu không gian cho VLM 2D/3D |
| [ ] | ★ | [Evo-0: Vision-Language-Action Model with Implicit Spatial Understanding](https://arxiv.org/abs/2507.00416) | [📄 PDF](../papers/06_3D_Spatial/2507.00416_Evo-0.pdf) | Tao Lin et al. | 2025 | Hiểu không gian ngầm |
| [ ] | ★ | [OccVLA: Vision-Language-Action Model with Implicit 3D Occupancy Supervision](https://arxiv.org/abs/2509.05578) | [📄 PDF](../papers/06_3D_Spatial/2509.05578_OccVLA.pdf) | Ruixun Liu et al. | 2025 | Giám sát occupancy 3D ngầm |
| [ ] | ★ | [GeoAware-VLA: Implicit Geometry Aware Vision-Language-Action Model](https://arxiv.org/abs/2509.14117) | [📄 PDF](../papers/06_3D_Spatial/2509.14117_GeoAware-VLA.pdf) | Ali Abouzeid et al. | 2025 | VLA nhận biết hình học ngầm |
| [ ] | ★ | [Evo-Depth: A Lightweight Depth-Enhanced Vision-Language-Action Model](https://arxiv.org/abs/2605.14950) | [📄 PDF](../papers/06_3D_Spatial/2605.14950_Evo-Depth.pdf) | Tao Lin et al. | 2026 | VLA nhẹ tăng cường depth |
| [ ] | ★ | [3DVLA: Enhancing Vision-Language-Action Models via 3D Spatial and Instance Understanding](https://arxiv.org/abs/2605.29416) | [📄 PDF](../papers/06_3D_Spatial/2605.29416_3DVLA.pdf) | Zhongyu Xia et al. | 2026 | VLA với hiểu biết 3D & instance |

## Benchmark & môi trường mô phỏng

Thư mục: `papers/07_Benchmarks_Sim/` — 5 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★★★ | [LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://arxiv.org/abs/2306.03310) | [📄 PDF](../papers/07_Benchmarks_Sim/2306.03310_LIBERO.pdf) | Bo Liu et al. | 2023 | Benchmark chính để fine-tune & đánh giá SmolVLA |
| [ ] | ★★ | [Evaluating Real-World Robot Manipulation Policies in Simulation](https://arxiv.org/abs/2405.05941) | [📄 PDF](../papers/07_Benchmarks_Sim/2405.05941_SimplerEnv.pdf) | Xuanlin Li et al. | 2024 | Đánh giá policy thật trong mô phỏng |
| [ ] | ★★ | [ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI](https://arxiv.org/abs/2410.00425) | [📄 PDF](../papers/07_Benchmarks_Sim/2410.00425_ManiSkill3.pdf) | Stone Tao et al. | 2024 | Mô phỏng GPU song song, có RGB-D/point cloud |
| [ ] | ★ | [RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots](https://arxiv.org/abs/2406.02523) | [📄 PDF](../papers/07_Benchmarks_Sim/2406.02523_RoboCasa.pdf) | Soroush Nasiriany et al. | 2024 | Mô phỏng tác vụ gia đình quy mô lớn |
| [ ] | ★ | [MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO?](https://arxiv.org/abs/2609.03715) | [📄 PDF](../papers/07_Benchmarks_Sim/2609.03715_MINERVA.pdf) | Kohei Sendai et al. | 2026 | Policy nhỏ nhất giải được LIBERO là bao nhiêu |

## Ít liên quan (đã tải trước đó)

Thư mục: `papers/99_Less_Relevant/` — 2 bài

| Đọc | Ưu tiên | Tên bài báo | PDF | Tác giả | Năm | Ghi chú |
|---|---|---|---|---|---|---|
| [ ] | ★ | [Scene-R1: Video-Grounded Large Language Models for 3D Scene Reasoning with Lightweight Annotations](https://arxiv.org/abs/2506.17545) | [📄 PDF](../papers/99_Less_Relevant/2506.17545_Scene-R1.pdf) | Junjie Wang et al. | 2025 | Lập luận cảnh 3D bằng LLM — ít liên quan trực tiếp |
| [ ] | ★ | [Visual Jigsaw Post-Training Improves MLLMs](https://arxiv.org/abs/2509.25190) | [📄 PDF](../papers/99_Less_Relevant/2509.25190_Visual_Jigsaw.pdf) | Penghao Wu et al. | 2025 | Post-training MLLM — ít liên quan trực tiếp |

**Tổng: 84 bài.**
