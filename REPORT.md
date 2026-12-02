# Báo cáo Day 18

Mã số: 2A202603278
Link fork GitHub: https://github.com/Edelzz/K5-L2L3-Lab-Day18-NguyenVanNhat-2A202603278-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU Intel Core i5-1240P.

## 1. Dữ liệu và rà nhãn

Sau khi rà 24 ảnh `test_real`, lệnh `labels` ghi nhận 137 box giữ nguyên, 2 box chỉnh, 9 box thêm và 4 box xóa. Với 30 ảnh `real_train`, các số tương ứng là 147, 0, 9 và 30. Tập test có 112 box `car` và 36 box `person`. Tập train có 142 box `car` và 14 box `person`.

Đối chiếu hai phiên bản XML cho thấy `r012.jpg` có một box ô tô được thêm sát mép trái. Vùng này tối và vật thể bị cắt bởi mép ảnh, nên khó xác định ranh giới của phần còn nhìn thấy. Trong `r058.jpg`, hai khung ô tô rất rộng ở vùng nắp ca-pô của xe ghi hình đã bị bỏ, còn nhãn sau rà có ba khung người ở phía bên phải. Đây là ví dụ về cả khung gán thừa và vật thể bị bỏ sót trong nhãn sơ bộ.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.4

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 58.5 | 64.3 | 52.8 | 81.5 |
| synth_only | 35.4 | 44.6 | 26.2 | 99.8 |

Trong [ảnh lỗi synth_only](results/synth_only_misses.jpg), khung đỏ trên `r028.jpg` đánh dấu một vật thể `car` có khung khoảng 12×12 pixel. Đối chiếu tệp dự đoán cho thấy không có khung cùng lớp đạt đồng thời IoU 0,5 và độ tin cậy 0,25 tại vị trí này. Ảnh thật ghi màu sắc và ánh sáng từ camera, còn ảnh CARLA được kết xuất từ simulator. Sự khác biệt về cách tạo ảnh là một yếu tố có thể ảnh hưởng đến khả năng chuyển từ ảnh mô phỏng sang ảnh thật.

## 3. Quá trình thử nghiệm

Các lượt dùng seed 0, mục tiêu 400 bước, ảnh cỡ 480 và cố định 10 tầng đầu. Các lượt trộn dùng 30 ảnh thật và lấy mẫu ảnh CARLA từ toàn bộ tập mô phỏng, không áp dụng bộ lọc thời tiết hay danh sách loại trừ.

| Lượt | Thay đổi và giả thuyết | AP50 thật | Thay đổi AP50 |
|---|---|---:|---|
| thu1 | Thêm 200 ảnh CARLA để kiểm tra lợi ích của dữ liệu mô phỏng. | 56.4 | -2.1 so với `real_only` |
| thu2 | Giảm còn 100 ảnh CARLA để thử một tỷ lệ trộn khác. | 58.8 | +2.4 so với `thu1` |
| thu3 | Thêm lật ngang với xác suất 0,5 để kiểm tra tác động của đa dạng hướng. | 64.8 | +6.0 so với `thu2` |
| thu4 | Tạo bản sao ảnh mô phỏng đã khớp histogram màu với ảnh train thật. | 58.4 | -6.4 so với `thu3` |

Sau lượt 200 ảnh, lượt kế tiếp thử 100 ảnh để đo riêng ảnh hưởng của số lượng. Lượt lật ngang giữ mức 100 ảnh làm mốc, rồi lượt cuối giữ phép lật và thêm biến đổi màu. Lượt cuối cũng tăng số ảnh huấn luyện vì tạo thêm bản sao, nên mức chênh của lượt đó phản ánh cả sự thay đổi về màu lẫn số mẫu.

[Ảnh batch của thu3](results/thu3_batch.jpg) minh họa dữ liệu khi áp dụng lật ngang. [Ảnh trước và sau của thu4](results/thu4_augmented.jpg) đặt ảnh gốc bên trái và bản đổi màu bên phải. Khớp histogram thay đổi màu của điểm ảnh và giữ bố cục vật thể. Đối chiếu tệp YOLO cho thấy 100/100 bản sao giữ nguyên số lượng, lớp và tọa độ box trong sai số làm tròn.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 58.5 | 64.3 | 52.8 | 57.4 | 81.0 | 81.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 35.4 | 44.6 | 26.2 | 26.4 | 88.6 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 64.8 | 70.6 | 59.1 | 53.4 | 84.0 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 58.8 | 65.2 | 52.4 | 52.0 | 76.2 | 99.8 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 58.4 | 64.5 | 52.2 | 51.4 | 81.7 | 99.6 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 56.4 | 65.2 | 47.6 | 54.7 | 79.4 | 99.8 |

Cấu hình được chọn là `thu3`, đạt 64.8 AP50 trên 24 ảnh thật. Chênh lệch so với `real_only` là +6.3 điểm AP50. Việc chọn cấu hình trên cùng 24 ảnh thật qua nhiều lượt có thể ưu tiên cấu hình hợp với đặc điểm riêng của tập đó. Mức chênh cần được kiểm chứng trên một tập ảnh thật riêng để đánh giá khả năng tổng quát hóa.
