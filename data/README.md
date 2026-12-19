# Dữ liệu Bike Sharing

| File | Nội dung |
|---|---|
| [hour.csv](hour.csv) | 17.379 bản ghi theo giờ, 17 biến, nguồn chính của các notebook |
| [day.csv](day.csv) | 731 bản ghi theo ngày, 16 biến, không có hr |
| [Readme.txt](Readme.txt) | Mô tả gốc của UCI, nguồn, đặc trưng và trích dẫn |

Kiểm tra CSV gốc: cả hai tập không có ô trống, không có hàng trùng hoàn toàn, và tất cả bản ghi thỏa cnt = casual + registered (theo phép đếm trực tiếp).

## Từ điển dữ liệu

| Biến | Ý nghĩa |
|---|---|
| instant | Chỉ số bản ghi |
| dteday | Ngày |
| season | Mùa (1 xuân, 2 hè, 3 thu, 4 đông) |
| yr | Năm (0:2011, 1:2012) |
| mnth | Tháng (1–12) |
| hr | Giờ (0–23; chỉ có hour.csv) |
| holiday | Ngày lễ |
| weekday | Ngày trong tuần |
| workingday | Ngày làm việc |
| weathersit | Mã điều kiện thời tiết (1–4) |
| temp | Nhiệt độ chuẩn hóa theo tài liệu nguồn |
| atemp | Nhiệt độ cảm nhận chuẩn hóa |
| hum | Độ ẩm chuẩn hóa |
| windspeed | Tốc độ gió chuẩn hóa |
| casual | Lượt thuê người dùng không đăng ký |
| registered | Lượt thuê người dùng đăng ký |
| cnt | Tổng lượt thuê, bằng casual + registered |

Khi dự đoán cnt không dùng casual/registered vì chứa trực tiếp thông tin mục tiêu. Bản CSV gốc được giữ nguyên; notebook đọc từ data/hour.csv. Bản sao hour.csv trong archive giống byte với bản chính, được giữ riêng để bảo toàn gói nộp bài.
