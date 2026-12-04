# HƯỚNG DẪN CHẠY DỰ ÁN LAB 3 - MÃ HÓA KHÓA CÔNG KHAI
- Học phần: An toàn và Bảo mật Hệ thống Thông tin
- Sinh viên: Nguyễn Tạ Hiếu
- MSSV: 1150080015
- Lớp: 11_THMT

---

## 1. Cấu trúc thư mục
- `LAB_3MaHoaKhoaCongKhai/`: Maven Project Java Swing (NetBeans)
  - `src/main/java/week_03/`: Chứa 16 lớp Java và 7 JFrame Form (RSA, ECC, RSA+AES, ECDSA, SQL DAO & UI).
  - `pom.xml`: Khai báo thư viện `mssql-jdbc` (`12.8.1.jre11`) và lớp chạy chính `week_03.frm_Menu`.
- `Images/`: 15 ảnh minh chứng kết quả chạy và kiểm thử thực nghiệm.
- `[11_THMT]-Lab3_1150080015-NguyenTaHieu.docx`: Báo cáo thực hành Lab 3 chuẩn hóa.

---

## 2. Cách chạy ứng dụng Java
1. Mở NetBeans -> **Open Project** -> Chọn thư mục `LAB_3MaHoaKhoaCongKhai`.
2. Bài 3.1 (Console): Nhấp phải `RSADemo.java` -> **Run File** (`Shift+F6`), nhập `2048` hoặc `3072`.
3. Chạy toàn bộ giao diện: Bấm **F6** (Run Project) để mở `frm_Menu`:
   - **3.2 RSA (Swing)** (`frm_RSA`)
   - **3.3 ECC** (`frm_ECC`)
   - **3.4 RSA + AES** (`frm_RSA_AES`)
   - **3.5 Chữ ký ECDSA** (`frm_ECC_Signature`)
   - **Kết nối SQL Server** (`frm_KetNoiSQL`) & **Xem lịch sử** (`frm_LichSu`)

---

## 3. Thiết lập Cơ sở dữ liệu SQL Server
1. Khởi tạo CSDL `LAB3_MaHoaKhoaCongKhai` với bảng `dbo.History` và tài khoản `lab3_user` (`SELECT`, `INSERT`).
2. Đảm bảo SQL Server bật Mixed Mode và TCP/IP cổng `14333`.
3. Mở form **Kết nối SQL Server** trên ứng dụng, nhập mật khẩu của `lab3_user` và bấm **Test Connection** trước khi chạy các form mã hóa để ghi lịch sử tự động.
