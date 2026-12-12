
# Phân tích và dự đoán khách hàng rời bỏ dịch vụ viễn thông
*Telecom Customer Churn Analysis & Prediction*

## 1. Tổng quan dự án

Khách hàng rời bỏ dịch vụ (Customer Churn) là một trong những vấn đề kinh doanh của doanh nghiệp viễn thông. Khi khách hàng ngừng sử dụng dịch vụ, doanh nghiệp mất đi nguồn doanh thu định kỳ và có thể phát sinh thêm chi phí để tìm kiếm khách hàng thay thế.

Dự án sử dụng dữ liệu khách hàng viễn thông để phân tích hành vi, đặc điểm sử dụng dịch vụ và các yếu tố có liên quan đến khả năng khách hàng rời bỏ doanh nghiệp.

Thông qua phân tích dữ liệu khám phá (Exploratory Data Analysis) và học máy (Machine Learning), dự án thực hiện so sánh 12 mô hình phân loại, lựa chọn mô hình dự đoán và xây dựng phương pháp phân nhóm khách hàng theo mức độ rủi ro.

XGBoost được lựa chọn dựa trên kết quả F1-score cao nhất trong bảng so sánh mô hình, đạt 63,89%, Recall đạt 78,44% và ROC-AUC đạt 84,64%.

Kết quả dự đoán được sử dụng làm cơ sở đề xuất các phương án chăm sóc và giữ chân khách hàng (Customer Retention).

### Kết quả tổng quan

| Chỉ tiêu | Kết quả |
|---|---:|
| Số bản ghi ban đầu | 7.043 |
| Số thuộc tính ban đầu | 21 |
| Số bản ghi sau bước xử lý giá trị thiếu | 7.032 |
| Số mô hình được so sánh | 12 |
| Mô hình được lựa chọn | XGBoost |
| Accuracy | 76,53% |
| F1-score | 63,89% |
| Recall | 78,44% |
| Precision | 53,89% |
| ROC-AUC | 84,64% |

**Loại dự án:** Dự án học thuật theo nhóm.

**Lĩnh vực:** Business Analytics, Business Intelligence, Customer Analytics, Machine Learning.

**Bài toán:** Phân loại nhị phân (Binary Classification).

Các kết quả được ghi nhận trong quá trình thực nghiệm trên bộ dữ liệu nghiên cứu. Dự án chưa được triển khai tại doanh nghiệp viễn thông thực tế.

---

## 2. Mục lục

- [Bối cảnh kinh doanh](#3-bối-cảnh-kinh-doanh)
- [Phát biểu bài toán](#4-phát-biểu-bài-toán)
- [Mục tiêu dự án](#5-mục-tiêu-dự-án)
- [Phạm vi dự án](#6-phạm-vi-dự-án)
- [Mô tả bộ dữ liệu](#7-mô-tả-bộ-dữ-liệu)
- [Công nghệ sử dụng](#8-công-nghệ-sử-dụng)
- [Quy trình thực hiện](#9-quy-trình-thực-hiện)
- [Tiền xử lý dữ liệu](#10-tiền-xử-lý-dữ-liệu)
- [Phân tích dữ liệu khám phá](#11-phân-tích-dữ-liệu-khám-phá)
- [Xây dựng mô hình học máy](#12-xây-dựng-mô-hình-học-máy)
- [Phương pháp đánh giá mô hình](#13-phương-pháp-đánh-giá-mô-hình)
- [Kết quả thực nghiệm](#14-kết-quả-thực-nghiệm)
- [Lựa chọn mô hình](#15-lựa-chọn-mô-hình)
- [Dự đoán khách hàng rời bỏ](#16-dự-đoán-khách-hàng-rời-bỏ)
- [Phân nhóm rủi ro khách hàng](#17-phân-nhóm-rủi-ro-khách-hàng)
- [Phát hiện từ góc độ kinh doanh](#18-phát-hiện-từ-góc-độ-kinh-doanh)
- [Đề xuất giải pháp kinh doanh](#19-đề-xuất-giải-pháp-kinh-doanh)
- [Quy trình nghiệp vụ đề xuất](#20-quy-trình-nghiệp-vụ-đề-xuất)
- [Các bên liên quan](#21-các-bên-liên-quan)
- [Quy tắc nghiệp vụ](#22-quy-tắc-nghiệp-vụ)
- [Chỉ số đánh giá hiệu quả kinh doanh](#23-chỉ-số-đánh-giá-hiệu-quả-kinh-doanh)
- [Cấu trúc repository](#24-cấu-trúc-repository)
- [Hướng dẫn sử dụng](#25-hướng-dẫn-sử-dụng)
- [Hạn chế của dự án](#26-hạn-chế-của-dự-án)
- [Định hướng phát triển](#27-định-hướng-phát-triển)
- [Kết quả đạt được](#28-kết-quả-đạt-được)
- [Thông tin tác giả](#29-thông-tin-tác-giả)

---

## 3. Bối cảnh kinh doanh

Doanh nghiệp viễn thông thường hoạt động theo mô hình cung cấp dịch vụ thuê bao. Khách hàng thanh toán định kỳ để sử dụng các dịch vụ như Internet, điện thoại, truyền hình và các dịch vụ bổ sung.

Doanh thu của doanh nghiệp phụ thuộc một phần vào số lượng khách hàng đang sử dụng dịch vụ, mức phí thuê bao và thời gian duy trì hợp đồng.

Khi khách hàng rời bỏ dịch vụ, doanh nghiệp có thể gặp các vấn đề:

- Suy giảm doanh thu định kỳ.
- Giảm số lượng khách hàng đang hoạt động.
- Phát sinh chi phí tìm kiếm khách hàng mới.
- Giảm giá trị vòng đời khách hàng.
- Khó khăn trong việc lập kế hoạch doanh thu.
- Tăng áp lực đối với bộ phận chăm sóc khách hàng.

Doanh nghiệp có thể lưu trữ nhiều thông tin về khách hàng, bao gồm lịch sử sử dụng dịch vụ, loại hợp đồng, phương thức thanh toán và các khoản phí.

Tuy nhiên, việc kiểm tra thủ công từng hồ sơ khách hàng trở nên khó khăn khi số lượng thuê bao tăng lên.

Phân tích dữ liệu và mô hình dự đoán có thể hỗ trợ doanh nghiệp xác định những nhóm khách hàng cần được xem xét trước, từ đó phân bổ nguồn lực chăm sóc khách hàng phù hợp với khả năng vận hành.

## 4. Phát biểu bài toán

### 4.1. Bài toán kinh doanh

Làm thế nào để doanh nghiệp viễn thông nhận diện những khách hàng có nguy cơ rời bỏ dịch vụ dựa trên dữ liệu hiện có?

Sau khi xác định được nhóm khách hàng có nguy cơ, doanh nghiệp cần xem xét các phương án chăm sóc phù hợp với nhu cầu khách hàng, chi phí thực hiện và nguồn lực hiện có.

### 4.2. Bài toán phân tích dữ liệu

Dựa trên dữ liệu lịch sử, xác định những đặc điểm có liên quan đến hành vi rời bỏ dịch vụ.

Các nhóm thông tin được xem xét bao gồm:

- Đặc điểm nhân khẩu học.
- Thời gian sử dụng dịch vụ.
- Loại hợp đồng.
- Các dịch vụ đã đăng ký.
- Phương thức thanh toán.
- Chi phí sử dụng dịch vụ.

### 4.3. Bài toán học máy

Xây dựng mô hình phân loại nhị phân để dự đoán khách hàng thuộc một trong hai nhóm:

| Giá trị | Ý nghĩa |
|---|---|
| 0 | Khách hàng không rời bỏ dịch vụ |
| 1 | Khách hàng rời bỏ dịch vụ |

Mô hình sử dụng các thuộc tính khách hàng làm dữ liệu đầu vào và trả về điểm dự đoán churn cùng kết quả phân loại.

### 4.4. Câu hỏi nghiên cứu

1. Tỷ lệ khách hàng rời bỏ trong bộ dữ liệu là bao nhiêu?
2. Loại hợp đồng có liên quan như thế nào đến hành vi rời bỏ?
3. Khách hàng mới và khách hàng lâu năm có đặc điểm churn khác nhau hay không?
4. Chi phí sử dụng dịch vụ có liên quan đến churn như thế nào?
5. Các dịch vụ hỗ trợ kỹ thuật và bảo mật có liên quan đến khả năng duy trì thuê bao hay không?
6. Mô hình học máy nào đạt kết quả phù hợp với bài toán?
7. Kết quả dự đoán có thể hỗ trợ quy trình chăm sóc khách hàng như thế nào?

---

## 5. Mục tiêu dự án

### 5.1. Mục tiêu kinh doanh

- Xác định các nhóm khách hàng có tỷ lệ rời bỏ cao.
- Phân tích những đặc điểm có liên quan đến hành vi churn.
- Hỗ trợ xác định khách hàng cần được ưu tiên xem xét.
- Đề xuất phương án chăm sóc khách hàng dựa trên kết quả phân tích.
- Xây dựng cơ sở cho việc đánh giá các chương trình giữ chân khách hàng trong tương lai.

### 5.2. Mục tiêu phân tích

- Kiểm tra chất lượng dữ liệu khách hàng.
- Xử lý dữ liệu thiếu và dữ liệu không hợp lệ.
- Chuẩn hóa dữ liệu phục vụ phân tích.
- Phân tích phân phối và mối quan hệ giữa các thuộc tính.
- Xác định sự mất cân bằng của biến mục tiêu.
- So sánh hiệu suất của các mô hình phân loại.

### 5.3. Mục tiêu kỹ thuật

- Xây dựng quy trình tiền xử lý dữ liệu.
- Huấn luyện và đánh giá 12 mô hình học máy.
- Lựa chọn mô hình dựa trên các chỉ số đánh giá.
- Lưu trữ mô hình sau khi huấn luyện.
- Xây dựng chức năng dự đoán cho từng khách hàng.
- Xây dựng chức năng dự đoán hàng loạt từ file CSV.
- Phân loại khách hàng theo mức độ rủi ro.
- Xuất kết quả phục vụ báo cáo và phân tích tiếp theo.

---

## 6. Phạm vi dự án

### 6.1. Trong phạm vi (In Scope)

- Phân tích dữ liệu khách hàng lịch sử.
- Làm sạch và tiền xử lý dữ liệu.
- Phân tích dữ liệu khám phá.
- Mã hóa các biến phân loại.
- Chuẩn hóa dữ liệu.
- Xử lý mất cân bằng dữ liệu huấn luyện.
- Huấn luyện và so sánh mô hình.
- Đánh giá kết quả dự đoán.
- Dự đoán khách hàng đơn lẻ và hàng loạt.
- Phân nhóm khách hàng theo rủi ro.
- Đề xuất giải pháp giữ chân khách hàng.

### 6.2. Ngoài phạm vi (Out of Scope)

- Tích hợp với hệ thống CRM thực tế.
- Thu thập dữ liệu khách hàng theo thời gian thực.
- Tự động triển khai chiến dịch marketing.
- Triển khai mô hình trên môi trường production.
- Đo lường doanh thu thực tế thu hồi từ các chiến dịch giữ chân.
- Kiểm chứng hiệu quả của các giải pháp kinh doanh tại doanh nghiệp.

---

## 7. Mô tả bộ dữ liệu

### 7.1. Thông tin tổng quan

Dự án sử dụng bộ dữ liệu Telco Customer Churn.

Tên file:

`WA_Fn-UseC_-Telco-Customer-Churn.csv`

| Đặc điểm | Giá trị |
|---|---:|
| Số khách hàng ban đầu | 7.043 |
| Số thuộc tính | 21 |
| Khách hàng rời bỏ | 1.869 |
| Khách hàng không rời bỏ | 5.174 |
| Tỷ lệ churn ban đầu | 26,54% |
| Bản ghi có TotalCharges không hợp lệ | 11 |
| Số bản ghi sau bước xử lý giá trị thiếu | 7.032 |
| Biến mục tiêu | Churn |

Sau khi xử lý 11 bản ghi có giá trị TotalCharges không hợp lệ, bộ dữ liệu còn 7.032 bản ghi.

Số lượng dữ liệu cuối cùng dùng để huấn luyện có thể thay đổi sau bước xử lý trùng lặp và các thao tác tiền xử lý tiếp theo.

### 7.2. Từ điển dữ liệu (Data Dictionary)

| Thuộc tính | Mô tả |
|---|---|
| customerID | Mã định danh khách hàng |
| gender | Giới tính |
| SeniorCitizen | Khách hàng thuộc nhóm người cao tuổi |
| Partner | Tình trạng có bạn đời |
| Dependents | Tình trạng có người phụ thuộc |
| tenure | Số tháng sử dụng dịch vụ |
| PhoneService | Trạng thái đăng ký dịch vụ điện thoại |
| MultipleLines | Trạng thái sử dụng nhiều đường dây điện thoại |
| InternetService | Loại dịch vụ Internet |
| OnlineSecurity | Dịch vụ bảo mật trực tuyến |
| OnlineBackup | Dịch vụ sao lưu trực tuyến |
| DeviceProtection | Dịch vụ bảo vệ thiết bị |
| TechSupport | Dịch vụ hỗ trợ kỹ thuật |
| StreamingTV | Dịch vụ truyền hình trực tuyến |
| StreamingMovies | Dịch vụ xem phim trực tuyến |
| Contract | Loại hợp đồng |
| PaperlessBilling | Trạng thái sử dụng hóa đơn điện tử |
| PaymentMethod | Phương thức thanh toán |
| MonthlyCharges | Chi phí sử dụng dịch vụ hàng tháng |
| TotalCharges | Tổng chi phí sử dụng dịch vụ được ghi nhận |
| Churn | Trạng thái rời bỏ dịch vụ |

### 7.3. Phân nhóm thuộc tính

#### Thông tin nhân khẩu học

- gender
- SeniorCitizen
- Partner
- Dependents

#### Thông tin quan hệ khách hàng

- tenure
- Contract

#### Thông tin sử dụng dịch vụ

- PhoneService
- MultipleLines
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies

#### Thông tin thanh toán

- PaperlessBilling
- PaymentMethod
- MonthlyCharges
- TotalCharges

### 7.4. Biến mục tiêu

Biến `Churn` được sử dụng làm biến mục tiêu trong quá trình huấn luyện mô hình.

| Giá trị ban đầu | Giá trị mã hóa | Ý nghĩa |
|---|---:|---|
| No | 0 | Không rời bỏ |
| Yes | 1 | Rời bỏ |

---

## 8. Công nghệ sử dụng

| Công nghệ | Mục đích sử dụng |
|---|---|
| Python | Phân tích dữ liệu và xây dựng mô hình |
| Google Colab | Môi trường thực nghiệm |
| Pandas | Xử lý và biến đổi dữ liệu |
| NumPy | Tính toán số học |
| Matplotlib | Trực quan hóa dữ liệu |
| Seaborn | Phân tích và trực quan hóa thống kê |
| Plotly | Trực quan hóa dữ liệu tương tác |
| Scikit-learn | Tiền xử lý, huấn luyện và đánh giá mô hình |
| Imbalanced-learn | Xử lý mất cân bằng dữ liệu |
| XGBoost | Mô hình phân loại Gradient Boosting |
| LightGBM | Mô hình phân loại Gradient Boosting |
| Optuna | Thực nghiệm tối ưu siêu tham số |
| TensorFlow | Thực nghiệm mạng nơ-ron |
| Keras | Xây dựng mạng nơ-ron |
| Keras Tuner | Thực nghiệm tối ưu mạng nơ-ron |
| SciPy | Phân tích thống kê |
| Statsmodels | Kiểm tra thống kê |
| Missingno | Trực quan hóa dữ liệu thiếu |
| Pickle | Lưu trữ mô hình |

---

## 9. Quy trình thực hiện

Quy trình thực hiện dự án bắt đầu từ việc xác định bài toán kinh doanh, sau đó tiến hành phân tích dữ liệu, xây dựng mô hình và đề xuất phương án sử dụng kết quả dự đoán.

```mermaid
flowchart TD
    A[Xác định bài toán kinh doanh] --> B[Thu thập dữ liệu]
    B --> C[Đánh giá chất lượng dữ liệu]
    C --> D[Làm sạch dữ liệu]
    D --> E[Phân tích dữ liệu khám phá]
    E --> F[Tiền xử lý thuộc tính]
    F --> G[Chia tập Train và Test]
    G --> H[Chuẩn hóa dữ liệu]
    H --> I[Cân bằng tập huấn luyện]
    I --> J[Huấn luyện mô hình]
    J --> K[Đánh giá mô hình]
    K --> L[Lựa chọn mô hình]
    L --> M[Lưu trữ mô hình]
    M --> N[Dự đoán Churn]
    N --> O[Phân nhóm rủi ro]
    O --> P[Đề xuất giải pháp kinh doanh]
```

---

## 10. Tiền xử lý dữ liệu

### 10.1. Kiểm tra chất lượng dữ liệu

Các bước kiểm tra ban đầu bao gồm:

- Kiểm tra kích thước bộ dữ liệu.
- Kiểm tra tên và kiểu dữ liệu của các thuộc tính.
- Kiểm tra dữ liệu thiếu.
- Kiểm tra dữ liệu trùng lặp.
- Kiểm tra phân phối biến định lượng.
- Kiểm tra phân phối biến định tính.
- Kiểm tra phân phối biến mục tiêu.

```python
df.shape
df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
```

Kết quả kiểm tra được sử dụng để xác định các thao tác làm sạch cần thực hiện.

### 10.2. Xử lý dữ liệu thiếu

Thuộc tính `TotalCharges` chứa một số giá trị không thể chuyển đổi trực tiếp sang dạng số.

Tiến hành chuyển đổi kiểu dữ liệu:

```python
df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)
```

Các giá trị không hợp lệ được chuyển thành giá trị thiếu và loại bỏ:

```python
df.dropna(
    subset=["TotalCharges"],
    inplace=True
)
```

Sau bước xử lý này, số lượng bản ghi giảm từ 7.043 xuống 7.032.

### 10.3. Loại bỏ thuộc tính định danh

Thuộc tính `customerID` được sử dụng để định danh khách hàng và không được đưa trực tiếp vào mô hình dự đoán.

```python
df.drop(
    columns=["customerID"],
    inplace=True
)
```

Mã khách hàng vẫn cần được lưu giữ trong quy trình xuất kết quả để xác định đúng đối tượng được dự đoán.

### 10.4. Xử lý dữ liệu trùng lặp

Dữ liệu được kiểm tra và loại bỏ các bản ghi trùng lặp trong quá trình tiền xử lý.

```python
df_dummy = df_dummy.drop_duplicates()
```

Việc loại bỏ mã khách hàng trước khi kiểm tra trùng lặp có thể khiến hai khách hàng khác nhau nhưng có cùng đặc điểm bị xem là bản ghi trùng.

Đây là một điểm cần xem xét khi cải tiến quy trình xử lý dữ liệu.

### 10.5. Mã hóa dữ liệu phân loại

Các mô hình học máy yêu cầu dữ liệu đầu vào dưới dạng số.

Dự án sử dụng One-Hot Encoding cho hai thuộc tính:

- Contract
- PaymentMethod

```python
df_dummy = pd.get_dummies(
    df,
    columns=["Contract", "PaymentMethod"],
    prefix=["Contract", "PaymentMethod"],
    drop_first=True
)
```

Các thuộc tính phân loại còn lại được mã hóa bằng LabelEncoder.

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()
```

Trong phiên bản hiện tại, ánh xạ mã hóa cần được lưu lại để đảm bảo tính nhất quán giữa dữ liệu huấn luyện và dữ liệu dự đoán.

### 10.6. Chia tập dữ liệu

Dữ liệu được chia thành tập huấn luyện và tập kiểm thử theo tỷ lệ 80:20.

```python
x = df_dummy.drop("Churn", axis=1)
y = df_dummy["Churn"]

x_train, x_test, y_train, y_test = train_test_split(
    x,
    y,
    test_size=0.2,
    random_state=100,
    stratify=y
)
```

| Tập dữ liệu | Tỷ lệ |
|---|---:|
| Training set | 80% |
| Testing set | 20% |

Tham số `stratify=y` giúp duy trì tương đối tỷ lệ giữa hai lớp khách hàng trong tập huấn luyện và tập kiểm thử.

### 10.7. Chuẩn hóa dữ liệu

Dự án sử dụng MinMaxScaler để chuẩn hóa các thuộc tính.

```python
from sklearn.preprocessing import MinMaxScaler

scale = MinMaxScaler()

col = x_train.columns

x_train[col] = scale.fit_transform(
    x_train[col]
)

x_test[col] = scale.transform(
    x_test[col]
)
```

Scaler được fit trên tập huấn luyện và sử dụng lại để biến đổi tập kiểm thử.

Phương pháp này giúp giảm ảnh hưởng của sự khác biệt về thang đo giữa các thuộc tính, đặc biệt đối với những thuật toán dựa trên khoảng cách.

### 10.8. Xử lý mất cân bằng dữ liệu

Bộ dữ liệu có sự chênh lệch về số lượng giữa khách hàng rời bỏ và khách hàng không rời bỏ.

Sau bước xử lý giá trị thiếu ban đầu:

| Nhóm khách hàng | Số lượng | Tỷ lệ |
|---|---:|---:|
| Không rời bỏ | 5.163 | 73,42% |
| Rời bỏ | 1.869 | 26,58% |
| Tổng cộng | 7.032 | 100% |

Nếu chỉ dựa vào Accuracy, một mô hình luôn dự đoán khách hàng không rời bỏ vẫn có thể đạt độ chính xác tương đối cao nhưng không phát hiện được khách hàng churn.

Dự án sử dụng RandomOverSampler để tăng số lượng mẫu thuộc lớp thiểu số trong tập huấn luyện.

```python
from imblearn.over_sampling import RandomOverSampler

randOverSample = RandomOverSampler(
    random_state=100
)

Xtrain, ytrain = randOverSample.fit_resample(
    x_train,
    y_train
)
```

Tập kiểm thử không được áp dụng oversampling ở bước này.

---

## 11. Phân tích dữ liệu khám phá

Exploratory Data Analysis (EDA) được thực hiện nhằm tìm hiểu đặc điểm của dữ liệu và xác định những thuộc tính có liên quan đến hành vi rời bỏ dịch vụ.

### 11.1. Phân phối khách hàng rời bỏ

```mermaid
pie showData
    title Phân phối khách hàng sau bước làm sạch ban đầu
    "Không rời bỏ" : 5163
    "Rời bỏ" : 1869
```

Khoảng 26,58% khách hàng trong bộ dữ liệu sau bước xử lý giá trị thiếu thuộc nhóm churn.

Sự chênh lệch giữa hai lớp là cơ sở để sử dụng thêm Precision, Recall và F1-score trong quá trình đánh giá mô hình.

Tỷ lệ này phản ánh phân phối của bộ dữ liệu nghiên cứu, không phải tỷ lệ churn theo tháng hoặc theo năm của một doanh nghiệp thực tế.

### 11.2. Phân tích loại hợp đồng

Bộ dữ liệu bao gồm ba loại hợp đồng:

- Month-to-month: Hợp đồng theo tháng.
- One year: Hợp đồng một năm.
- Two year: Hợp đồng hai năm.

| Loại hợp đồng | Tỷ lệ churn quan sát được |
|---|---:|
| Month-to-month | 42,71% |
| One year | 11,27% |
| Two year | 2,83% |

```mermaid
xychart-beta
    title "Tỷ lệ Churn theo loại hợp đồng"
    x-axis ["Theo tháng", "Một năm", "Hai năm"]
    y-axis "Tỷ lệ Churn (%)" 0 --> 50
    bar [42.71, 11.27, 2.83]
```

Nhóm khách hàng sử dụng hợp đồng theo tháng có tỷ lệ rời bỏ cao hơn đáng kể so với hai nhóm hợp đồng dài hạn.

Kết quả này cho thấy loại hợp đồng là một thuộc tính phù hợp để xem xét khi phân nhóm khách hàng phục vụ các hoạt động giữ chân.

Tuy nhiên, dữ liệu chưa đủ để kết luận rằng việc chuyển khách hàng sang hợp đồng dài hạn sẽ trực tiếp làm giảm churn.

### 11.3. Phân tích thời gian sử dụng dịch vụ

Thuộc tính `tenure` thể hiện số tháng khách hàng đã sử dụng dịch vụ.

Kết quả phân tích ghi nhận mối liên hệ giữa thời gian sử dụng dịch vụ ngắn và hành vi rời bỏ.

Từ góc độ kinh doanh, doanh nghiệp có thể xem xét các chương trình hỗ trợ khách hàng mới trong giai đoạn đầu sử dụng dịch vụ.

Các hoạt động có thể bao gồm hướng dẫn sử dụng, hỗ trợ thanh toán và khảo sát trải nghiệm khách hàng.

### 11.4. Phân tích chi phí hàng tháng

Thuộc tính `MonthlyCharges` thể hiện chi phí sử dụng dịch vụ hàng tháng của khách hàng.

Việc phân tích thuộc tính này giúp xem xét sự khác biệt về chi phí giữa các nhóm khách hàng churn và non-churn.

Chi phí hàng tháng có thể chịu ảnh hưởng của loại gói cước, số lượng dịch vụ đăng ký và nhu cầu sử dụng.

Cần thêm dữ liệu về mức độ hài lòng, giá của đối thủ cạnh tranh và chất lượng dịch vụ để đánh giá nguyên nhân khách hàng rời bỏ liên quan đến giá.

### 11.5. Phân tích tổng chi phí

Thuộc tính `TotalCharges` thể hiện tổng chi phí sử dụng dịch vụ được ghi nhận.

Thuộc tính này có mối liên hệ với thời gian sử dụng dịch vụ và mức phí hàng tháng.

Việc phân tích đồng thời ba thuộc tính `tenure`, `MonthlyCharges` và `TotalCharges` giúp xem xét đặc điểm tài chính của các nhóm khách hàng.

### 11.6. Phân tích dịch vụ Internet

Dữ liệu bao gồm các nhóm khách hàng sử dụng những loại dịch vụ Internet khác nhau.

Phân tích churn theo loại dịch vụ Internet có thể hỗ trợ xác định các nhóm khách hàng cần được nghiên cứu thêm về:

- Chất lượng kết nối.
- Mức giá dịch vụ.
- Trải nghiệm sử dụng.
- Nhu cầu hỗ trợ kỹ thuật.

Bộ dữ liệu hiện tại không cung cấp đủ thông tin để xác nhận những nguyên nhân trên.

### 11.7. Phân tích dịch vụ bảo mật trực tuyến

Thuộc tính `OnlineSecurity` được sử dụng để xem xét sự khác biệt về hành vi churn giữa khách hàng có và không đăng ký dịch vụ bảo mật.

Kết quả phân tích có thể được sử dụng để xác định nhóm khách hàng cần khảo sát thêm về nhu cầu bảo mật và các dịch vụ bổ sung.

### 11.8. Phân tích dịch vụ hỗ trợ kỹ thuật

Thuộc tính `TechSupport` phản ánh tình trạng đăng ký dịch vụ hỗ trợ kỹ thuật.

Khách hàng không đăng ký dịch vụ hỗ trợ kỹ thuật là một nhóm có thể được xem xét trong các hoạt động chăm sóc khách hàng.

Cần nghiên cứu thêm để xác định liệu việc cung cấp hỗ trợ kỹ thuật có tạo ra sự khác biệt thực tế về khả năng duy trì thuê bao hay không.

### 11.9. Phân tích phương thức thanh toán

Các phương thức thanh toán trong bộ dữ liệu bao gồm:

- Electronic check.
- Mailed check.
- Bank transfer (automatic).
- Credit card (automatic).

Phân tích phương thức thanh toán giúp xem xét sự khác biệt giữa các nhóm khách hàng về hành vi churn.

Doanh nghiệp có thể sử dụng kết quả để nghiên cứu thêm về trải nghiệm thanh toán và mức độ thuận tiện của từng phương thức.

### 11.10. Phân tích tương quan

Sau khi mã hóa dữ liệu, dự án xây dựng ma trận tương quan để kiểm tra mối liên hệ giữa các thuộc tính.

```python
sns.heatmap(
    df_dummy.corr(),
    annot=True,
    cmap="YlGnBu"
)
```

Ma trận tương quan hỗ trợ quá trình kiểm tra dữ liệu và nhận diện những thuộc tính cần phân tích sâu hơn.

Hệ số tương quan không chứng minh quan hệ nhân quả. Kết quả cũng phụ thuộc vào phương pháp mã hóa các biến phân loại.

---

## 12. Xây dựng mô hình học máy

Dự án thực hiện so sánh 12 mô hình phân loại.

| STT | Mô hình | Nhóm thuật toán |
|---:|---|---|
| 1 | Logistic Regression | Linear Model |
| 2 | K-Nearest Neighbors | Distance-based |
| 3 | Support Vector Machine | Margin-based |
| 4 | Decision Tree | Tree-based |
| 5 | Random Forest | Ensemble Learning |
| 6 | Gaussian Naive Bayes | Probabilistic |
| 7 | AdaBoost | Boosting |
| 8 | Gradient Boosting | Boosting |
| 9 | XGBoost | Gradient Boosting |
| 10 | LightGBM | Gradient Boosting |
| 11 | Multilayer Perceptron | Neural Network |
| 12 | Voting Classifier | Ensemble Learning |

### 12.1. Logistic Regression

Logistic Regression là mô hình phân loại sử dụng hàm logistic để ước tính khả năng một quan sát thuộc lớp mục tiêu.

Mô hình được sử dụng làm phương án tham chiếu khi so sánh với các thuật toán phức tạp hơn.

### 12.2. K-Nearest Neighbors

KNN thực hiện phân loại dựa trên các điểm dữ liệu gần nhất trong tập huấn luyện.

Hiệu suất của mô hình phụ thuộc vào số lượng láng giềng, phương pháp tính khoảng cách và cách chuẩn hóa dữ liệu.

### 12.3. Support Vector Machine

SVM tìm kiếm ranh giới phân loại giữa các nhóm dữ liệu.

Thông qua các hàm kernel, mô hình có thể biểu diễn những mối quan hệ phi tuyến giữa các thuộc tính.

### 12.4. Decision Tree

Decision Tree thực hiện phân loại thông qua các quy tắc phân chia dữ liệu dựa trên thuộc tính.

Mô hình có cấu trúc dễ quan sát nhưng có thể gặp hiện tượng overfitting nếu cây phát triển quá phức tạp.

### 12.5. Random Forest

Random Forest kết hợp nhiều cây quyết định để đưa ra kết quả phân loại.

Việc tổng hợp dự đoán từ nhiều cây giúp giảm phương sai so với việc sử dụng một cây quyết định đơn lẻ.

### 12.6. Gaussian Naive Bayes

Gaussian Naive Bayes sử dụng các giả định xác suất để thực hiện phân loại.

Mô hình có chi phí tính toán tương đối thấp nhưng phụ thuộc vào các giả định về phân phối và tính độc lập có điều kiện của thuộc tính.

### 12.7. AdaBoost

AdaBoost xây dựng tuần tự nhiều mô hình học yếu.

Các mô hình tiếp theo tập trung nhiều hơn vào những quan sát bị phân loại sai ở các bước trước.

### 12.8. Gradient Boosting

Gradient Boosting xây dựng các mô hình tuần tự nhằm giảm sai số dự đoán.

Hiệu suất phụ thuộc vào số lượng mô hình thành phần, độ phức tạp của cây và tốc độ học.

### 12.9. XGBoost

XGBoost là thuật toán Gradient Boosting có hỗ trợ regularization và nhiều tham số kiểm soát quá trình huấn luyện.

Mô hình có khả năng biểu diễn các mối quan hệ phi tuyến giữa các thuộc tính khách hàng.

XGBoost được lựa chọn cho quy trình dự đoán tiếp theo dựa trên kết quả F1-score ghi nhận trong dự án.

### 12.10. LightGBM

LightGBM là một phương pháp Gradient Boosting dựa trên cây quyết định.

Dự án thực hiện các thử nghiệm LightGBM để so sánh hiệu suất với những mô hình phân loại khác.

### 12.11. Multilayer Perceptron

Multilayer Perceptron là mô hình mạng nơ-ron gồm nhiều lớp.

Mô hình có thể học các mối quan hệ phi tuyến nhưng phụ thuộc vào kiến trúc mạng, dữ liệu đầu vào và các tham số huấn luyện.

### 12.12. Voting Classifier

Voting Classifier kết hợp kết quả dự đoán của nhiều mô hình phân loại.

Mục đích của thử nghiệm là đánh giá liệu việc kết hợp nhiều mô hình có cải thiện kết quả so với từng mô hình riêng lẻ hay không.

---

## 13. Phương pháp đánh giá mô hình

Do dữ liệu có sự mất cân bằng giữa hai lớp, dự án sử dụng nhiều chỉ số đánh giá thay vì chỉ dựa vào Accuracy.

### 13.1. Accuracy

Accuracy đo lường tỷ lệ dự đoán chính xác trên tổng số quan sát.

$$
Accuracy = \frac{TP + TN}{TP + TN + FP + FN}
$$

Chỉ số này phản ánh hiệu suất tổng thể nhưng có thể không thể hiện đầy đủ khả năng nhận diện lớp thiểu số.

### 13.2. Precision

Precision đo lường tỷ lệ khách hàng thực sự churn trong số những khách hàng được mô hình dự đoán là churn.

$$
Precision = \frac{TP}{TP + FP}
$$

Precision thấp có thể khiến doanh nghiệp dành nguồn lực chăm sóc cho nhiều khách hàng không thuộc nhóm churn thực tế.

### 13.3. Recall

Recall đo lường tỷ lệ khách hàng churn thực tế được mô hình phát hiện.

$$
Recall = \frac{TP}{TP + FN}
$$

Recall thấp đồng nghĩa với việc mô hình bỏ sót nhiều khách hàng thuộc nhóm churn.

### 13.4. F1-score

F1-score là trung bình điều hòa giữa Precision và Recall.

$$
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
$$

F1-score được sử dụng làm tiêu chí chính trong quá trình lựa chọn mô hình vì bài toán cần xem xét đồng thời khả năng phát hiện churn và số lượng dự đoán dương tính sai.

### 13.5. ROC-AUC

ROC-AUC đánh giá khả năng phân biệt hai lớp của mô hình trên nhiều ngưỡng phân loại.

Chỉ số càng cao thể hiện khả năng phân biệt hai lớp càng tốt trong điều kiện đánh giá.

ROC-AUC không phải tỷ lệ khách hàng được giữ chân thành công.

### 13.6. Confusion Matrix

| Thực tế / Dự đoán | Không churn | Churn |
|---|---|---|
| Không churn | True Negative | False Positive |
| Churn | False Negative | True Positive |

Ý nghĩa từ góc độ kinh doanh:

- True Positive: Phát hiện đúng khách hàng churn.
- True Negative: Xác định đúng khách hàng không churn.
- False Positive: Cảnh báo nhầm khách hàng không churn.
- False Negative: Bỏ sót khách hàng churn.

False Positive có thể làm phát sinh chi phí chăm sóc không cần thiết.

False Negative có thể khiến doanh nghiệp bỏ lỡ cơ hội tiếp cận khách hàng cần hỗ trợ.

---

## 14. Kết quả thực nghiệm

### 14.1. Bảng so sánh mô hình

| Mô hình | Accuracy | F1-score | ROC-AUC | Recall | Precision |
|---|---:|---:|---:|---:|---:|
| XGBoost | 76,53% | 63,89% | 84,64% | 78,44% | 53,89% |
| AdaBoost | 74,96% | 63,40% | 85,61% | 81,94% | 51,70% |
| SVM | 75,75% | 63,28% | 83,37% | 78,98% | 52,79% |
| Voting Classifier | 75,18% | 63,14% | N/A | N/A | N/A |
| Logistic Regression | 74,96% | 63,09% | 85,10% | 80,86% | 51,72% |
| LightGBM | 76,39% | 62,77% | 83,49% | 75,20% | 53,86% |
| Naive Bayes | 73,25% | 62,46% | 83,14% | 84,10% | 49,68% |
| Random Forest | 79,03% | 61,52% | 83,82% | 63,34% | 59,80% |
| MLP | 74,96% | 61,04% | 81,89% | 74,12% | 51,89% |
| Gradient Boosting | 75,68% | 57,21% | 80,88% | 61,46% | 53,52% |
| KNN | 68,83% | 56,52% | 75,59% | 76,55% | 44,79% |
| Decision Tree | 74,18% | 53,47% | 68,75% | 56,06% | 51,11% |

N/A: Chỉ số không có trong bảng kết quả được ghi nhận.

### 14.2. So sánh theo F1-score

```mermaid
xychart-beta
    title "So sánh F1-score của 12 mô hình"
    x-axis ["XGB", "ADA", "SVM", "Voting", "LR", "LGBM", "NB", "RF", "MLP", "GB", "KNN", "DT"]
    y-axis "F1-score (%)" 0 --> 70
    bar [63.89, 63.40, 63.28, 63.14, 63.09, 62.77, 62.46, 61.52, 61.04, 57.21, 56.52, 53.47]
```

### 14.3. Mô hình có kết quả cao nhất theo từng chỉ số

| Chỉ số | Mô hình | Kết quả |
|---|---|---:|
| Accuracy | Random Forest | 79,03% |
| F1-score | XGBoost | 63,89% |
| ROC-AUC | AdaBoost | 85,61% |
| Recall | Naive Bayes | 84,10% |
| Precision | Random Forest | 59,80% |

Kết quả cho thấy không có mô hình nào đạt giá trị cao nhất ở tất cả các chỉ số.

Việc lựa chọn mô hình cần căn cứ vào mục tiêu sử dụng và chi phí kinh doanh của từng loại sai sót.

---

## 15. Lựa chọn mô hình

### 15.1. Mô hình được lựa chọn: XGBoost

| Chỉ số | Kết quả |
|---|---:|
| Accuracy | 76,53% |
| Precision | 53,89% |
| Recall | 78,44% |
| F1-score | 63,89% |
| ROC-AUC | 84,64% |

### 15.2. Cơ sở lựa chọn

XGBoost đạt F1-score cao nhất trong bảng so sánh 12 mô hình.

Recall đạt 78,44%, tương ứng với khả năng phát hiện khoảng 78 trong số 100 khách hàng churn thực tế theo điều kiện đánh giá đã ghi nhận.

Precision đạt 53,89%, tương ứng với khoảng 54 trong số 100 khách hàng được dự đoán churn thuộc lớp churn thực tế.

Mô hình được lựa chọn vì có kết quả cân bằng giữa Precision và Recall theo tiêu chí F1-score.

### 15.3. So sánh với các phương án thay thế

Random Forest có Accuracy và Precision cao hơn XGBoost nhưng Recall thấp hơn.

Mô hình này có thể được xem xét nếu doanh nghiệp muốn hạn chế số lượng khách hàng bị cảnh báo nhầm.

Naive Bayes có Recall cao nhất nhưng Precision thấp hơn.

Mô hình này có thể phù hợp với trường hợp doanh nghiệp ưu tiên phát hiện nhiều khách hàng churn và chấp nhận số lượng cảnh báo sai cao hơn.

AdaBoost đạt ROC-AUC cao nhất, cho thấy khả năng phân biệt hai lớp tốt theo chỉ số này.

Logistic Regression đạt F1-score tương đối gần XGBoost và có thể là phương án dễ giải thích hơn.

Sự khác biệt về F1-score giữa XGBoost và một số mô hình khác tương đối nhỏ. Cần thực hiện kiểm định bổ sung để đánh giá tính ổn định của kết quả trên dữ liệu độc lập.

---

## 16. Dự đoán khách hàng rời bỏ

### 16.1. Lưu trữ mô hình

Mô hình XGBoost được lưu dưới dạng file Pickle.

Tên file:

`xgboost_churn_model.pkl`

Thông tin được lưu bao gồm:

- Mô hình đã huấn luyện.
- Scaler đã fit.
- Danh sách thuộc tính đầu vào.

Việc lưu trữ cho phép sử dụng lại mô hình mà không cần thực hiện lại toàn bộ quá trình huấn luyện.

### 16.2. Quy trình dự đoán

```mermaid
flowchart TD
    A[Thông tin khách hàng] --> B[Tiền xử lý dữ liệu]
    B --> C[Đồng bộ thuộc tính]
    C --> D[Chuẩn hóa dữ liệu]
    D --> E[Mô hình XGBoost]
    E --> F[Điểm dự đoán Churn]
    F --> G[Ngưỡng phân loại]
    G --> H[Kết quả phân loại]
    F --> I[Phân nhóm rủi ro]
    H --> J[Kết quả dự đoán]
    I --> J
```

### 16.3. Dự đoán từng khách hàng

Hàm `predict_churn()` được xây dựng để tiếp nhận thông tin của một khách hàng.

Ví dụ dữ liệu đầu vào:

```python
customer = {
    "gender": "Female",
    "SeniorCitizen": 0,
    "Partner": "No",
    "Dependents": "No",
    "tenure": 3,
    "PhoneService": "Yes",
    "MultipleLines": "No",
    "InternetService": "Fiber optic",
    "OnlineSecurity": "No",
    "OnlineBackup": "No",
    "DeviceProtection": "No",
    "TechSupport": "No",
    "StreamingTV": "Yes",
    "StreamingMovies": "Yes",
    "Contract": "Month-to-month",
    "PaperlessBilling": "Yes",
    "PaymentMethod": "Electronic check",
    "MonthlyCharges": 85.0,
    "TotalCharges": "255.0"
}
```

Thực hiện dự đoán:

```python
result = predict_churn(
    customer,
    threshold=0.5
)

print(result)
```

Thông tin khách hàng trên là dữ liệu minh họa.

Quy trình mã hóa trong hàm dự đoán cần được điều chỉnh để đảm bảo tính nhất quán với quá trình huấn luyện.

### 16.4. Dự đoán hàng loạt

Hàm `predict_batch()` hỗ trợ xử lý nhiều khách hàng từ file CSV.

```python
result_df = predict_batch(
    DATA_PATH,
    threshold=0.5
)
```

Các thuộc tính đầu ra:

| Thuộc tính | Mô tả |
|---|---|
| customerID | Mã khách hàng |
| churn_probability | Điểm dự đoán churn của mô hình |
| churn_prediction | Kết quả phân loại |
| risk_level | Mức độ rủi ro |

### 16.5. Xuất kết quả

Kết quả dự đoán được xuất ra file:

`churn_predictions.csv`

```python
result_df[output_cols].to_csv(
    "churn_predictions.csv",
    index=False
)
```

Ví dụ cấu trúc dữ liệu đầu ra:

| customerID | churn_probability | churn_prediction | risk_level |
|---|---:|---:|---|
| CUST-001 | 0,82 | 1 | Cao |
| CUST-002 | 0,56 | 1 | Trung bình |
| CUST-003 | 0,18 | 0 | Thấp |

Các bản ghi trong bảng chỉ minh họa cấu trúc đầu ra, không phải kết quả dự đoán thực tế.

---

## 17. Phân nhóm rủi ro khách hàng

### 17.1. Phương pháp phân nhóm

Khách hàng được chia thành ba nhóm dựa trên điểm dự đoán churn.

| Mức độ rủi ro | Điểm dự đoán | Hướng xử lý đề xuất |
|---|---|---|
| Thấp | Dưới 0,40 | Theo dõi định kỳ |
| Trung bình | Từ 0,40 đến dưới 0,70 | Xem xét nhu cầu khách hàng |
| Cao | Từ 0,70 trở lên | Ưu tiên đánh giá và chăm sóc |

Ngưỡng phân loại nhị phân mặc định là 0,50.

Ngưỡng phân nhóm rủi ro và ngưỡng phân loại nhị phân phục vụ hai mục đích khác nhau.

Các ngưỡng trên được thiết lập phục vụ thực nghiệm, chưa được tối ưu dựa trên chi phí chăm sóc khách hàng hoặc hiệu quả của chiến dịch giữ chân.

Hàm dự đoán hàng loạt sử dụng `pd.cut()`, do đó cách xử lý tại các điểm biên cần được đồng bộ với hàm dự đoán từng khách hàng.

### 17.2. Nhóm khách hàng rủi ro thấp

Đề xuất:

- Duy trì hoạt động chăm sóc thông thường.
- Theo dõi thay đổi trong hành vi sử dụng dịch vụ.
- Đánh giá định kỳ khi có dữ liệu mới.

### 17.3. Nhóm khách hàng rủi ro trung bình

Đề xuất:

- Kiểm tra thông tin sử dụng dịch vụ.
- Khảo sát mức độ hài lòng.
- Xem xét nhu cầu hỗ trợ.
- Đánh giá mức độ phù hợp của gói cước hiện tại.

### 17.4. Nhóm khách hàng rủi ro cao

Đề xuất:

- Ưu tiên xem xét hồ sơ khách hàng.
- Kiểm tra lịch sử dịch vụ và các vấn đề chưa được giải quyết.
- Xem xét phương án chăm sóc phù hợp.
- Theo dõi phản hồi sau khi tiếp cận.

Điểm dự đoán không nên là căn cứ duy nhất để tự động cung cấp ưu đãi. Doanh nghiệp cần xem xét thêm nhu cầu, quyền riêng tư, lịch sử tương tác và chi phí thực hiện.

---

## 18. Phát hiện từ góc độ kinh doanh

### 18.1. Khách hàng sử dụng hợp đồng theo tháng có tỷ lệ churn cao

Tỷ lệ churn quan sát được của nhóm Month-to-month đạt 42,71%, cao hơn nhóm hợp đồng một năm và hai năm.

Doanh nghiệp có thể ưu tiên nghiên cứu nhóm khách hàng này để xác định nguyên nhân rời bỏ và mức độ phù hợp của các gói dịch vụ.

### 18.2. Thời gian sử dụng dịch vụ có liên quan đến churn

Nhóm khách hàng có thời gian sử dụng dịch vụ ngắn là đối tượng cần được xem xét trong các hoạt động chăm sóc khách hàng mới.

Doanh nghiệp có thể nghiên cứu quy trình onboarding và mức độ hỗ trợ trong giai đoạn đầu sử dụng dịch vụ.

### 18.3. Dịch vụ hỗ trợ và bảo mật có liên quan đến hành vi khách hàng

Thông tin về OnlineSecurity và TechSupport có thể hỗ trợ việc phân nhóm khách hàng theo đặc điểm sử dụng dịch vụ.

Cần thu thập thêm thông tin để đánh giá liệu các dịch vụ bổ sung có ảnh hưởng trực tiếp đến quyết định duy trì thuê bao hay không.

### 18.4. Lựa chọn mô hình phụ thuộc vào mục tiêu kinh doanh

Mô hình có Recall cao giúp phát hiện nhiều khách hàng churn hơn nhưng có thể tạo ra nhiều cảnh báo sai.

Mô hình có Precision cao giúp giảm số lượng cảnh báo sai nhưng có thể bỏ sót khách hàng cần hỗ trợ.

Doanh nghiệp cần cân nhắc chi phí tiếp cận khách hàng, giá trị khách hàng và khả năng thực hiện các chương trình giữ chân.

### 18.5. Kết quả dự đoán cần gắn với quy trình nghiệp vụ

Để sử dụng kết quả dự đoán trong thực tế, doanh nghiệp cần xác định:

- Bộ phận tiếp nhận kết quả.
- Quy tắc phân nhóm khách hàng.
- Quy trình xem xét hồ sơ.
- Phương án chăm sóc phù hợp.
- Cách ghi nhận phản hồi.
- Chỉ số đánh giá hiệu quả.

Đây là những yêu cầu nghiệp vụ cần được phát triển thêm trước khi tích hợp mô hình vào hệ thống vận hành.

---

## 19. Đề xuất giải pháp kinh doanh

### 19.1. Xem xét nhóm khách hàng sử dụng hợp đồng theo tháng

| Nội dung | Đề xuất |
|---|---|
| Đối tượng | Khách hàng sử dụng hợp đồng Month-to-month |
| Cơ sở | Tỷ lệ churn quan sát được cao |
| Hoạt động | Khảo sát nhu cầu, xem xét gói cước và thử nghiệm ưu đãi hợp đồng |
| Chỉ số đánh giá | Tỷ lệ chuyển đổi hợp đồng và tỷ lệ duy trì thuê bao |

Việc cung cấp ưu đãi cần căn cứ vào nhu cầu khách hàng và chi phí của chương trình.

### 19.2. Cải thiện quy trình chăm sóc khách hàng mới

Đề xuất xây dựng quy trình onboarding bao gồm:

- Hướng dẫn sử dụng dịch vụ.
- Cung cấp thông tin về gói cước.
- Hỗ trợ thanh toán.
- Tiếp nhận vấn đề phát sinh.
- Khảo sát trải nghiệm sau khi đăng ký.

Thời điểm tiếp cận khách hàng cần được xác định thông qua yêu cầu nghiệp vụ và kết quả thử nghiệm.

### 19.3. Đánh giá nhu cầu hỗ trợ kỹ thuật

Doanh nghiệp có thể xem xét nhóm khách hàng chưa đăng ký dịch vụ hỗ trợ kỹ thuật.

Các hoạt động đề xuất gồm tư vấn dịch vụ, hỗ trợ giải quyết vấn đề và giới thiệu những lựa chọn phù hợp với nhu cầu thực tế.

### 19.4. Phân bổ nguồn lực chăm sóc theo mức độ rủi ro

Sử dụng kết quả dự đoán để xây dựng danh sách khách hàng cần được ưu tiên xem xét.

Số lượng khách hàng được tiếp cận phụ thuộc vào:

- Nguồn lực của bộ phận chăm sóc khách hàng.
- Chi phí liên hệ.
- Giá trị khách hàng.
- Mục tiêu chiến dịch.
- Khả năng giữ chân dự kiến.

### 19.5. Đánh giá hiệu quả chiến dịch

Hiệu quả dự đoán và hiệu quả giữ chân khách hàng cần được đo lường riêng biệt.

Một mô hình phát hiện đúng khách hàng churn không đồng nghĩa với việc doanh nghiệp có thể giữ chân thành công khách hàng đó.

Các chiến dịch cần được đánh giá thông qua dữ liệu phản hồi và nhóm đối chứng phù hợp.

---

## 20. Quy trình nghiệp vụ đề xuất

Quy trình dưới đây mô tả phương án sử dụng kết quả dự đoán trong hoạt động chăm sóc khách hàng.

Đây là quy trình đề xuất, chưa được triển khai thành hệ thống CRM hoàn chỉnh.

```mermaid
flowchart TD
    A[Tiếp nhận dữ liệu khách hàng] --> B[Kiểm tra dữ liệu]
    B --> C{Dữ liệu hợp lệ?}
    C -->|Không| D[Xử lý dữ liệu không hợp lệ]
    C -->|Có| E[Dự đoán Churn]
    E --> F{Mức độ rủi ro}
    F -->|Thấp| G[Theo dõi định kỳ]
    F -->|Trung bình| H[Xem xét nhu cầu khách hàng]
    F -->|Cao| I[Ưu tiên đánh giá hồ sơ]
    H --> J[Lựa chọn phương án chăm sóc]
    I --> J
    J --> K[Tiếp cận khách hàng phù hợp]
    K --> L[Ghi nhận phản hồi]
    L --> M[Đánh giá hiệu quả]
    M --> N[Cập nhật dữ liệu]
    G --> N
```

Quy trình có thể được sử dụng làm cơ sở phát triển mô hình TO-BE và tài liệu yêu cầu nghiệp vụ trong các giai đoạn tiếp theo.

---

## 21. Các bên liên quan

### Stakeholder Analysis

| Stakeholder | Trách nhiệm đề xuất |
|---|---|
| Customer Service Agent | Xem xét hồ sơ và chăm sóc khách hàng |
| Customer Service Manager | Phân bổ nguồn lực và theo dõi hoạt động |
| Marketing Team | Thiết kế chương trình giữ chân khách hàng |
| Business Analyst | Phân tích yêu cầu và quy tắc nghiệp vụ |
| Data Analyst | Phân tích dữ liệu và xây dựng báo cáo |
| Data Scientist | Phát triển và đánh giá mô hình |
| IT Administrator | Quản lý hệ thống và quyền truy cập |
| Management | Xem xét hiệu quả kinh doanh và ngân sách |

Danh sách trên mô tả các vai trò có thể tham gia nếu giải pháp được triển khai tại doanh nghiệp.

Dự án hiện tại chưa thực hiện phỏng vấn stakeholder hoặc xác nhận yêu cầu với doanh nghiệp thực tế.

---

## 22. Quy tắc nghiệp vụ

### Business Rules

| Mã | Quy tắc nghiệp vụ đề xuất |
|---|---|
| BR-01 | Mỗi khách hàng phải có mã định danh duy nhất. |
| BR-02 | Dữ liệu đầu vào phải được kiểm tra trước khi dự đoán. |
| BR-03 | Kết quả dự đoán phải gắn với đúng mã khách hàng. |
| BR-04 | Ngưỡng phân nhóm rủi ro phải được quy định rõ ràng. |
| BR-05 | Hoạt động liên hệ phải tuân thủ quyền và lựa chọn của khách hàng. |
| BR-06 | Kết quả chăm sóc khách hàng phải được ghi nhận. |
| BR-07 | Kết quả dự đoán nên có thời điểm đánh giá và phiên bản mô hình. |
| BR-08 | Dữ liệu không hợp lệ cần được xử lý trước khi đưa vào danh sách chăm sóc. |

Các quy tắc này được đề xuất cho một hệ thống vận hành trong tương lai, không phải toàn bộ chức năng đã được triển khai trong source code hiện tại.

---

## 23. Chỉ số đánh giá hiệu quả kinh doanh

Các KPI sau có thể được sử dụng nếu doanh nghiệp triển khai chương trình giữ chân khách hàng.

| KPI | Ý nghĩa |
|---|---|
| Customer Churn Rate | Tỷ lệ khách hàng rời bỏ trong kỳ |
| Customer Retention Rate | Tỷ lệ khách hàng được duy trì |
| Customer Contact Rate | Tỷ lệ khách hàng được liên hệ thành công |
| Offer Acceptance Rate | Tỷ lệ khách hàng chấp nhận ưu đãi |
| Cost per Contact | Chi phí trung bình cho một lượt tiếp cận |
| Cost per Retained Customer | Chi phí trên mỗi khách hàng được giữ chân |
| Incremental Retention Rate | Chênh lệch tỷ lệ giữ chân giữa nhóm thử nghiệm và nhóm đối chứng |
| Campaign ROI | Hiệu quả tài chính của chiến dịch |

### 23.1. Customer Churn Rate

$$
Churn\ Rate =
\frac{Customers\ Lost}{Customers\ at\ Start\ of\ Period}
\times 100
$$

Chỉ số cần được tính trên một khoảng thời gian xác định.

### 23.2. Customer Retention Rate

$$
Retention\ Rate =
\frac{Customers\ Retained}{Eligible\ Customers}
\times 100
$$

Doanh nghiệp cần thống nhất cách xác định tập khách hàng đủ điều kiện và thời gian đánh giá.

### 23.3. Campaign ROI

$$
ROI =
\frac{Financial\ Benefit - Campaign\ Cost}
{Campaign\ Cost}
\times 100
$$

Để đánh giá ROI, cần bổ sung các thông tin:

- Doanh thu hoặc lợi nhuận đóng góp của khách hàng.
- Chi phí liên hệ.
- Chi phí ưu đãi.
- Chi phí vận hành chiến dịch.
- Số khách hàng được giữ chân nhờ chiến dịch.

Bộ dữ liệu hiện tại chưa cung cấp đầy đủ các thông tin này.

Dự án không đưa ra tuyên bố về tỷ lệ giữ chân thực tế, doanh thu thu hồi hoặc ROI đã đạt được.

---

## 24. Cấu trúc repository

Các file nguồn của dự án:

```text
.
├── README.md
├── kdtm_nhom10_completed.py
└── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

Các file có thể được tạo ra trong quá trình thực thi:

```text
cleaned_data.csv
xgboost_churn_model.pkl
churn_predictions.csv
```

### Mô tả file

| File | Nội dung |
|---|---|
| README.md | Tài liệu mô tả dự án |
| kdtm_nhom10_completed.py | Source code phân tích và xây dựng mô hình |
| WA_Fn-UseC_-Telco-Customer-Churn.csv | Bộ dữ liệu khách hàng |
| cleaned_data.csv | Dữ liệu trung gian sau làm sạch |
| xgboost_churn_model.pkl | Mô hình XGBoost được lưu trữ |
| churn_predictions.csv | Kết quả dự đoán khách hàng |

Các file đầu ra có thể chưa xuất hiện trong repository nếu chưa thực thi các phần tương ứng của source code.

---

## 25. Hướng dẫn sử dụng

### 25.1. Môi trường thực thi

Dự án được phát triển trên Google Colab.

Source code được xuất từ notebook nên có chứa các lệnh cài đặt thư viện, thao tác kết nối Google Drive và đường dẫn dữ liệu riêng của môi trường Colab.

### 25.2. Cài đặt thư viện

```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn imbalanced-learn xgboost lightgbm optuna tensorflow keras-tuner scipy statsmodels missingno mlxtend
```

Phiên bản cụ thể của các thư viện chưa được cố định. Khả năng tương thích có thể thay đổi tùy theo môi trường thực thi.

### 25.3. Chuẩn bị dữ liệu

Sử dụng file:

```text
WA_Fn-UseC_-Telco-Customer-Churn.csv
```

Nếu dữ liệu được lưu trên Google Drive:

```python
from google.colab import drive

drive.mount("/content/drive")
```

Cập nhật biến `DATA_PATH` trong source code để trỏ đến vị trí thực tế của file dữ liệu.

Nếu tải trực tiếp file lên Google Colab:

```python
DATA_PATH = "WA_Fn-UseC_-Telco-Customer-Churn.csv"
```

Các đường dẫn Google Drive được khai báo trực tiếp tại những phần khác của source code cũng cần được cập nhật.

### 25.4. Thực hiện phân tích

Chạy các phần theo thứ tự:

1. Import thư viện.
2. Đọc dữ liệu.
3. Kiểm tra chất lượng dữ liệu.
4. Làm sạch dữ liệu.
5. Phân tích dữ liệu khám phá.
6. Mã hóa thuộc tính.
7. Chia tập huấn luyện và kiểm thử.
8. Chuẩn hóa dữ liệu.
9. Cân bằng tập huấn luyện.
10. Huấn luyện các mô hình.
11. Đánh giá và so sánh kết quả.
12. Lưu mô hình được lựa chọn.
13. Thực hiện dự đoán.
14. Xuất kết quả.

### 25.5. Thực thi ngoài Google Colab

Để chạy source code trên môi trường Python thông thường, cần:

- Loại bỏ các lệnh dành riêng cho Google Colab.
- Loại bỏ các lệnh notebook bắt đầu bằng `!`.
- Cập nhật đường dẫn dữ liệu.
- Cài đặt các thư viện cần thiết.
- Kiểm tra lại thứ tự thực thi.
- Điều chỉnh những thao tác phụ thuộc vào notebook.

File Pickle chỉ nên được tải từ nguồn đáng tin cậy.

---

## 26. Hạn chế của dự án

### 26.1. Giới hạn của dữ liệu

Dự án sử dụng dữ liệu lịch sử.

Bộ dữ liệu không phản ánh đầy đủ những thay đổi về hành vi khách hàng, giá dịch vụ và điều kiện cạnh tranh tại thời điểm triển khai thực tế.

### 26.2. Giới hạn về quan hệ nhân quả

Kết quả phân tích cho thấy mối liên hệ giữa các thuộc tính khách hàng và churn.

Các mối liên hệ này chưa đủ để xác định nguyên nhân trực tiếp khiến khách hàng rời bỏ dịch vụ.

### 26.3. Hiệu chỉnh xác suất dự đoán

RandomOverSampler làm thay đổi phân phối lớp trong tập huấn luyện.

Do đó, điểm xác suất được trả về từ mô hình cần được đánh giá và hiệu chỉnh trước khi sử dụng như xác suất churn thực tế.

### 26.4. Tính nhất quán trong mã hóa dữ liệu

Các hàm dự đoán hiện tại thực hiện mã hóa lại một số thuộc tính trên dữ liệu đầu vào.

Điều này có thể tạo ra ánh xạ khác với dữ liệu huấn luyện, đặc biệt khi dự đoán cho một khách hàng đơn lẻ.

Cần lưu và sử dụng lại bộ mã hóa đã fit trong quá trình huấn luyện.

### 26.5. Đồng bộ mã khách hàng

Hàm dự đoán hàng loạt lưu mã khách hàng trước khi loại bỏ các bản ghi không hợp lệ.

Nếu một bản ghi bị loại bỏ ở giữa bộ dữ liệu, mã khách hàng có thể không còn tương ứng với kết quả dự đoán.

Cần duy trì chỉ số dòng hoặc mã định danh xuyên suốt quá trình tiền xử lý.

### 26.6. Tính độc lập của quá trình đánh giá

Việc sử dụng cùng một tập kiểm thử để so sánh và lựa chọn nhiều mô hình có thể dẫn đến sai lệch trong quá trình lựa chọn.

Cần phân tách dữ liệu phục vụ huấn luyện, tối ưu tham số và kiểm thử cuối cùng.

Oversampling cũng cần được thực hiện bên trong các tập huấn luyện tương ứng khi áp dụng cross-validation.

### 26.7. Ngưỡng phân loại rủi ro

Các ngưỡng phân loại hiện tại chưa được kiểm chứng dựa trên chi phí kinh doanh và khả năng chăm sóc khách hàng thực tế.

Cách xử lý giá trị tại điểm biên giữa hai hàm dự đoán cũng cần được thống nhất.

### 26.8. Khả năng tái lập kết quả

Các chỉ số được trình bày trong README dựa trên kết quả đã ghi nhận của dự án.

Mô hình chưa được huấn luyện lại độc lập sau khi điều chỉnh những hạn chế trong quá trình tiền xử lý và dự đoán.

### 26.9. Hiệu quả kinh doanh

Dự án chưa thực hiện chiến dịch giữ chân khách hàng tại doanh nghiệp.

Vì vậy, chưa thể xác định mức giảm churn, doanh thu thu hồi hoặc hiệu quả tài chính thực tế của các giải pháp đề xuất.

---

## 27. Định hướng phát triển

### 27.1. Hoàn thiện Data Preprocessing Pipeline

Xây dựng quy trình tiền xử lý có thể tái sử dụng bằng:

- ColumnTransformer.
- OneHotEncoder.
- Scikit-learn Pipeline.
- Kiểm tra cấu trúc dữ liệu đầu vào.
- Lưu trữ bộ biến đổi dữ liệu đã fit.

Mục tiêu là đảm bảo dữ liệu huấn luyện và dữ liệu dự đoán được xử lý theo cùng một phương pháp.

### 27.2. Cải thiện phương pháp đánh giá mô hình

- Áp dụng Stratified Cross-Validation.
- Tách tập kiểm thử độc lập.
- Tối ưu siêu tham số.
- Đánh giá các ngưỡng phân loại.
- Hiệu chỉnh xác suất dự đoán.
- Kiểm tra tính ổn định của mô hình.

### 27.3. Phân tích khả năng giải thích mô hình

Nghiên cứu sử dụng SHAP để xem xét:

- Mức độ đóng góp của từng thuộc tính.
- Những thuộc tính có ảnh hưởng đến kết quả dự đoán.
- Đặc điểm của từng nhóm khách hàng.
- Giải thích kết quả dự đoán cho từng hồ sơ.

### 27.4. Xây dựng Customer Churn Dashboard

Đề xuất phát triển dashboard bằng Power BI.

Các nội dung báo cáo dự kiến:

- Tổng số khách hàng.
- Tỷ lệ churn.
- Churn theo loại hợp đồng.
- Churn theo thời gian sử dụng.
- Churn theo dịch vụ.
- Phân phối mức độ rủi ro.
- Danh sách khách hàng cần xem xét.
- Chỉ số đánh giá mô hình.
- Hiệu quả chiến dịch giữ chân.

Dashboard là định hướng phát triển, chưa phải sản phẩm đã hoàn thành của phiên bản hiện tại.

### 27.5. Phát triển tài liệu Business Analysis

Để mở rộng dự án thành một Business Analysis Case Study, có thể xây dựng thêm:

- Business Requirements Document (BRD).
- Functional Requirements.
- Non-functional Requirements.
- Stakeholder Analysis.
- AS-IS Process.
- TO-BE Process.
- BPMN Diagram.
- Use Case Diagram.
- User Stories.
- Acceptance Criteria.
- Wireframe.
- Test Cases.
- Requirements Traceability Matrix.

Các tài liệu này sẽ mô tả yêu cầu và cách thức tích hợp giải pháp dự đoán churn vào quy trình chăm sóc khách hàng.

### 27.6. Phân tích chi phí và lợi ích

Xây dựng mô hình Cost-Benefit Analysis dựa trên:

- Chi phí tiếp cận khách hàng.
- Chi phí ưu đãi.
- Giá trị vòng đời khách hàng.
- Lợi nhuận đóng góp.
- Tỷ lệ giữ chân tăng thêm.
- Chi phí vận hành mô hình.

Kết quả có thể được sử dụng để lựa chọn ngưỡng phân loại phù hợp với mục tiêu kinh doanh.

### 27.7. Tích hợp hệ thống CRM

Nghiên cứu khả năng tích hợp kết quả dự đoán vào hệ thống quản lý quan hệ khách hàng.

Các yêu cầu cần xem xét:

- Quản lý dữ liệu khách hàng.
- Phân quyền người dùng.
- Bảo mật thông tin.
- Quản lý lịch sử dự đoán.
- Quản lý phiên bản mô hình.
- Theo dõi hoạt động chăm sóc.
- Báo cáo hiệu quả chiến dịch.

---

## 28. Kết quả đạt được

Dự án đã thực hiện:

- Phân tích bộ dữ liệu gồm 7.043 bản ghi khách hàng và 21 thuộc tính.
- Xử lý dữ liệu thiếu, dữ liệu trùng lặp và các thuộc tính phân loại.
- Phân tích các đặc điểm có liên quan đến hành vi churn.
- Xử lý mất cân bằng dữ liệu huấn luyện bằng RandomOverSampler.
- Huấn luyện và so sánh 12 mô hình phân loại.
- Lựa chọn XGBoost dựa trên kết quả F1-score.
- Xây dựng chức năng dự đoán khách hàng đơn lẻ.
- Xây dựng chức năng dự đoán hàng loạt.
- Phân nhóm khách hàng theo mức độ rủi ro.
- Xuất kết quả dự đoán dưới dạng CSV.
- Đề xuất các phương án chăm sóc và giữ chân khách hàng.

Kết quả mô hình XGBoost được ghi nhận:

| Chỉ số | Kết quả |
|---|---:|
| Accuracy | 76,53% |
| F1-score | 63,89% |
| Recall | 78,44% |
| Precision | 53,89% |
| ROC-AUC | 84,64% |

Dự án cung cấp cơ sở để nghiên cứu việc ứng dụng phân tích dữ liệu và học máy vào hoạt động quản lý khách hàng.

Trước khi triển khai trong môi trường thực tế, cần hoàn thiện quy trình tiền xử lý, kiểm chứng mô hình trên dữ liệu độc lập và đánh giá hiệu quả của các phương án giữ chân khách hàng.

---

## 29. Thông tin tác giả

**Thành Dương Việt**

Sinh viên chuyên ngành Business Analytics  
Trường Đại học Công nghiệp Hà Nội  
Hanoi University of Industry

Dự án học thuật được thực hiện theo nhóm trong quá trình học tập và nghiên cứu về phân tích kinh doanh, khai phá dữ liệu và học máy.

### Lĩnh vực quan tâm

- Business Analysis
- Business Analytics
- Data Analysis
- Business Intelligence
- Requirements Analysis
- Business Process Modeling
- Customer Analytics
- Predictive Analytics

### Liên hệ

Email: duongvietthanh24@gmail.com

LinkedIn: [Thành Dương Việt](https://www.linkedin.com/in/th%C3%A0nh-d%C6%B0%C6%A1ng-vi%E1%BB%87t)
