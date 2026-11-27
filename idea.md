* **Tên ý tưởng:** *Cross-Lingual Contrastive Instruction Adapter for Zero-Shot Multilingual VLA*.
* **Cách làm:**
  1. Giữ nguyên 100% mô hình VLA gốc (Freeze weights của OpenVLA hoặc $\pi_{0.5}$).
  2. Huấn luyện một **Instruction Adapter / Projector** siêu nhẹ (chỉ khoảng vài triệu tham số) bằng hàm mất mát **Contrastive Loss (InfoNCE)** dựa trên tập câu lệnh dịch (ví dụ: lấy toàn bộ câu lệnh của LIBERO, BridgeData dịch ra 10 thứ tiếng).
  3. Cắm Adapter này vào trước policy của robot.
* **Điểm mạnh để viết paper:**
  * Không tốn GPU train lại robot policy.
  * Không làm mất kỹ năng vận động (No catastrophic forgetting).
  * Giải quyết được cả điểm yếu "cồng kềnh, tốn bộ nhớ" của bài báo bạn đang đọc (không cần lưu ngân hàng vector $\mathcal{R}$ hay tính Top-K retrieval phức tạp).

#### A. Bài báo nền móng: *Language Conditioned Imitation Learning over Unstructured Data* (Lynch & Sermanet, Robotics: Science and Systems - RSS)
* **Cách làm:** Dùng **Multilingual Universal Sentence Encoder (mUSE)** - một mô hình encoder vốn được huấn luyện bằng **Contrastive Learning trên hàng triệu cặp câu dịch song ngữ**.
* **Kết quả :** Robot chỉ được học điều khiển cánh tay gắp thả bằng **tiếng Anh**, nhưng ngay lập tức có khả năng thực hiện lệnh bằng **16 ngôn ngữ khác nhau** (tiếng Pháp, Đức, Trung, Tây Ban Nha...) ở chế độ Zero-shot mà không cần một dòng dữ liệu robot nào bằng tiếng nước ngoài!

#### B. Bài báo cùng thời điểm: *Beyond English: Uncovering the Multilingual Gap in Vision-Language-Action Models* (Chen et al., arXiv:2606.15714)
* **Giải pháp:** **MPCA (Multilingual Principal Component Alignment)** - dùng PCA để trích xuất không gian con và căn chỉnh vector các ngôn ngữ về phía vector tiếng Anh khi fine-tune.
