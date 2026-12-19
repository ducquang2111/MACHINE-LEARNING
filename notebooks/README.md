# Notebook thực nghiệm

| Notebook | Vai trò thực tế |
|---|---|
| [3123580037_PRJ_MH.ipynb](3123580037_PRJ_MH.ipynb) | Notebook đồ án gốc: giới thiệu dữ liệu, EDA, Apriori, hồi quy tuyến tính, residuals và feature engineering |
| [phantich.ipynb](phantich.ipynb) | Phân tích hồi quy chuyên biệt: EDA, One-Hot Encoding, StandardScaler, chia train/test 80/20, Linear Regression, OLS và kiểm tra residuals |
| [hour.ipynb](hour.ipynb) | Notebook khai phá dữ liệu tổng hợp: tiền xử lý, Decision Tree, K-Means, Apriori, đánh giá và trực quan hóa |
| [decision_tree.ipynb](decision_tree.ipynb) | Phân lớp nhu cầu với ngưỡng cnt <100, <300, còn lại High; cây Gini sâu 3, min_samples_leaf=200; xuất hình cây PDF |
| [association_rules.ipynb](association_rules.ipynb) | Khai phá frequent itemsets và luật kết hợp riêng; rời rạc hóa dữ liệu, chạy Apriori và xuất CSV/biểu đồ |

## Kết quả và tham số

- Hồi quy: random_state=42, test_size=0.2; các output lịch sử MSE 19.379,83 và 18.968,75, RMSE 139,21 và 137,73; R² 0,39 và 0,40.
- Notebook hour: phân lớp theo phân vị 0,33 và 0,66, chia stratified 80/20; cây Gini sâu 8, min_samples_split 50, min_samples_leaf 25; accuracy lưu ≈84,90%.
- K-Means: chọn K=3 từ Elbow; silhouette lưu 0,1618005 và inertia ≈139.908,98.
- Apriori: minimum support 0,05; confidence 0,60; lift 1,0; độ dài itemset tối đa 4; lọc Demand_High và top 15.
- Notebook decision_tree độc lập: output lịch sử accuracy 0,8211 trước sửa lỗi; không xem số này là kết quả chạy mới. Sau khi sửa, chạy toàn bộ cell code cho accuracy 0,6452819 và xuất PDF thành công trong bản kiểm thử riêng. Cell chia train/test từ Markdown được chuyển lại thành code 80/20 có stratify, random_state=42; import bị gõ sai và biến model được sửa thành model_small.
 
Mọi notebook chính tìm project root từ đường dẫn làm việc; mở từ thư mục gốc hoặc notebooks/. Thư viện được cài từ requirements.txt, không chạy pip cài tự động mỗi lần. Data và kết quả gốc được giữ nguyên, chỉ chỉnh đường dẫn và lỗi chạy nêu trên.
