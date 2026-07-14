# 🏦 Home Credit - Application Scorecard (A-Score)

Dự án Xây dựng Mô hình Chấm điểm Tín dụng (Credit Scoring) theo tiêu chuẩn Ngân hàng / Tổ chức tín dụng, áp dụng cho phân khúc cho vay tiền mặt (Cash Loans) và thẻ tín dụng (Revolving Loans) của Home Credit.

Mô hình sử dụng sức mạnh của **OptBinning** và thuật toán **Logistic Regression** để mã hóa biến (WOE), tính toán điểm rủi ro, và tự động phân hạng khách hàng (Risk Grading R1-R5) với khả năng diễn giải (Interpretability) 100%. Mọi tiêu chuẩn thống kê như P-value, GINI, KS, và PSI đều vượt qua các bài kiểm tra rủi ro nghiêm ngặt.

## 📊 Kết quả Mô hình (Key Performance Metrics)
Thay vì phải mở code để xem, dưới đây là kết quả kiểm định sức mạnh của Mô hình (Model Validation) đã được tính toán:

- **Diện tích dưới đường cong ROC (AUC - Area Under Curve):**
  - AUC (Train): **74.4%**
  - AUC (Test): **74.45%**
- **Sức mạnh phân loại (Gini Index):**
  - Gini (Train): **48.8%**
  - Gini (Test): **48.9%** 
  *(Chênh lệch < 1%, chứng minh mô hình tuyệt đối không bị Overfitting).*
- **Độ phân tách (KS Statistic):**
  - KS (Train): **36.4%**
  - KS (Test): **36.3%**
  *(KS > 30% thể hiện năng lực bóc tách nợ xấu cực kỳ tốt).*
- **Độ ổn định (Population Stability Index - PSI):**
  - PSI (Out-of-Time): **0.0014**
  *(PSI < 0.1 chứng minh điểm số của mô hình bất tử với sự thay đổi của thời gian).*
- **Kiểm định thống kê (Wald Test / MLE):** Toàn bộ 18 biến đầu vào đều đạt `P-value < 0.05` (có ý nghĩa thống kê 100%, không chứa biến rác).

---

## 🚀 Hướng dẫn Cài đặt & Chạy dự án

### 1. Clone Repository (Tải mã nguồn)
Bạn tải toàn bộ mã nguồn của dự án về máy (local) bằng lệnh sau trong Terminal / Command Prompt:
```bash
git clone https://github.com/thiencung/Application_scoring_model.git
cd Application_scoring_model
```

### 2. Tải Dữ liệu (Download Dataset)
> [!IMPORTANT]  
> Để bảo mật và tối ưu dung lượng Git, dữ liệu gốc (hàng trăm MB) **không được upload** lên kho lưu trữ này. Khung thư mục `data/` trống đã được tạo sẵn để bạn nạp dữ liệu.

Bạn cần tự tải dữ liệu từ Kaggle và đặt vào đúng cấu trúc thư mục của dự án:
1. Truy cập link Kaggle chính thức: [Home Credit Default Risk - Data](https://www.kaggle.com/competitions/home-credit-default-risk/data)
2. Tải toàn bộ các file `.csv` về máy tính của bạn.
3. Giải nén và chép các file `.csv` gốc (ví dụ: `application_train.csv`, `bureau.csv`...) vào thư mục **`data/raw/`** của dự án. 

*Đảm bảo bạn giữ nguyên cấu trúc thư mục sau khi chép dữ liệu:*
```text
Application_scoring_model/
└── data/
    ├── raw/           <-- (Đặt file CSV vừa tải từ Kaggle vào đây)
    ├── processed/     
    └── vintage/       
```

### 3. Cài đặt Thư viện (Dependencies)
Khuyến nghị bạn tạo một môi trường ảo (Virtual Environment) và cài đặt các thư viện lõi chuyên dụng cho Credit Scoring:
```bash
pip install pandas numpy scikit-learn optbinning matplotlib seaborn statsmodels jupyter
```

### 4. Chạy Pipeline Mô hình (Run Notebooks)
Dự án được quy hoạch thành các luồng Notebook độc lập, chạy lần lượt từ trên xuống:
- Bắt đầu với **`notebook/00_data_processing.ipynb`**: Làm sạch, gom bảng, và tiền xử lý dữ liệu gốc.
- Đối với phân khúc vay tiền mặt, mở thư mục **`notebook/cash_loan/`**:
  - Chạy `01_feature_selection.ipynb`: Lọc biến qua 4 màng lọc khắt khe (IV > 0.02, Correlation < 0.75, Business Logic, Stepwise MLE Wald Test).
  - Chạy `02_application_scorecard.ipynb`: Xây dựng Thẻ điểm, phân mốc rủi ro và kiểm định (Gini, KS, PSI).

### 📘 Tài liệu Kỹ thuật (Model Development Document)
Tất cả các thông số, thuật toán, quyết định nghiệp vụ, và chứng minh thống kê được tổng hợp trong báo cáo **`MDD_HomeCredit_CashLoan.md`**. Tài liệu này được biên soạn theo đúng chuẩn Form mẫu đệ trình lên Giám đốc Khối Rủi ro (CRO).