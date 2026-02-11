# ⚙️ Hướng Dẫn Cài Đặt & Chạy Thử Nghiệm

Làm theo các bước sau để thiết lập môi trường và chạy mô phỏng huấn luyện.

## 1. Yêu cầu Hệ thống

*   Python 3.8+
*   pip

## 2. Cài đặt Dependencies

Mở terminal và chạy lệnh sau để cài đặt các thư viện cần thiết:

```bash
pip install torch transformers datasets scikit-learn
```
## 3. Clone Repository

Tải toàn bộ mã nguồn về máy:

```bash
git clone https://github.com/ManhPham/The-Bodhi-AI-Project.git
cd The-Bodhi-AI-Project
```
## 4. Chạy Mô phỏng Huấn luyện

Chạy script mô phỏng huấn luyện bằng Python. Script sẽ tự động đọc dữ liệu từ thư mục /data, chia Train/Validation và thực hiện fine-tuning trên mô hình nền (Flan-T5 small):

```bash
python src/training_simulation.py
```
Sau khi chạy thành công, mô hình đã được fine-tune sẽ được lưu vào thư mục checkpoints/ và bạn có thể chạy các bài kiểm tra đánh giá.