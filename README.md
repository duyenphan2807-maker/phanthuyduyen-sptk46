# phanthuyduyen-sptk46
# Visual Question Answering (VQA) trên bộ dữ liệu VQA-RAD

## 1. Giới thiệu
Thực nghiệm bài toán Hỏi - Đáp trực quan y khoa (Visual Question Answering) trên tập dữ liệu **VQA-RAD** (tập con câu hỏi đóng `yes`/`no`, chia Train/Test tỷ lệ 80/20 với 239 mẫu kiểm tra).

## 2. Phương pháp & Kết quả thực nghiệm
- **Mô hình 1 (Baseline - Chỉ dùng câu hỏi TF-IDF + Logistic Regression):**
  - Accuracy: `0.6360`
  - F1-score (macro): `0.6358`
- **Mô hình 2 (Đa phương thức - Đặc trưng ảnh ResNet18 + câu hỏi TF-IDF + Logistic Regression):**
  - Accuracy: `0.6904`
  - F1-score (macro): `0.6902`

## 3. Hướng dẫn chạy
Mở file `.ipynb` trên Google Colab, tải bộ dữ liệu VQA-RAD từ Kaggle và chạy lần lượt các ô từ trên xuống dưới.
