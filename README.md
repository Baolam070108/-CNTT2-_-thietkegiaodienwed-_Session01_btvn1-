Bước 1: Tìm 3 điểm chưa hợp lý trên giao diện giỏ hàng
STT	Điểm chưa hợp lý	Heuristic vi phạm	Giải thích
1	Phí giao hàng hiển thị 28.000đ nhưng không tách riêng phụ phí 10.000đ.	#1 – Hiển thị trạng thái	Người dùng không biết phí giao hàng đã bao gồm khoản phụ thu nào.
2	Không có chú thích giải thích phụ phí giờ cao điểm.	#10 – Trợ giúp và giải thích	Người dùng không hiểu vì sao đơn hàng bị cộng thêm 10.000đ lúc 12:20.
3	Tiêu đề "Transaction Record" và nút "Proceed" sử dụng tiếng Anh.	#2 – Khớp với thế giới thực	Ngôn ngữ chưa gần gũi, gây khó hiểu cho người dùng Việt Nam.

Bước 2: Thiết kế lại bảng hóa đơn minh bạch
HÓA ĐƠN ĐẶT MÓN
Nội dung	Thành tiền
Bún chả (55.000đ × 2)	110.000đ
Phí giao hàng tiêu chuẩn	18.000đ
Phụ phí giờ cao điểm (12:20)	+10.000đ
Giảm phí giao hàng (đơn từ 100.000đ)	-15.000đ
Tổng thanh toán	123.000đ

Chú thích: Đơn hàng được đặt lúc 12:20, thuộc khung giờ cao điểm (11:00–13:00), nên phát sinh phụ phí 10.000đ. Đơn hàng có giá trị món từ 100.000đ nên được giảm 15.000đ phí giao hàng.
- Tiêu đề cũ: Transaction Record
- Tiêu đề mới: Chi tiết đơn hàng
- Nút cũ: Proceed
- Nút mới: Đặt hàng

Bước 3: Phân loại UI và UX
Thay đổi	Phân loại	Giải thích
(a) Đổi màu nút Đặt đơn từ xám sang cam.	UI	Thay đổi màu sắc và hình thức hiển thị của giao diện.
(b) Rút ngắn quy trình thanh toán từ 4 bước xuống 2 bước.	UX	Cải thiện quy trình sử dụng, giúp người dùng thanh toán nhanh và thuận tiện hơn.
