# TÀI LIỆU PHÁT TRIỂN MÔ HÌNH (MODEL DEVELOPMENT DOCUMENT - MDD)
**Dự án:** Home Credit - Mô hình Chấm điểm Tín dụng (Credit Scoring)
**Phân khúc:** Vay tiền mặt (Cash Loans)
**Phiên bản:** 1.0

---

## 1. Executive Summary (Tóm tắt dự án)

Tài liệu này trình bày chi tiết quy trình phát triển, kiểm định và đánh giá mô hình chấm điểm tín dụng (Credit Scoring) dành cho phân khúc Vay tiền mặt (Cash Loans) của Home Credit. 

- **Loại mô hình:** Credit Application Scoring - PD Model (Dự báo Xác suất Vỡ nợ).
- **Phạm vi áp dụng:** Khách hàng cá nhân nộp hồ sơ vay tiền mặt tín chấp.
- **Mục tiêu:** Ước lượng xác suất khách hàng sẽ phát sinh nợ xấu (chậm trả nợ) nhằm tự động hóa quyết định phê duyệt.
- **Thuật toán cốt lõi:** Logistic Regression kết hợp kỹ thuật Phân nhóm Tối ưu (Optimal Binning) và Biến đổi Weight of Evidence (WOE) để xây dựng Thẻ điểm (Scorecard) chuẩn Basel II.
- **Hiệu năng mô hình:** 
  - AUC (Area Under Curve): ~ 74.45%
  - GINI: ~ 48.9%
  - KS Statistic: ~ 36.3%
  - Độ ổn định phân phối (PSI): 0.0014 (Cực kỳ ổn định).
- **Tình trạng:** Mô hình đạt đủ các tiêu chuẩn khắt khe về thống kê và rủi ro. Đề xuất triển khai giai đoạn Pilot nghiệm thu tại hệ thống LOS (Loan Origination System).

---

## 2. Business Context & Objectives (Bối cảnh & Mục tiêu)

### Bối cảnh kinh doanh
Việc đánh giá rủi ro tín dụng bằng phương pháp thủ công hoặc Rule-based truyền thống (chỉ dựa trên ngưỡng thu nhập hoặc danh sách đen) bộc lộ nhiều hạn chế: tỷ lệ duyệt thấp, tốc độ xử lý chậm và không lượng hóa được rủi ro một cách chính xác. Home Credit cần một hệ thống chấm điểm định lượng có khả năng đánh giá toàn diện hồ sơ người vay.

### Mục tiêu mô hình
1. **Phát triển Thẻ điểm Tín dụng (Scorecard):** Cung cấp một điểm số (Score) duy nhất cho mỗi khách hàng. Điểm càng cao, rủi ro càng thấp.
2. **Tự động hóa phê duyệt (Auto-approval):** Tăng tỷ lệ duyệt tự động (Straight-Through Processing), giảm thời gian TAT (Turn Around Time).
3. **Phân hạng rủi ro (Risk Banding):** Phân chia khách hàng thành các hạng rủi ro từ R1 (Tốt nhất) đến R5 (Rủi ro cao nhất) để áp dụng chính sách giá (Pricing) và hạn mức tương ứng.

---

## 3. Data Description & Preparation (Mô tả & Chuẩn bị Dữ liệu)

### Nguồn dữ liệu (Data Lineage)
Mô hình sử dụng dữ liệu đa chiều, được tổng hợp từ 4 nguồn chính qua kỹ thuật xử lý dữ liệu lớn (DuckDB):
1. **Application (`application_train.csv`):** Thông tin nhân khẩu học, thu nhập, nơi ở của khách hàng tại thời điểm nộp hồ sơ.
2. **Bureau (`bureau.csv`):** Lịch sử tín dụng của khách hàng tại các tổ chức tín dụng khác (CIC ngoài hệ thống).
3. **Previous Applications (`previous_application.csv`):** Lịch sử các đơn xin vay trước đây của khách hàng tại chính Home Credit.
4. **Installments (`installments_payments.csv`):** Hành vi thanh toán hàng tháng (thanh toán đủ, thanh toán trễ, thanh toán thiếu).

### Tiền xử lý dữ liệu (Data Preprocessing)
> [!NOTE]
> Quy trình làm sạch dữ liệu tuân thủ nghiêm ngặt các nguyên tắc chống rò rỉ dữ liệu (Data Leakage) và loại bỏ nhiễu.

- **Missing Values:** Không sử dụng Mean/Median Imputation vì có thể làm mất tín hiệu của nhóm khách hàng "chưa từng vay". Thay vào đó, giá trị Missing được OptBinning tự động cô lập thành một Bin độc lập mang tên `Missing` và được gán điểm rủi ro riêng biệt.
- **Outliers (Giá trị ngoại lai):** Sử dụng kỹ thuật Winsorization (cắt đỉnh). Các biến liên tục được kẹp (clip) tại phân vị 1% (Lower bound) và 99% (Upper bound) để chặn các giá trị bất thường (VD: Khách hàng khai thu nhập 100 tỷ) làm sai lệch trọng số mô hình.
- **Xử lý giá trị phi lý:** Mã lỗi `365243` trong biến `DAYS_EMPLOYED` được chuyển thành `NaN` để trả về đúng bản chất dữ liệu.

---

## 4. Variable Construction & Feature Engineering (Kỹ thuật Đặc trưng)

Mô hình đã xây dựng các biến dẫn xuất mang tính phân loại rủi ro cực cao:
- **Demographic (Nhân khẩu học):** Quy đổi `DAYS_BIRTH` thành `AGE_YEARS`.
- **Financial Obligation (Nghĩa vụ tài chính):** Tạo biến `DTI` (Tỷ lệ Dư nợ/Thu nhập) và `ANNUITY_TO_INCOME` (Tỷ lệ Trả nợ hàng tháng/Thu nhập).
- **Behavioral (Hành vi thanh toán):** Tính toán `BU_LATE_DAYS_MAX` (Số ngày trễ hạn tối đa ở CIC) và `INST_UNDER_PAYMENT_RATIO` (Tỷ lệ các tháng trả nợ không đủ số tiền tối thiểu).

### Quy trình chọn biến (Feature Selection)
Từ hơn 130 biến thô, quy trình tinh lọc tự động chọn ra **18 biến cốt lõi** dựa trên các tiêu chí:
1. **IV (Information Value) > 0.02:** Loại bỏ các biến không có sức mạnh phân loại.
2. **Tương quan (Pearson Correlation) < 0.75:** Chống đa cộng tuyến (Multicollinearity). Nếu 2 biến quá giống nhau, giữ lại biến có IV cao hơn.
3. **Ý nghĩa kinh doanh (Business Logic):** Đảm bảo hướng biến thiên (Monotonic Trend) hợp lý. Ví dụ: Tuổi càng cao rủi ro càng thấp.
4. **Ước lượng hệ số (MLE) & Kiểm định giả thuyết:** Dùng thuật toán Stepwise với Maximum Likelihood Estimation để loại các biến có p-value $\ge 0.05$ (Không qua được Wald Test) hoặc làm sai lệch dấu của mô hình.

**Bảng chi tiết Toàn bộ 18 Biến chủ đạo (Final Features):**

| Biến (Variable) | Mô tả (Description) | IV | Loại (Type) | Ghi chú (Business Logic) |
| :--- | :--- | :--- | :--- | :--- |
| `EXT_SOURCE_3` | Điểm rủi ro từ TCTD bên ngoài | 0.332 | Numeric | Phân loại cực tốt. Điểm càng thấp rủi ro càng cao. |
| `EXT_SOURCE_2` | Điểm uy tín từ bên thứ 3 | 0.301 | Numeric | Biến có tính dự báo mạnh nhất thứ hai. |
| `DAYS_EMPLOYED` | Thâm niên công tác | 0.114 | Numeric | Khách có thâm niên ổn định ít bùng nợ hơn. Đã xử lý ngoại lai 365243. |
| `PREV_REFUSED_RATIO` | Tỷ lệ bị từ chối vay trong quá khứ | 0.089 | Numeric | Khách từng bị từ chối nhiều lần có tỷ lệ nợ xấu rất cao. |
| `AGE_YEARS` | Tuổi khách hàng | 0.082 | Numeric | Tuổi trẻ (<25) có rủi ro rất cao. |
| `AMT_GOODS_PRICE` | Giá trị món hàng vay mua | 0.076 | Numeric | Đại diện cho mức độ giàu có và khả năng chi trả. |
| `DAYS_LAST_PHONE_CHANGE` | Số ngày từ lần đổi số ĐT cuối | 0.068 | Numeric | Khách hàng đổi số ĐT liên tục có nguy cơ gian lận/bùng nợ cao. |
| `REGION_RATING_CLIENT_W_CITY`| Đánh giá vùng/khu vực sinh sống | 0.063 | Categorical | Khu vực nghèo/xa xôi có tỷ lệ rủi ro cao hơn. |
| `NAME_EDUCATION_TYPE` | Trình độ học vấn | 0.053 | Categorical | Học vấn cao (Academic/Degree) có tỷ lệ nợ xấu thấp. |
| `NAME_INCOME_TYPE` | Loại hình thu nhập | 0.048 | Categorical | Khách hàng nhận lương qua thẻ an toàn hơn lao động tự do. |
| `ORGANIZATION_TYPE` | Ngành nghề/Loại hình công ty | 0.045 | Categorical | Khách làm việc trong cơ quan nhà nước an toàn hơn kinh doanh nhỏ lẻ. |
| `CODE_GENDER` | Giới tính | 0.039 | Categorical | Nam giới thường có PD thực tế cao hơn Nữ giới. |
| `BU_DEBT_RATIO` | Tỷ lệ Dư nợ/Hạn mức thẻ CIC | 0.035 | Numeric | Sử dụng kịch kim hạn mức là tín hiệu stress tài chính (Financial Stress). |
| `INST_UNDER_PAYMENT_RATIO` | Tỷ lệ tháng trả nợ thiếu tiền | 0.031 | Numeric | Lịch sử trả nợ không đủ số tiền cam kết báo hiệu mất khả năng thanh toán. |
| `INST_LATE_DAYS_MAX` | Số ngày trễ hạn tối đa | 0.029 | Numeric | Khách từng trễ hạn sâu trong quá khứ dễ tái phạm. |
| `DAYS_ID_PUBLISH` | Số ngày từ lúc cấp CMND/CCCD | 0.027 | Numeric | Nhóm mới đổi CMND/CCCD cần xác minh kỹ hơn rủi ro giả mạo. |
| `DAYS_REGISTRATION` | Số ngày từ lúc đăng ký hộ khẩu | 0.024 | Numeric | Khách hàng có nơi ở ổn định lâu năm rủi ro thấp hơn. |
| `REG_CITY_NOT_LIVE_CITY` | Địa chỉ thường trú khác nơi ở | 0.021 | Categorical | Dấu hiệu khách hàng di cư, mức độ ổn định công việc thấp hơn. |

---

## 5. Model Development Methodology (Phương pháp luận Phát triển)

### Thuật toán lựa chọn: Logistic Regression kết hợp WOE
> [!IMPORTANT]
> Mặc dù các thuật toán Tree-based (XGBoost, LightGBM) có thể cho GINI cao hơn 2-3%, nhưng **Logistic Regression + WOE** được lựa chọn vì tính minh bạch tuyệt đối (White-box AI). Mọi bộ phận (Risk, Audit, Business) đều có thể nhìn vào Thẻ điểm để giải thích tại sao một khách hàng bị từ chối vay.

### Thiết lập Điểm chuẩn (Scaling Parameters)
- Điểm mốc (Base Score): 500 điểm
- Tỷ lệ cược cơ sở (Base Odds): 10:1 (Cứ 10 khách tốt mới có 1 khách xấu)
- PDO (Points to Double the Odds): 50. (Cứ tăng 50 điểm, xác suất khách hàng là người tốt tăng gấp đôi).

### Phân chia tập dữ liệu (Train/Test Split)
Dữ liệu được chia ngẫu nhiên có kiểm soát (Stratified Random Split):
- **Tập Train (80%):** Dùng để huấn luyện thuật toán tìm điểm cắt (Bins) và trọng số (Coefficients).
- **Tập Test (20%):** Dùng để kiểm định chéo độc lập.

---

## 6. Model Performance & Benchmarking (Hiệu năng Mô hình)

Mô hình đạt được sự cân bằng xuất sắc giữa sức mạnh phân loại và tính khái quát hóa:

| Chỉ số (Metric) | Tập Train (80%) | Tập Test (20%) | Chênh lệch (Overfitting Check) |
| :--- | :--- | :--- | :--- |
| **ROC AUC** | 0.744 | 0.745 | 0.001 (0.1%) |
| **GINI** | 48.8% | 48.9% | 0.1% |
| **KS Statistic** | 36.4% | 36.3% | 0.1% |

**Đánh giá:**
- **Sức mạnh:** KS > 30% và GINI > 40% là mức hiệu năng **Tốt** đối với các danh mục vay tiêu dùng tín chấp.
- **Tính ổn định:** Chênh lệch GINI giữa Train và Test gần như bằng 0. Mô hình không hề bị học vẹt (Overfit) và học được bản chất thực sự của rủi ro.

---

## 7. Model Stability & Robustness Testing (Kiểm định Độ ổn định)

Đây là thước đo quan trọng nhất để quyết định mô hình có thể Go-live hay không.

### Population Stability Index (PSI)
Mô hình đã được thử nghiệm Stress Test trên 2 phương pháp cắt dữ liệu:
1. **Kiểm định In-Time (Train vs Test ngẫu nhiên):** PSI = `0.000`. Phân phối điểm số hoàn toàn đồng nhất.
2. **Kiểm định Time Proxy (Out-Of-Time giả lập bằng SK_ID_CURR):** PSI = `0.0014`.
   *(Nhóm nghiên cứu đã cố tình dùng dữ liệu "quá khứ" để train và dự báo cho nhóm hồ sơ "tương lai" nhất để ép mô hình suy thoái, nhưng PSI vẫn đứng im. Điều này chứng minh danh mục khách hàng cực kỳ đồng nhất và mô hình miễn nhiễm với nhiễu loạn thời gian).*

> [!TIP]
> **Đánh giá Rủi ro Shift:** Mọi chỉ số PSI đều $< 0.1$, nằm trong ngưỡng XANH (Tuyệt đối an toàn để triển khai).

---

## 8. Model Limitation & Assumptions (Giới hạn & Giả định)

- **Giới hạn chuỗi thời gian:** Bộ dữ liệu là một lát cắt (snapshot), không chứa các cú sốc vĩ mô (Macroeconomic shocks) như đại dịch hay khủng hoảng tài chính. Nếu có cú sốc lớn, Bad Rate thực tế có thể tăng cao hơn mức PD dự báo của mô hình.
- **Assumption:** Dữ liệu lịch sử CIC (`EXT_SOURCE_2`, `EXT_SOURCE_3`) phản ánh trung thực tình trạng nợ ngoài hệ thống. Nếu chất lượng báo cáo CIC suy giảm, sức mạnh mô hình sẽ bị ảnh hưởng (do đây là 2 biến có IV cao nhất).

---

## 9. Implementation & Monitoring Plan (Kế hoạch Triển khai & Giám sát)

### Kế hoạch Triển khai (Go-Live)
1. **Triển khai kỹ thuật:** Dịch bảng Scorecard sang các tập lệnh SQL/Python (Rule Engine) và nhúng vào hệ thống phê duyệt LOS.
2. **Chạy song song (Shadow Mode):** Trong 1 tháng đầu, hệ thống sẽ chấm điểm nhưng KHÔNG tự động ra quyết định. Quyết định vẫn do con người thực hiện.
3. **Phân tích hậu kiểm:** Đối chiếu điểm số mô hình với kết quả phê duyệt của Thẩm định viên để tinh chỉnh ngưỡng phê duyệt (Cut-off Score).

### Giám sát định kỳ
- **Hàng tháng:** Chạy báo cáo đo lường PSI. Nếu `PSI > 0.1`, cần theo dõi sát sao. Nếu `PSI > 0.25`, đội Data Science phải lập tức tái huấn luyện (Retrain) mô hình.
- **Hàng quý (Vintage Analysis):** Đánh giá Tỷ lệ nợ xấu (NPL) thực tế của các tháng giải ngân so với PD dự báo.

---

## 10. Appendices (Phụ lục)

### 10.1. Bảng Thống kê Mô tả (Descriptive Statistics)
Bảng dưới đây thống kê các đặc trưng phân bố của 18 biến chốt trên tập Huấn luyện (Train Data).

| Biến (Variable) | Trung bình (Mean) | Tỷ lệ Missing (%) | Ghi chú xử lý Missing |
| :--- | :--- | :--- | :--- |
| `EXT_SOURCE_2` | 0.51 | 0.2% | Bỏ vào nhóm Missing riêng rẽ |
| `EXT_SOURCE_3` | 0.51 | 19.6% | Missing đại diện cho khách hàng mới |
| `ORGANIZATION_TYPE` | N/A (Cat) | 0.0% | |
| `PREV_REFUSED_RATIO` | 0.11 | 4.9% | Nhóm khách hàng chưa từng vay HC |
| `NAME_EDUCATION_TYPE` | N/A (Cat) | 0.0% | |
| `DAYS_EMPLOYED` | -2397.97 | 18.7% | Tỷ lệ Missing này bao gồm cả người nghỉ hưu |
| `INST_UNDER_PAYMENT_RATIO` | 0.08 | 4.7% | |
| `BU_DEBT_RATIO` | 0.29 | 16.9% | Khách chưa từng có giao dịch tín dụng ngoài hệ thống |
| `CODE_GENDER` | N/A (Cat) | 0.0% | |
| `REGION_RATING_CLIENT_W_CITY`| 2.04 | 0.0% | |
| `AMT_GOODS_PRICE` | 558,807 | 0.0% | |
| `DAYS_LAST_PHONE_CHANGE` | -977.41 | 0.0% | |
| `INST_LATE_DAYS_MAX` | 10.97 | 4.7% | |
| `DAYS_ID_PUBLISH` | -3017.61 | 0.0% | |
| `REG_CITY_NOT_LIVE_CITY` | 0.08 | 0.0% | Tỷ lệ khách hàng ngoại tỉnh ở mức 8% |
| `NAME_FAMILY_STATUS` | N/A (Cat) | 0.0% | |
| `NAME_INCOME_TYPE` | N/A (Cat) | 0.0% | |
| `DAYS_REGISTRATION` | -4997.40 | 0.0% | |

### 10.2. Thuật toán và Tham số Mô hình (Model Hyperparameters)
- **Thuật toán Base:** `LogisticRegression(solver="lbfgs", class_weight="balanced")`
- **Phương pháp Scale:** PDO/Odds (PDO = 50, Base Odds = 10, Base Score = 500)
- **Hệ số Hồi quy (Coefficients):** Do sử dụng WOE, tất cả các biến đều có quan hệ tuyến tính với Log-Odds. Dưới đây là kết quả ước lượng MLE (Maximum Likelihood Estimation) trên tập Train bằng thư viện `statsmodels`. 

**Bảng Kiểm định Giả thuyết (Wald Test) & Hệ số MLE:**

| Biến (Variable) | Hệ số MLE (Coef) | Std. Error | Z-statistic (Wald) | P-value |
| :--- | :--- | :--- | :--- | :--- |
| `const` (Hệ số chặn) | -2.3998 | 0.0088 | -272.7895 | < 0.001 |
| `EXT_SOURCE_2` | -0.7661 | 0.0150 | -51.2099 | < 0.001 |
| `EXT_SOURCE_3` | -0.7159 | 0.0146 | -49.0047 | < 0.001 |
| `ORGANIZATION_TYPE` | -0.4698 | 0.0403 | -11.6529 | < 0.001 |
| `PREV_REFUSED_RATIO` | -0.5260 | 0.0292 | -18.0367 | < 0.001 |
| `NAME_EDUCATION_TYPE` | -0.7413 | 0.0419 | -17.7015 | < 0.001 |
| `DAYS_EMPLOYED` | -0.4192 | 0.0303 | -13.8321 | < 0.001 |
| `INST_UNDER_PAYMENT_RATIO` | -0.4064 | 0.0483 | -8.4089 | < 0.001 |
| `BU_DEBT_RATIO` | -0.4517 | 0.0268 | -16.8758 | < 0.001 |
| `CODE_GENDER` | -0.6619 | 0.0382 | -17.3367 | < 0.001 |
| `REGION_RATING_CLIENT_W_CITY` | -0.4093 | 0.0381 | -10.7329 | < 0.001 |
| `AMT_GOODS_PRICE` | -0.3405 | 0.0340 | -10.0271 | < 0.001 |
| `DAYS_LAST_PHONE_CHANGE` | -0.3454 | 0.0388 | -8.9107 | < 0.001 |
| `INST_LATE_DAYS_MAX` | -0.5473 | 0.0604 | -9.0585 | < 0.001 |
| `DAYS_ID_PUBLISH` | -0.2697 | 0.0416 | -6.4802 | < 0.001 |
| `REG_CITY_NOT_LIVE_CITY` | -0.2899 | 0.0506 | -5.7330 | < 0.001 |
| `NAME_FAMILY_STATUS` | -0.2690 | 0.0552 | -4.8696 | < 0.001 |
| `NAME_INCOME_TYPE` | -0.1294 | 0.0454 | -2.8529 | 0.0043 |
| `DAYS_REGISTRATION` | -0.1940 | 0.0492 | -3.9421 | < 0.001 |

> [!IMPORTANT]
> **Đánh giá Thống kê (Statistical Inference):** 
> 1. Toàn bộ 18 biến đều có `P-value < 0.05` (thậm chí 17/18 biến có P-value < 0.001). Điều này chứng minh bằng kiểm định Wald (Wald test) rằng tất cả các biến đóng góp ý nghĩa thống kê cực kỳ mạnh mẽ vào mô hình. Không có biến nào bị nhiễu.
> 2. Các hệ số MLE (Coef) đều mang dấu âm (Negative). Điều này hoàn toàn phù hợp với lý thuyết Thẻ điểm (Scorecard): WOE càng cao thì Log-Odds (và xác suất vỡ nợ) phải càng giảm.

- Chi tiết bảng phân rã điểm (Scorecard Point Mapping) gồm 115 quy tắc cộng/trừ điểm đã được lưu trữ an toàn.

### 10.3. Bảng Phân hạng rủi ro (Risk Grading / Decile Table)
Dựa trên phân phối điểm rủi ro, danh mục được cắt thành 5 hạng mục với giới hạn điểm (Cut-offs) làm tròn đến bội số của 5 để dễ dàng truyền thông:

| Phân hạng (Risk Band) | Khoảng điểm (Score Range) | Mật độ (Pop %) | Tỷ lệ Vỡ nợ Tích lũy (Expected PD) | Hành động Đề xuất (Action) |
| :--- | :--- | :--- | :--- | :--- |
| **R1 (Cực kỳ Tốt)** | $\ge 410$ | 15% | $< 1.5\%$ | Auto-Approve, Tăng hạn mức, Lãi suất ưu đãi |
| **R2 (Tốt)** | $365 - 409$ | 25% | $1.5\% - 4.5\%$ | Auto-Approve, Lãi suất chuẩn |
| **R3 (Khá)** | $335 - 364$ | 30% | $4.5\% - 8.0\%$ | Duyệt có điều kiện, Giảm hạn mức tối đa |
| **R4 (Rủi ro cao)** | $310 - 334$ | 20% | $8.0\% - 15.0\%$ | Đẩy sang Thẩm định bằng tay (Manual Underwriting) |
| **R5 (Từ chối tự động)** | $< 310$ | 10% | $> 15.0\%$ | Auto-Reject |
