# Kết quả Apriori

| CSV | Số dòng (không tính tiêu đề) | Nội dung |
|---|---:|---|
| [frequent_itemsets_apriori.csv](frequent_itemsets_apriori.csv) | 429 | Tập mục phổ biến, support, độ dài |
| [association_rules_apriori.csv](association_rules_apriori.csv) | 15 | Antecedents, consequents, support, confidence, lift |
| [top_15_rules_apriori.csv](top_15_rules_apriori.csv) | 15 | 15 luật xếp theo kết quả export |
| [top_10_rules_apriori.csv](top_10_rules_apriori.csv) | 10 | 10 luật chọn từ thực nghiệm |
| [top_5_rules_apriori.csv](top_5_rules_apriori.csv) | 5 | 5 luật chọn từ thực nghiệm |

Tham số trong notebook association_rules: min_support=0,05; min_confidence=0,60; min_lift=1,0; max_len=4. Output lưu ghi 290 luật sau lọc confidence, 248 sau lift, 15 sau lọc vế phải Demand_High.

Luật mạnh nhất theo lift: Hour_Evening, Temp_High, Weather_Clear → Demand_High, support ≈0,0605; confidence ≈0,9660; lift ≈2,8435. Đây là quan hệ kết hợp mang tính mô tả, không chứng minh quan hệ nguyên nhân.

Sau khi chạy lại, association_rules.ipynb và hour.ipynb còn có thể xuất top_rules_by_lift.png, support_vs_confidence_bubble_lift.png và rules_network_graph.png. Những hình PNG này chưa có trong thư mục dữ liệu ban đầu, nên không đưa chúng vào danh sách kết quả đã tồn tại.
