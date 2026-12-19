# Digital Evolution V8

[Chạy mô phỏng](https://ledinhtuyen.github.io/digital-evolution/) hoặc mở index.html ngoại tuyến. Không cần cài thư viện.

## Thử nghiệm đầu tiên

1. Tạm dừng, sao chép A sang B rồi bật hạn hán ở B. Hai thế giới chạy cùng tốc độ với các lần lấy mẫu ngẫu nhiên độc lập.
2. Chọn chỉ số quần thể, độ đa dạng Shannon hoặc gene trung bình để so sánh. Mỗi mùa dài 40 giây mô phỏng. Một chu kỳ ngày đêm dài 20 giây.
3. Chọn Quan sát rồi chạm vào sinh vật. Ghim DNA, chọn cá thể thứ hai và mở bảng DNA. Số trong ngoặc thuộc về cá thể đã ghim. Tạm dừng trước khi sửa để giữ nguyên đối tượng.
4. Lưu JSON để tiếp tục cả hai thế giới. CSV lưu tối đa 3.600 mẫu mỗi thế giới, cách nhau một giây. Không lưu chuỗi số ngẫu nhiên nên diễn biến sau khi mở lại sẽ khác.

## Mô hình

- V3 — 9 gene điều chỉnh cơ thể, di chuyển, tiêu hao, tầm nhìn, phòng thủ, tấn công, khả năng ghi nhớ và phát triển não, tuổi thọ, ngụy trang. Loài ăn thịt săn mồi và ăn xác. Loài ăn tạp săn khi đói. Xác trở thành thực vật sau khoảng 7 giây.
- V4 — Biến thể NEAT đơn giản hóa, 9 đầu vào và 3 đầu ra. Mạng truyền thẳng thêm cạnh hoặc tách cạnh để tạo nút. Hai cạnh cùng đầu mút được coi là tương đồng. Lai ghép lấy một số trọng số tương đồng của cá thể cùng loài. Sinh sản phụ thuộc năng lượng, không có vòng xếp hạng theo thế hệ. Trí nhớ ngắn hạn lưu vị trí mồi và nguy hiểm. Khi ăn, cá thể điều chỉnh hệ số từ ký ức tới hướng rẽ. Hệ số này không di truyền.
- V5 — Đêm giảm tầm nhìn. Mùa và hạn hán thay đổi tốc độ mọc cây. Nhiệt độ ảnh hưởng tiêu hao. Hồ làm chậm và bảo vệ con mồi. Khi bật thiên tai, mỗi 90 giây có một thiên thạch hoặc hạn hán.
- V6 — Phân loài theo chế độ ăn, khoảng cách gene và tỉ lệ cạnh chung. Cây loài ghi nhánh phát sinh, phả hệ cá thể theo dòng chính và nguồn lai. Kỷ lục lưu bộ gene của cá thể có nhiều con nhất.
- V7 — Tín hiệu pheromone, hướng đồng loại và ký ức ảnh hưởng hành động. Đồng minh gần tăng sức săn, cha mẹ gần tăng phòng thủ cho con non, cá thể có lợi thế gần nơi sinh. Đây là các quy tắc hỗ trợ, không đảm bảo hành vi tập thể xuất hiện.
- V8 — Công cụ can thiệp, chỉnh DNA, nhân bản, hồ, thiên thạch, bản đồ nhiệt tích lũy, hai thế giới và xuất dữ liệu.

Giới hạn 260 cá thể mỗi thế giới. Tốc độ 100× là mục tiêu tối đa, phụ thuộc thiết bị và quần thể. Mô hình minh họa có thể xảy ra tuyệt chủng. Dùng công cụ thả sinh vật hoặc gene kỷ lục để khôi phục.
