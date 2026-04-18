# Phân tích Dữ liệu và Dự báo với PCA, K-Means & XGBoost

Dự án này triển khai một quy trình khoa học dữ liệu (Data Science Pipeline) toàn diện trên bộ dữ liệu chất lượng không khí. Hệ thống kết hợp các kỹ thuật học máy có giám sát và không giám sát để phân tích, phân nhóm và dự báo nồng độ các chất trong môi trường.

---

## Tính năng nổi bật

* **Tiền xử lý dữ liệu:** Tự động xử lý giá trị thiếu (null), làm sạch dữ liệu nhiễu và chuẩn hóa (Scaling) để tối ưu hóa đầu vào cho mô hình.
* **Giảm chiều dữ liệu (PCA):** Áp dụng kỹ thuật *Principal Component Analysis* để nén dữ liệu, giúp tăng tốc độ huấn luyện mà vẫn giữ được thông tin cốt lõi.
* **Phân cụm (K-Means):** Tự động phân nhóm dữ liệu chất lượng không khí dựa trên đặc điểm tương đồng, giúp khám phá các cấu trúc dữ liệu tiềm ẩn.
* **Dự báo hiệu năng cao:** So sánh và triển khai các thuật toán mạnh mẽ như **XGBoost** và **Random Forest** để đạt độ chính xác dự báo tối ưu.

## Công nghệ sử dụng

Dự án sử dụng hệ sinh thái Python chuyên sâu cho khoa học dữ liệu:

| Thư viện | Vai trò |
| :--- | :--- |
| `pandas` & `numpy` | Xử lý cấu trúc dữ liệu và tính toán số học |
| `scikit-learn` | Triển khai PCA, K-Means và các mô hình Baseline |
| `xgboost` | Thuật toán Gradient Boosting chủ đạo cho việc dự báo |
| `matplotlib` & `seaborn` | Trực quan hóa tương quan và kết quả phân tích |

## Cấu trúc Notebook

1. **Data Cleaning:** Loại bỏ các tính năng không cần thiết và xử lý các điểm dữ liệu lỗi.
2. **Exploratory Data Analysis (EDA):** Trực quan hóa phân phối của các chất khí (CO, NOx,...) để hiểu đặc tính dữ liệu.
3. **Dimensionality Reduction:** Thực hiện PCA để giảm độ phức tạp của mô hình.
4. **Clustering:** Tìm số cụm tối ưu và phân nhóm dữ liệu bằng K-Means.
5. **Model Training:** Huấn luyện đồng thời XGBoost, Random Forest và Logistic Regression.
6. **Evaluation:** Đánh giá chi tiết qua Confusion Matrix, Precision, Recall và F1-score.

