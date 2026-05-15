# Datathon 2026 - Dự Báo Doanh Thu E-commerce

Dự án phân tích dữ liệu thi đấu, thể hiện kỹ năng data science cốt lõi cho ứng dụng fintech.

## Cấu Trúc Dự Án

### Phần 1: Hiểu Dữ Liệu & Đánh Giá Chất Lượng
Thực hiện data profiling có hệ thống trên 13 file CSV (customers, orders, products, payments, shipments, returns, reviews, promotions, inventory, geography, web traffic, sales). Với mỗi dataset:
- Kiểm tra kích thước, kiểu dữ liệu, số lượng giá trị non-null bằng `.info()` và `.shape`
- Xác thực missing values, duplicates, và tính toàn vẹn của primary key
- Phát hiện giá trị không hợp lệ (ID âm, unknown categories)
- Tạo thống kê mô tả với `.describe()`

**Kỹ năng chính**: Kiểm tra chất lượng dữ liệu với pandas, quy trình validation có hệ thống

### Phần 2: Câu Hỏi Phân Tích Business
Giải quyết 10 bài toán phân tích yêu cầu các thao tác pandas:
- Filtering và grouping operations
- Merge operations trên nhiều bảng
- Tính toán phần trăm và aggregations
- Phân tích thống kê trên dữ liệu categorical và numerical

**Kỹ năng chính**: Thao tác dữ liệu với pandas, các thao tác giống SQL trong Python

### Phần 3: Dự Báo Chuỗi Thời Gian
Xây dựng ensemble model để dự đoán Revenue và COGS hàng ngày:
- **Feature engineering**: Đặc trưng thời gian (month, day_of_week), rolling window aggregations, baseline computations
- **Model**: Ensemble của LightGBM và CatBoost regressors (trọng số 50-50)
- **Validation**: TimeSeriesSplit cross-validation với RMSE metric
- **Preprocessing**: Log transformation, xử lý missing values, feature clipping

**Kỹ năng chính**: scikit-learn pipelines, feature engineering với numpy, ensemble methods, time series validation

## Công Nghệ Sử Dụng
- **Python**: pandas, numpy, scikit-learn
- **ML Libraries**: LightGBM, CatBoost
- **Môi trường**: Jupyter Notebook (Google Colab)

## Files
- `DATATHON.ipynb` - Notebook phân tích chính
- `Đề-thi-Vòng-1.pdf` - Yêu cầu cuộc thi
