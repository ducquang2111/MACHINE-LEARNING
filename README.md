# Bike Sharing Demand Analysis | Machine Learning

Đồ án Machine Learning của Nguyễn Đức Quang (3123580037), ngành Khoa học dữ liệu, Trường Đại học Sài Gòn. Dự án sử dụng **Bike Sharing Dataset** để phân tích nhu cầu thuê xe đạp theo giờ và khảo sát các kỹ thuật hồi quy, phân lớp, gom cụm, khai phá luật kết hợp.

Hai nhóm notebook bổ trợ nhau: nhóm hồi quy dự đoán số lượt thuê (`cnt`); nhóm khai phá dữ liệu phân tích mức nhu cầu, cụm hành vi và điều kiện gắn với nhu cầu cao. Đây là đồ án phân tích trong Jupyter Notebook, không phải ứng dụng dự báo đã triển khai.

## Mục tiêu và phương pháp

| Bài toán | Triển khai |
|---|---|
| Khám phá dữ liệu (EDA) | Kiểm tra missing, trùng lặp, mô tả biến, phân phối, tương quan, ngoại lệ và quan hệ theo giờ/ngày/tháng |
| Hồi quy | Linear Regression dự đoán cnt, kiểm tra residuals, bổ sung đặc trưng thời gian và thời tiết |
| Phân lớp | Decision Tree phân nhóm Low/Medium/High; đánh giá accuracy, confusion matrix, classification report và feature importance |
| Gom cụm | K-Means, thử Elbow, chọn K=3 trong notebook tổng; đánh giá Inertia và Silhouette |
| Luật kết hợp | Rời rạc hóa biến, TransactionEncoder, Apriori, support/confidence/lift, lọc luật có vế phải Demand_High |

## Dữ liệu

Nguồn: [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), dữ liệu Capital Bikeshare giai đoạn 2011–2012, theo mô tả gốc đi kèm.

| Tệp | Bản ghi | Số cột |
|---|---:|---:|
| [hour.csv](data/hour.csv) | 17.379 | 17 |
| [day.csv](data/day.csv) | 731 | 16 |

Các notebook chính đọc dữ liệu theo giờ; day.csv được giữ làm nguồn dữ liệu bổ sung. Xem [từ điển dữ liệu](data/README.md), gồm thời gian, mùa, thời tiết, nhiệt độ, độ ẩm, gió và lượt thuê. `cnt = casual + registered`, nên hai biến thành phần được loại khỏi tập đầu vào dự đoán cnt.

## Quy trình phân tích

```mermaid
flowchart TD
    A[hour.csv] --> B[EDA và tiền xử lý]
    B --> C[Linear Regression]
    B --> D[Decision Tree]
    B --> E[K-Means]
    B --> F[Apriori]
    C --> G[MSE, RMSE, R²]
    D --> H[Accuracy và confusion matrix]
    E --> I[Inertia và Silhouette]
    F --> J[Support, confidence, lift]
    J --> K[CSV và trực quan hóa]
```

## Kết quả thực nghiệm đã lưu

Các số dưới đây trích từ output notebook và CSV hiện có, **không phải kết quả chạy lại toàn bộ sau tái cấu trúc**.

| Notebook / mô hình | Kết quả lưu trong notebook |
|---|---|
| [3123580037_PRJ_MH.ipynb](notebooks/3123580037_PRJ_MH.ipynb) – Linear Regression cơ sở | MSE 19.379,83; RMSE 139,21; R² 0,39 |
| Linear Regression sau feature engineering | MSE 18.968,75; RMSE 137,73; R² 0,40 |
| [hour.ipynb](notebooks/hour.ipynb) – Decision Tree | Accuracy 0,848964 (≈ 84,90%) trên 3.476 mẫu kiểm tra |
| K-Means (K=3) | Inertia 139.908,98; Silhouette 0,1618 |
| [association_rules.ipynb](notebooks/association_rules.ipynb) – Apriori | 429 frequent itemsets; 15 luật cuối có RHS Demand_High |
| Luật có lift cao nhất trong CSV hiện hành | Hour_Evening, Temp_High, Weather_Clear → Demand_High; support ≈ 0,0605; confidence ≈ 0,9660; lift ≈ 2,8435 |

Kết quả khác nhau giữa các notebook lịch sử vì ngưỡng, biến phân nhóm và phiên bản thực nghiệm khác nhau. Không gộp số luật của các phiên bản thành một kết quả duy nhất. Silhouette khá thấp cho thấy các cụm chưa tách biệt rõ; R² hồi quy khoảng 0,40 cho thấy còn khả năng cải thiện. Confidence của luật không phải độ chính xác của mô hình dự báo.

## Cấu trúc dự án

```text
MACHINE-LEARNING/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── hour.csv
│   ├── day.csv
│   └── Readme.txt
├── notebooks/
│   ├── 3123580037_PRJ_MH.ipynb
│   ├── phantich.ipynb
│   ├── hour.ipynb
│   ├── decision_tree.ipynb
│   └── association_rules.ipynb
├── results/
│   ├── apriori/
│   └── figures/
├── reports/
└── archive/
    ├── 3123580037/
    └── 3123580037.zip
```

| Thư mục | Nội dung |
|---|---|
| [data/](data/README.md) | Dataset và nguồn trích dẫn |
| [notebooks/](notebooks/README.md) | 5 notebook thực nghiệm chính |
| [results/](results/README.md) | Bảng kết quả và nơi xuất hình |
| [results/apriori/](results/apriori/README.md) | 5 CSV luật kết hợp và frequent itemsets |
| [reports/](reports/README.md) | Báo cáo tiểu luận cập nhật: 1 PDF (58 trang) và 1 Word |
| [archive/](archive/README.md) | Bản nộp cũ, dữ liệu đi kèm và ZIP đã lưu |

## Báo cáo tiểu luận cập nhật

**Đề tài:** Phân tích dữ liệu và khám phá để hiểu về dữ liệu – học phần Máy học, Trường Đại học Sài Gòn, tháng 5/2025; giảng viên hướng dẫn TS. Vũ Ngọc Thanh Sang.

- [3123580037 ML.pdf](reports/3123580037%20ML.pdf) — bản trình bày PDF, 58 trang.
- [3123580037 ML.docx](reports/3123580037%20ML.docx) — bản Word chỉnh sửa của báo cáo.

Báo cáo gồm 7 chương, tập trung vào tổng quan Bike Sharing Dataset, EDA, tiền xử lý, Linear Regression, cải thiện mô hình bằng feature engineering, ứng dụng và kết luận. Các notebook Decision Tree, K-Means, Apriori và kết quả CSV vẫn được lưu riêng trong repository; không đồng nhất chúng với phạm vi báo cáo hồi quy này.

Xem [danh mục và nội dung báo cáo](reports/README.md).

## Cài đặt và sử dụng

Khuyến nghị Python 3.11 hoặc 3.12 với môi trường ảo riêng (các phiên bản thư viện chưa được khóa chính xác).

```bash
git clone https://github.com/ducquang2111/MACHINE-LEARNING.git
cd MACHINE-LEARNING
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Trên Windows kích hoạt bằng `.venv\Scripts\activate` hoặc dùng Terminal trong VS Code. Mở notebook từ repository bằng VS Code/Jupyter và chọn kernel của .venv. Mỗi notebook độc lập; chạy các cell từ đầu đến cuối. 

1. Đọc [3123580037_PRJ_MH.ipynb](notebooks/3123580037_PRJ_MH.ipynb) để xem hồi quy và một phiên bản Apriori.
2. Đọc [hour.ipynb](notebooks/hour.ipynb) để xem quy trình data mining đầy đủ (Decision Tree, K-Means, Apriori).
3. Chạy từng notebook riêng: [decision_tree](notebooks/decision_tree.ipynb), [association_rules](notebooks/association_rules.ipynb), [phantich](notebooks/phantich.ipynb).

Đường dẫn mã chính đã cập nhật để đọc `data/hour.csv` từ thư mục gốc hoặc thư mục notebook. Apriori ghi CSV và hình vào `results/apriori/`; notebook Decision Tree ghi PDF cây vào `results/figures/`. Chạy lại có thể ghi đè CSV và tạo hình mới. Notebook trong archive giữ nguyên đường dẫn và nội dung của phiên bản cũ, chạy từ thư mục archive tương ứng.

## Kiểm thử sau tái cấu trúc

- Đã kiểm tra cú pháp Python của toàn bộ 5 notebook chính (bỏ qua magic Jupyter hợp lệ) và giữ nguyên các output lịch sử.
- Chạy lại các cell hồi quy cơ sở của phantich.ipynb: MSE **19.379,83**, RMSE **139,21**, R² **0,38798**, khớp số liệu làm tròn đã lưu.
- Chạy toàn bộ các cell code của decision_tree.ipynb sau sửa lỗi: accuracy **0,64528** (64,53%), sinh PDF cây quyết định thành công trong bản kiểm thử riêng. Kết quả 0,8211 trước đó nằm trong output lịch sử của mã có biến model không nhất quán; không coi là kết quả hiện tại.
- Chưa chạy lại đầy đủ các notebook cần statsmodels/mlxtend do môi trường kiểm thử chưa có hai thư viện này. Các output và CSV cũ vẫn giữ nguyên.

## Hạn chế và lưu ý tái lập

- Một số output đã lưu từ các lần chạy trước và thư viện phiên bản cũ. Không xem chúng là kết quả mới.
- Trong hồi quy, scaler được fit trước khi chia dữ liệu; nên chuyển vào pipeline huấn luyện để tránh data leakage khi đánh giá lại.
- Phân lớp trong hour.ipynb tính ngưỡng phân vị từ toàn bộ cnt; nếu mục tiêu là đánh giá dự báo tương lai, cần định nghĩa ngưỡng trên train và kiểm tra chia theo thời gian.
- Các notebook phân lớp độc lập và tổng dùng định nghĩa mức nhu cầu khác nhau; không so sánh trực tiếp accuracy.
- Đã sửa lỗi cú pháp import, cell chia train/test lưu nhầm Markdown và tham chiếu biến model trong notebook Decision Tree độc lập; giữ tham số mô hình hiện có và output cũ để đối chiếu. 
- Không có mô hình đã lưu hoặc API triển khai; để tái lập kết quả cần chạy notebook với môi trường phù hợp.

## Nguồn dữ liệu và trích dẫn

Xem [Readme.txt của bộ dữ liệu](data/Readme.txt). Trích dẫn theo yêu cầu nguồn: Hadi Fanaee-T và João Gama, *Event labeling combining ensemble detectors and background knowledge*, Progress in Artificial Intelligence (2013), DOI [10.1007/s13748-013-0040-3](https://doi.org/10.1007/s13748-013-0040-3).
