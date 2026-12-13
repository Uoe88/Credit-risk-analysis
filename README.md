# 📊 Phân tích rủi ro tín dụng bằng Python

## 📌 Giới thiệu

Dự án thực hiện **Phân tích Khám phá Dữ liệu (Exploratory Data Analysis - EDA)** trên bộ dữ liệu các khoản vay cá nhân nhằm xác định những yếu tố có liên quan đến rủi ro tín dụng và khả năng phát sinh nợ xấu. Thông qua Python và các kỹ thuật trực quan hóa dữ liệu, dự án phân tích đặc điểm khách hàng, đặc điểm khoản vay và lịch sử tín dụng để hỗ trợ đưa ra các khuyến nghị trong hoạt động cấp tín dụng.

---

## 🎯 Mục tiêu

- Phân tích các yếu tố ảnh hưởng đến tỷ lệ nợ xấu.
- Đánh giá mối quan hệ giữa đặc điểm khách hàng và khả năng vỡ nợ.
- Phân tích tác động của các đặc điểm khoản vay đến rủi ro tín dụng.
- Đưa ra các khuyến nghị nhằm hỗ trợ quản lý rủi ro và cải thiện chất lượng danh mục cho vay.

---

## 📂 Bộ dữ liệu

- **Nguồn dữ liệu:** Credit Risk Dataset
- **Quy mô:** Hơn **32.000** hồ sơ vay cá nhân
- **Biến mục tiêu:** `loan_status`
  - `0`: Trả nợ đúng hạn
  - `1`: Nợ xấu

### Các trường dữ liệu chính

| Biến | Mô tả |
|------|------|
| person_age | Tuổi khách hàng |
| person_income | Thu nhập hàng năm |
| person_home_ownership | Loại hình nhà ở |
| person_emp_length | Thâm niên công tác |
| loan_intent | Mục đích vay |
| loan_grade | Xếp hạng tín dụng |
| loan_amnt | Số tiền vay |
| loan_int_rate | Lãi suất |
| loan_percent_income | Tỷ lệ vay trên thu nhập (DTI) |
| cb_person_default_on_file | Lịch sử nợ xấu |
| loan_status | Trạng thái khoản vay |

---

## 🛠️ Công nghệ sử dụng

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google colab

---

## 📁 Cấu trúc dự án

```text
credit-risk-analysis/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── credit_risk_analysis.ipynb
│
└── images/
    ├── 01_loan_intent.png
    ├── 02_loan_grade.png
    ├── 03_home_ownership.png
    ├── 04_dti.png
    ├── 05_default_history.png
    ├── 06_interest_rate_kde.png
    └── 07_loan_amount_boxplot.png
```

---
# 📊 Nội dung phân tích

## I. Đặc điểm khoản vay (Loan Characteristics)

### 1. Mục đích vay

Phân tích khối lượng khoản vay và tỷ lệ nợ xấu theo từng mục đích vay.

![](images/01_loan_intent.png)

---

### 2. Xếp hạng tín dụng

So sánh tỷ lệ nợ xấu giữa các nhóm xếp hạng tín dụng.

![](images/02_loan_grade.png)

---

### 3. Tỷ lệ vay trên thu nhập (DTI)

Đánh giá mối quan hệ giữa tỷ lệ vay trên thu nhập và tỷ lệ nợ xấu.

![](images/04_dti.png)

---

### 4. Phân phối lãi suất

So sánh phân phối lãi suất giữa nhóm trả nợ đúng hạn và nhóm nợ xấu.

![](images/06_interest_rate_kde.png)

---

### 5. Phân bố số tiền vay

So sánh phân bố số tiền vay giữa hai nhóm khách hàng bằng Boxplot.

![](images/03_loan_amount_boxplot.png)

---

## II. Đặc điểm khách hàng (Customer Characteristics)

### 1. Loại hình nhà ở

Đánh giá tỷ lệ nợ xấu theo từng loại hình sở hữu nhà ở.

![](images/07_home_ownership.png)

---

### 2. Lịch sử nợ xấu

Phân tích ảnh hưởng của lịch sử nợ xấu đến khả năng phát sinh nợ xấu.

![](images/05_default_history.png)

---

# 🔍 Kết quả chính

- Tỷ lệ nợ xấu tăng vọt từ 22,0% ở nhóm vay/thu nhập 20–30% lên 68,9% ở nhóm 30–40% và 74,2% ở nhóm >40%.
- Tỷ lệ nợ xấu tăng rõ rệt ở các nhóm xếp hạng tín dụng có mức độ rủi ro cao cho thấy mô hình phân loại đánh giá khá chính xác.
- Khách hàng có lịch sử nợ xấu có khả năng phát sinh nợ xấu cao hơn đáng kể.
- Với các hạng tín dụng rủi ro cao hoặc nhóm khách hàng có hình thức nhà ở kém ổn định hơn — đặc biệt nhóm thuê nhà (RENT) có tỷ lệ nợ xấu 31,6% so với 7,5% ở nhóm sở hữu nhà (OWN)
- Các mục đích như cơ cấu nợ (DEBTCONSOLIDATION — 28,7%), y tế (MEDICAL — 26,8%) và cải tạo nhà (HOMEIMPROVEMENT — 26,1%) ghi nhận tỷ lệ nợ xấu cao hơn đáng kể so với các nhóm như đầu tư/kinh doanh (VENTURE — 14,9%) hay giáo dục (EDUCATION — 17,3%).
- Khách hàng có lịch sử nợ xấu (Y) có tỷ lệ nợ xấu 37,9%, cao gấp hơn hai lần nhóm không có (N — 18,4%).
---

# 💡 Khuyến nghị

- Kiểm soát chặt các hồ sơ có tỷ lệ vay trên thu nhập (DTI) trên 30%: Cần thiết lập ngưỡng cảnh báo khi DTI vượt 30%, yêu cầu đối chiếu kỹ khả năng trả nợ thực tế, giới hạn hạn mức vay tối đa hoặc tăng tỷ lệ vốn tự có/tài sản đảm bảo cho các hồ sơ vượt ngưỡng này.

- Siết quy trình thẩm định theo hạng tín dụng và phân khúc nhà ở rủi ro cao: Áp dụng luồng phê duyệt bổ sung (thẩm định nhiều lớp) cho các hạng tín dụng rủi ro cao và nhóm nhà ở kém ổn định như thuê nhà (RENT — 31,6%) hoặc OTHER (31,1%), so với tỷ lệ 7,5% ở nhóm sở hữu nhà (OWN). Yêu cầu bổ sung chứng từ chứng minh tính ổn định của nguồn thu nhập (hợp đồng lao động, thâm niên, sao kê nhiều kỳ) hoặc điều kiện bảo lãnh trước khi giải ngân.

- Theo dõi sát và phân hóa chính sách theo từng mục đích vay: Theo dõi riêng từng mục đích vay để áp dụng hạn mức, điều kiện hồ sơ và chính sách tín dụng phù hợp thay vì áp dụng đồng nhất. Điều chỉnh chặt điều kiện hồ sơ, hạn mức và mức ưu tiên phê duyệt cho các nhóm rủi ro cao như cơ cấu nợ (28,7%), y tế (26,8%) và cải tạo nhà (26,1%), đồng thời tối ưu giải ngân ở các nhóm an toàn hơn như đầu tư/kinh doanh (14,9%) hay giáo dục (17,3%).

- Đưa lịch sử nợ xấu, loại hình nhà ở và DTI vào tiêu chí chấm điểm rủi ro: Cần tích hợp đầy đủ các biến này cùng mức độ biến động của DTI và tình trạng nhà ở vào thang điểm/mô hình đánh giá rủi ro tín dụng để phân tầng hồ sơ chính xác hơn.

- Đánh giá đồng thời hạn mức vay, lãi suất và mức độ rủi ro: Xây dựng ma trận đối chiếu mức lãi suất, hạn mức vay và tỷ lệ nợ xấu theo từng phân khúc khách hàng trước khi ban hành hoặc điều chỉnh gói vay. Việc này giúp kiểm soát biên độ lãi suất và hạn mức hợp lý, tránh đẩy chi phí vay quá cao lên nhóm khách hàng nhạy cảm với áp lực trả nợ (nơi phân phối lãi suất của nhóm nợ xấu tập trung rõ rệt ở vùng cao hơn).

---

## 👤 Tác giả

**Quách Hải Oanh**


