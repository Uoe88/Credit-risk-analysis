# 📊 Phân tích Rủi ro Tín dụng bằng Python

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

![](images/07_loan_amount_boxplot.png)

---

## II. Đặc điểm khách hàng (Customer Characteristics)

### 1. Loại hình nhà ở

Đánh giá tỷ lệ nợ xấu theo từng loại hình sở hữu nhà ở.

![](images/03_home_ownership.png)

---

### 2. Lịch sử nợ xấu

Phân tích ảnh hưởng của lịch sử nợ xấu đến khả năng phát sinh nợ xấu.

![](images/05_default_history.png)

---

# 🔍 Kết quả chính

- Tỷ lệ vay trên thu nhập (DTI) càng cao thì tỷ lệ nợ xấu càng có xu hướng tăng.
- Tỷ lệ nợ xấu tăng rõ rệt ở các nhóm xếp hạng tín dụng có mức độ rủi ro cao.
- Khách hàng có lịch sử nợ xấu có khả năng phát sinh nợ xấu cao hơn đáng kể.
- Nhóm khách hàng nợ xấu thường có lãi suất vay cao hơn nhóm trả nợ đúng hạn.
- Nhóm nợ xấu có xu hướng vay số tiền lớn hơn so với nhóm còn lại.

---

# 💡 Khuyến nghị

- Tăng cường kiểm soát các hồ sơ có tỷ lệ vay trên thu nhập (DTI) cao.
- Áp dụng quy trình thẩm định chặt chẽ hơn đối với các hạng tín dụng có rủi ro cao.
- Theo dõi sát các mục đích vay có tỷ lệ nợ xấu cao để điều chỉnh chính sách cấp tín dụng.
- Sử dụng lịch sử nợ xấu như một tiêu chí quan trọng trong mô hình chấm điểm tín dụng.
- Đánh giá đồng thời hạn mức vay và lãi suất nhằm cân bằng giữa tăng trưởng tín dụng và kiểm soát rủi ro.

---

# 🚀 Hướng phát triển

- Xây dựng mô hình Machine Learning dự đoán khả năng vỡ nợ.
- Phát triển Dashboard tương tác bằng Streamlit hoặc Dash.
- Đánh giá mức độ ảnh hưởng của các biến bằng các mô hình học máy.
- So sánh hiệu quả giữa nhiều thuật toán phân loại khác nhau.

---

## 👤 Tác giả

**Quách Hải Oanh**

**Data Analyst Portfolio**
