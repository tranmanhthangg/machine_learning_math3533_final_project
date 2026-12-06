# Phân loại hạt đậu khô — Nhóm 27

Báo cáo giữa kỳ môn MAT3553 về phân loại bảy giống đậu khô dựa trên các đặc trưng đo từ ảnh.

## Thành viên

| Thành viên | Mã sinh viên | Phân công |
|---|---:|---|
| Trần Mạnh Thắng | 24002086 | Trưởng nhóm; tiền xử lý dữ liệu và xây dựng mô hình Gaussian Naive Bayes |
| Chu Đức Toàn | 24002092 | Xây dựng mô hình hồi quy Softmax và mô hình hồi quy tuyến tính từ đầu ra Softmax |
| Phạm Đức Thiện | 24002087 | Phân tích, trực quan hóa dữ liệu và xây dựng mô hình K-NN |

## Dữ liệu và mục tiêu

Dự án sử dụng [Dry Bean Dataset của UCI](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset). Tập dữ liệu có 13.611 mẫu ban đầu, 16 đặc trưng số và 7 lớp. Sau khi loại bỏ 68 dòng trùng, dữ liệu còn 13.543 mẫu.

Nhóm khảo sát dữ liệu, làm sạch và chuẩn hóa, trực quan hóa bằng PCA/LDA, rồi so sánh ba bộ phân loại: K-NN, Gaussian Naive Bayes và Softmax. Thí nghiệm đối chiếu dữ liệu gốc 16 chiều với biểu diễn PCA 4 chiều.

## Cấu trúc thư mục

```text
.
├── .gitignore
├── data/
│   ├── Dry_Bean_Dataset.csv
│   ├── Dry_Bean_Dataset_cleaned.csv
│   ├── Dry_Bean_pca.csv
│   └── Dry_Bean_lda.csv
├── notebooks/
│   ├── tranmanhthang_27_data_processing.ipynb
│   ├── tranmanhthang_27_dimensionality_reduction.ipynb
│   ├── tranmanhthang_27_gaussian_naive_bayes.ipynb
│   ├── tranmanhthang_27_knn.ipynb
│   └── tranmanhthang_27_softmax_classification.ipynb
├── tranmanhthang_27_readme.md
├── tranmanhthang_27_presentation.pdf
└── tranmanhthang_27_report.pdf
```

## Nội dung notebook

1. `tranmanhthang_27_data_processing.ipynb` — khảo sát dữ liệu, kiểm tra chất lượng và tạo tập đã làm sạch.
2. `tranmanhthang_27_dimensionality_reduction.ipynb` — phân tích, trực quan hóa và xuất dữ liệu PCA/LDA.
3. `tranmanhthang_27_knn.ipynb` — phân loại K-NN và đánh giá.
4. `tranmanhthang_27_gaussian_naive_bayes.ipynb` — phân loại Gaussian Naive Bayes và đánh giá.
5. `tranmanhthang_27_softmax_classification.ipynb` — phân loại Softmax, đánh giá và thí nghiệm hồi quy tuyến tính phụ trợ trên xác suất Softmax.

## Thực nghiệm

- Tỷ lệ train:test: 4:1, 7:3 và 6:4; chia phân tầng theo nhãn với `random_state=42`.
- Biểu diễn: dữ liệu gốc chuẩn hóa (16 chiều) và dữ liệu chuẩn hóa rồi chiếu PCA (4 chiều).
- Đánh giá phân loại: Accuracy, Precision, Recall, F1-score và ma trận nhầm lẫn; báo cáo có chỉ số tổng hợp và theo từng lớp.
- Trong từng kịch bản phân loại, scaler và PCA được khớp trên tập train rồi áp dụng lên tập đánh giá để tránh rò rỉ dữ liệu.
- Lưu ý khi đối chiếu kết quả: K-NN và Gaussian Naive Bayes được báo cáo trên tập test, còn Softmax trên tập validation. Vì vậy, bảng so sánh chung có tính tham khảo, chưa phải phép so sánh hoàn toàn đồng nhất.
- Hồi quy tuyến tính trên xác suất DERMASON do Softmax tạo ra là thí nghiệm bổ sung, không phải bộ phân loại thứ tư.

## Cài đặt và chạy

Cần Python, JupyterLab và các thư viện NumPy, pandas, Matplotlib, Seaborn, scikit-learn:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab
cd notebooks
jupyter lab
```

Chạy notebook tiền xử lý trước; tiếp theo chạy notebook giảm chiều và các notebook phân loại. Các notebook dùng đường dẫn dữ liệu tương đối `../data/`.

## Báo cáo và trình bày

- [Báo cáo PDF](tranmanhthang_27_report.pdf)
- [Slide trình bày PDF](tranmanhthang_27_presentation.pdf)
