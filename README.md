# Ôn tập CTDLGT nâng cao

Trang tĩnh hiển thị bốn bài C++ hoàn chỉnh để đọc trên điện thoại.

- Dijkstra tìm đường đi ngắn nhất.
- Sắp xếp struct với Insertion, Selection, Bubble, Interchange, Quick, Merge và Heap Sort. Cách gọi hàm nằm trong chú thích ở `main()`.
- Cây nhị phân tìm kiếm (BST) với dữ liệu sinh viên.
- Prim tìm cây khung nhỏ nhất.

Mở `index.html` để xem. Trang có tô màu code, số dòng, chuyển đến hàm và sao chép code.

## Triển khai Vercel

Import repository, chọn framework `Other`, thư mục gốc là `./`, giữ trống lệnh build và dùng thư mục đầu ra `.`.

## Dữ liệu mẫu

Bài Dijkstra có mẫu `Grap.txt` trong chú thích cuối code. Số 0 biểu thị không có cạnh. Dijkstra yêu cầu trọng số không âm. Mẫu Prim bỏ qua hai cạnh V2–V5 và V5–V7 vì đề gốc thiếu trọng số.

## Code tham khảo

Dijkstra lấy từ Bài 01, Tree từ Bài 40 và Prim dùng bản speed run do người dùng cung cấp, dựa trên Bài 51 trong bộ bài local. Các hàm sắp xếp lấy từ Bài 14, 22, 31, 52–55. Insertion Sort đổi kiểu HangHoa và trường giaXuat sang SinhVien và diemTK để ghép chung. Bổ sung cstdio cho Dijkstra và cstdlib cho Tree để biên dịch độc lập.

Code giữ cách cài đặt của mẫu. Dijkstra mẫu chưa xử lý đầy đủ trường hợp không có đường đi. Prim mẫu có thể in kết quả một phần khi đồ thị không liên thông.
