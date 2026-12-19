# Digital Evolution

Mở index.html trong trình duyệt. Không cần cài thư viện hay máy chủ.

Mỗi cá thể dùng một mạng truyền thẳng 5–6–2 với hàm tanh và 50 tham số. Mạng nhận góc tương đối tới thức ăn gần nhất trong tầm nhìn, cosin của góc đó, độ gần, năng lượng và nhiễu. Hai đầu ra điều khiển góc rẽ và tốc độ. Khi không thấy thức ăn, ba tín hiệu đầu bằng 0.

Mạng ban đầu có phản xạ tìm thức ăn với trọng số ngẫu nhiên quanh giá trị định sẵn. Con sao chép mạng của cá thể sinh ra nó. Thanh đột biến quy định xác suất thay đổi 1–5 tham số mạng và xác suất riêng cho tốc độ tối đa hoặc tầm nhìn. Mạng tiến hóa qua sinh sản và chọn lọc, không cập nhật trong đời cá thể.

Chọn một cá thể để xem tín hiệu. Kích thước phần tô của mỗi nút cho biết độ lớn tín hiệu. Màu đường nối thể hiện dấu trọng số, độ sáng phụ thuộc vào độ lớn đóng góp. Sơ đồ ẩn các hệ số lệch.

## GitHub Pages

Đặt index.html ở thư mục gốc nhánh main. Trong Settings → Pages, chọn Deploy from a branch → main → / (root) → Save.
