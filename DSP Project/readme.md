# Đồ án Môn học: Xử lý Tín hiệu Số (PHY10124)
## Đề tài: Chuyển giọng nói thành văn bản (Speech to Text)

---

### 1. Thông tin chung
- **Nhóm thực hiện:** Nhóm 07 – Mực ống
- **Lớp:** 23VLH2
- **Giảng viên hướng dẫn:** ThS. Hứa Thị Hoàng Yến
- **Đơn vị:** Khoa Vật lý – Vật lý Kỹ thuật, Trường ĐH Khoa học Tự nhiên, ĐHQG-HCM

---

### 2. Giới thiệu dự án
Đồ án tập trung nghiên cứu và xây dựng hệ thống chuyển đổi giọng nói thành văn bản, tập trung vào việc tiền xử lý tín hiệu âm thanh nhằm giảm nhiễu trước khi đưa vào mô hình nhận dạng ngôn ngữ.

**Quy trình xử lý chính:**
1. **Tiền xử lý (DSP):** Sử dụng các bộ lọc thông dải (Band-pass filter) và kỹ thuật khử nhiễu (Spectral Gating) để làm sạch tín hiệu.
2. **Nhận dạng (AI):** Sử dụng mô hình `Faster-Whisper Large-v3` để tối ưu hóa việc nhận diện tiếng Việt.
3. **Phân tích:** Đánh giá hiệu quả thông qua chỉ số Word Error Rate (WER).

---

### 3. Kiến trúc hệ thống
Hệ thống bao gồm các bước xử lý theo luồng:
- **Input:** Tín hiệu âm thanh đầu vào.
- **Preprocessing:** - Normalization: Chuẩn hóa biên độ.
    - Band-pass Filter: Lọc tần số hữu ích (80Hz - 7800Hz).
    - Noise Reduction: Loại bỏ tạp âm môi trường.
- **Recognition:** - VAD (Voice Activity Detection): Tách giọng nói.
    - Faster-Whisper: Suy luận văn bản.
- **Output:** Văn bản kết quả.

---

### 4. Kết quả thực nghiệm
Dựa trên kết quả benchmark của nhóm, phương pháp kết hợp lọc thông dải và khử nhiễu quang phổ mang lại độ chính xác cao nhất.

| Phương pháp | Hiệu quả khử nhiễu | Bảo toàn giọng nói |
| :--- | :--- | :--- |
| Original | Không có | Tốt |
| Low-Pass | Trung bình | Kém |
| High-Pass | Trung bình | Trung bình |
| Spectral Subtraction | Cao | Trung bình |
| **Robust Combo** | **Cao** | **Tốt** |

---

### 5. Hướng dẫn cài đặt
Sử dụng pip để cài đặt các thư viện cần thiết:
```bash
pip install faster-whisper noisereduce librosa soundfile jiwer