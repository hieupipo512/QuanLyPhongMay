#Phần Mềm Quản Lý Phòng Máy
1. Giới thiệu dự án
Phần Mềm Quản Lý Phòng Máy là ứng dụng desktop được xây dựng bằng Java nhằm hỗ trợ quản lý hoạt động của phòng máy, thường dùng tại quán net hoặc phòng máy tính. Ứng dụng giúp nhân viên theo dõi tình trạng máy, ghi nhận thời gian khách sử dụng, tính tiền, quản lý dịch vụ và tra cứu doanh thu.

Dự án được phát triển bằng NetBeans. Giao diện dự kiến sử dụng Java Swing, dữ liệu được lưu trong MySQL và ứng dụng kết nối với cơ sở dữ liệu qua JDBC.
2. Mục tiêu
- Quản lý tập trung danh sách máy và tình trạng hoạt động.
- Theo dõi khách đang sử dụng máy và thời gian sử dụng.
- Tính tiền sử dụng máy theo đơn giá và thời gian chơi.
- Ghi nhận đồ ăn, thức uống hoặc dịch vụ khách sử dụng.
- Lập hóa đơn và lưu lịch sử giao dịch.
- Hỗ trợ tra cứu, thống kê doanh thu và hoạt động của phòng máy.
3. Đối tượng sử dụng
- Nhân viên: quản lý máy, bắt đầu hoặc kết thúc phiên, gọi dịch vụ và thanh toán.
- Quản lý: quản lý dữ liệu, xem hóa đơn và theo dõi báo cáo doanh thu.
4. Chức năng của phần mềm
4.1. Đăng nhập và phân quyền
- Đăng nhập bằng tên tài khoản và mật khẩu.
- Phân quyền cơ bản giữa quản lý và nhân viên.
- Cho phép đổi mật khẩu hoặc đăng xuất.
4.2. Quản lý máy tính
- Thêm, sửa, xóa và tìm kiếm thông tin máy.
- Lưu mã máy, tên máy, cấu hình và đơn giá theo giờ.
- Theo dõi trạng thái máy:
  - Trống: có thể bắt đầu phiên mới.
  - Đang sử dụng: đang có khách sử dụng.
  - Bảo trì: tạm ngưng phục vụ.
- Không cho bắt đầu phiên trên máy đang sử dụng hoặc đang bảo trì.
4.3. Quản lý khách hàng
- Thêm, sửa, xóa và tìm kiếm khách hàng.
- Lưu mã khách hàng, họ tên và số điện thoại.
- Tra cứu lịch sử phiên sử dụng và hóa đơn của khách hàng.
4.4. Quản lý phiên sử dụng
- Chọn máy và khách hàng để bắt đầu phiên.
- Ghi nhận ngày giờ bắt đầu.
- Kết thúc phiên và ghi nhận ngày giờ kết thúc.
- Tính thời gian sử dụng và tiền máy dựa trên thời lượng cùng đơn giá.
- Cập nhật trạng thái máy sau khi bắt đầu hoặc kết thúc phiên.
4.5. Quản lý dịch vụ
- Quản lý các mặt hàng như nước uống, đồ ăn và dịch vụ khác.
- Lưu mã dịch vụ, tên, đơn giá và số lượng tồn.
- Thêm dịch vụ khách gọi vào phiên đang hoạt động.
- Tính tiền dịch vụ và cập nhật số lượng tồn kho.
4.6. Hóa đơn và thanh toán
- Tạo hóa đơn khi khách kết thúc phiên.
- Hiển thị thông tin khách hàng, máy, thời gian sử dụng, tiền máy và tiền dịch vụ.
- Tính tổng thanh toán.
- Lưu thời gian thanh toán, nhân viên lập hóa đơn và phương thức thanh toán.
- Cho phép tra cứu hóa đơn theo mã, ngày hoặc khách hàng.
4.7. Thống kê và báo cáo
- Thống kê doanh thu theo ngày hoặc tháng.
- Tra cứu số phiên sử dụng trong khoảng thời gian.
- Xem các máy được sử dụng nhiều.
- Theo dõi các dịch vụ đã bán và số lượng tồn kho.
5. Quy trình sử dụng cơ bản
1. Nhân viên đăng nhập vào phần mềm.
2. Chọn một máy đang ở trạng thái Trống.
3. Chọn khách hàng hoặc nhập thông tin khách mới.
4. Bắt đầu phiên; phần mềm ghi nhận thời gian và đổi trạng thái máy thành Đang sử dụng.
5. Trong thời gian sử dụng, nhân viên có thể thêm dịch vụ khách gọi.
6. Khi khách sử dụng xong, nhân viên kết thúc phiên.
7. Phần mềm tính tiền máy, tiền dịch vụ và tổng thanh toán.
8. Nhân viên xác nhận thanh toán; phần mềm lưu hóa đơn và chuyển máy về trạng thái Trống.
6. Công nghệ sử dụng
- Ngôn ngữ: Java
- IDE: NetBeans
- Giao diện: Java Swing
- Cơ sở dữ liệu: MySQL
- Kết nối cơ sở dữ liệu: JDBC
7. Cơ sở dữ liệu dự kiến
Các bảng chính:
- TaiKhoan: tài khoản, mật khẩu và vai trò người dùng.
- MayTinh: thông tin máy, đơn giá và trạng thái.
- KhachHang: thông tin khách hàng.
- PhienSuDung: máy, khách hàng, thời gian bắt đầu và kết thúc.
- DichVu: tên dịch vụ, đơn giá và số lượng tồn.
- ChiTietDichVu: dịch vụ và số lượng được gọi trong mỗi phiên.
- HoaDon: thông tin thanh toán và tổng tiền.
8. Phân công công việc
Thành viên	Nhiệm vụ chính	Các mục cần hoàn thiện
Nguyễn Quốc Trung	Quản lý máy tính và giao diện máy	Thiết kế màn hình danh sách máy; làm chức năng thêm, sửa, xóa và tìm kiếm; hiển thị cấu hình, đơn giá và trạng thái; xử lý đổi trạng thái máy giữa trống, đang sử dụng và bảo trì.
Phạm Trung Hiếu (tôi)	Phiên sử dụng và tính tiền máy	Làm chức năng bắt đầu/kết thúc phiên; ghi nhận thời gian sử dụng; tính tiền máy theo thời lượng và đơn giá; kiểm tra điều kiện máy trước khi bắt đầu phiên; cập nhật trạng thái máy khi phiên thay đổi.
Phạm Văn Đam	Cơ sở dữ liệu và kết nối JDBC	Thiết kế cơ sở dữ liệu MySQL và các bảng; tạo khóa chính, khóa ngoại; cấu hình JDBC; xây dựng chức năng kết nối và thao tác dữ liệu; hỗ trợ tích hợp dữ liệu cho các chức năng của nhóm.
Trần Quốc Thuận	Quản lý khách hàng và dịch vụ	Làm chức năng thêm, sửa, xóa và tìm kiếm khách hàng; quản lý danh sách đồ ăn, thức uống và giá bán; ghi nhận dịch vụ khách gọi; cập nhật số lượng tồn kho.
Lê Nguyễn Minh Trí	Hóa đơn, thống kê và kiểm tra	Thiết kế màn hình hóa đơn; tính tổng tiền máy và dịch vụ; làm chức năng tra cứu hóa đơn và thống kê doanh thu; kiểm tra các chức năng đã tích hợp và ghi nhận lỗi cần sửa.


Công việc chung của nhóm
- Thống nhất yêu cầu và giao diện trước khi lập trình.
- Thống nhất tên lớp, tên bảng và cách trao đổi dữ liệu giữa các phần.
- Tích hợp chức năng của từng thành viên thành một ứng dụng hoàn chỉnh.
- Kiểm tra các luồng sử dụng chính, sửa lỗi và chuẩn bị nội dung báo cáo.
9. Hướng dẫn cài đặt và chạy
1. Cài đặt JDK, NetBeans và MySQL.
2. Tạo cơ sở dữ liệu theo cấu trúc của dự án.
3. Cập nhật tên cơ sở dữ liệu, tài khoản và mật khẩu MySQL trong phần cấu hình kết nối.
4. Thêm thư viện MySQL Connector/J vào dự án nếu cần.
5. Mở dự án trong NetBeans.
6. Chạy lớp chính có phương thức main.
10. Phạm vi phiên bản đầu
Phiên bản đầu tập trung vào đăng nhập cơ bản, quản lý máy, bắt đầu/kết thúc phiên, quản lý dịch vụ và lập hóa đơn. Các chức năng nâng cao như quản lý tài khoản trả trước, in hóa đơn hoặc báo cáo chi tiết có thể được bổ sung sau.
11. Thành viên thực hiện
- Nguyễn Quốc Trung
- Phạm Trung Hiếu
- Phạm Văn Đam
- Trần Quốc Thuận
- Lê Nguyễn Minh Trí
