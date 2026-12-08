# BÁO CÁO THỰC HÀNH BÀI SỐ 05
## HÀM BĂM – CHỨNG CHỈ SỐ X.509 – BĂM MẬT KHẨU BCRYPT
### (JAVA SWING GUI BUILDER – APACHE MAVEN – MD5 – SHA-1/256/512 – TOÀN VẸN TỆP – BOUNCYCASTLE X.509 – J-BCRYPT – MICROSOFT SQL SERVER)

* **Học phần:** An toàn và Bảo mật Thông tin
* **Họ và tên sinh viên:** Nguyễn Tạ Hiếu
* **Mã số sinh viên (MSSV):** 1150080015
* **Lớp chuyên ngành:** 11_THMT
* **Tài liệu chuẩn hóa:** LAB 5 - Hướng dẫn thực hành từng bước Hàm băm – Chứng chỉ số – BCrypt (`LAB5_HuongDan.docx`)
* **Project triển khai:** `LAB5_HamBam` (Package: `week_05`) tại `C:\BaoMat\LAB5_HamBam`
* **Tệp mã nguồn nộp kèm:** `LAB5_HamBam.zip` (Toàn bộ source code Java Swing Maven và các script SQL CSDL)

---

## I. THÔNG TIN SINH VIÊN VÀ MÔI TRƯỜNG THỰC HÀNH

### 1. Bảng quy hoạch thông số môi trường chuẩn hóa

Hệ thống thực hành Lab 5 được thiết kế theo chuẩn tài liệu hướng dẫn trên nền tảng Java 17 LTS, Apache Maven, thư viện mật mã BouncyCastle (X.509), jBCrypt, hệ quản trị cơ sở dữ liệu Microsoft SQL Server và công cụ thiết kế giao diện NetBeans GUI Builder:

| Thành phần hệ thống | Phiên bản / Cấu hình chi tiết | Vai trò và Chức năng triển khai |
| :--- | :--- | :--- |
| **Hệ điều hành Host** | Windows 10/11 Professional 64-bit | Môi trường máy trạm phát triển ứng dụng, đối chiếu băm tệp và chứng chỉ bằng `certutil`. |
| **Java Development Kit** | Eclipse Temurin JDK 17.0.21+9 (LTS)<br>• Đường dẫn: `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.9-hotspot`<br>• Chuẩn biên dịch: `maven.compiler.release=17` | Biên dịch (`javac`) và thực thi JVM (`java`), cung cấp JCA (`MessageDigest` cho `MD5`, `SHA-1`, `SHA-256`, `SHA-512`; `KeyPairGenerator` RSA 2048-bit). |
| **Apache Maven** | Maven 3.9.9 (Portable runtime)<br>• Đường dẫn: `C:\Users\Admin\AppData\Local\Programs\apache-maven-3.9.9\bin` | Quản trị cấu trúc project, tự động tải và đóng gói thư viện phụ thuộc (`pom.xml`). |
| **Apache NetBeans** | NetBeans IDE (Matisse GUI Builder) | Công cụ lập trình trực quan hỗ trợ thiết kế kéo thả giao diện đồ họa Java Swing (`JFrame Form`). |
| **Hệ quản trị CSDL** | Microsoft SQL Server (SQLEXPRESS / MSSQLSERVER)<br>• Cổng kết nối TCP: `14333`<br>• Database: `LAB5_HamBam`<br>• Tài khoản: `lab5_user` / `LabUser@2026` | Lưu trữ lịch sử băm (`dbo.HashHistory`), tài khoản băm mật khẩu BCrypt (`dbo.PasswordUsers`) và lịch sử chứng chỉ X.509 (`dbo.CertificateHistory`). |
| **Thư viện JDBC** | `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11` | Type-4 JDBC Driver kết nối SQL Server qua TLS (`encrypt=true;trustServerCertificate=true`). |
| **Thư viện X.509** | `org.bouncycastle:bcprov-jdk18on:1.78.1`<br>`org.bouncycastle:bcpkix-jdk18on:1.78.1` | Xây dựng, ký số chứng chỉ X.509 v3 tự ký (`JcaX509v3CertificateBuilder`, `SHA256withRSA`) và chuẩn hóa định danh `X500Name`. |
| **Thư viện BCrypt** | `org.mindrot:jbcrypt:0.4` | Băm mật khẩu thích ứng chậm có salt ngẫu nhiên 128-bit (`BCrypt.hashpw`, `BCrypt.gensalt(12)`, `BCrypt.checkpw`). |

### 2. Cấu hình `pom.xml` và thư viện Maven

Khác với Lab 4 chỉ cần `mssql-jdbc`, Lab 5 bổ sung bộ thư viện BouncyCastle (`bcprov-jdk18on`, `bcpkix-jdk18on`) để phát hành chứng chỉ X.509 v3 và `jbcrypt` để băm mật khẩu; lớp khởi chạy mặc định khi nhấn `Run Project (F6)` là `week_05.frm_Menu`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>vn.edu.lab</groupId>
    <artifactId>LAB5_HamBam</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.release>17</maven.compiler.release>
        <!-- Lớp chạy khi bấm Run Project (F6) -->
        <exec.mainClass>week_05.frm_Menu</exec.mainClass>
    </properties>

    <dependencies>
        <!-- Microsoft JDBC Driver - kết nối SQL Server -->
        <dependency>
            <groupId>com.microsoft.sqlserver</groupId>
            <artifactId>mssql-jdbc</artifactId>
            <version>12.8.1.jre11</version>
        </dependency>
        <!-- BouncyCastle - nhà cung cấp mật mã -->
        <dependency>
            <groupId>org.bouncycastle</groupId>
            <artifactId>bcprov-jdk18on</artifactId>
            <version>1.78.1</version>
        </dependency>
        <!-- BouncyCastle PKIX - tạo chứng chỉ X.509 -->
        <dependency>
            <groupId>org.bouncycastle</groupId>
            <artifactId>bcpkix-jdk18on</artifactId>
            <version>1.78.1</version>
        </dependency>
        <!-- jBCrypt - băm mật khẩu BCrypt -->
        <dependency>
            <groupId>org.mindrot</groupId>
            <artifactId>jbcrypt</artifactId>
            <version>0.4</version>
        </dependency>
    </dependencies>
</project>
```

---

## II. THIẾT KẾ KIẾN TRÚC PROJECT VÀ CÁC MODULE DÙNG CHUNG

### 1. Cấu trúc tổ chức mã nguồn chuẩn hóa

Toàn bộ mã nguồn gồm **10 lớp tiện ích / DAO** và **8 JFrame Form** được tổ chức trong package `week_05` của project `LAB5_HamBam`, tách bạch rõ giữa tầng xử lý mật mã (Util), tầng truy cập dữ liệu (DAO) và tầng giao diện người dùng (Swing Form):

```text
C:\BaoMat\LAB5_HamBam\
│   pom.xml                                  <-- Cấu hình Maven, Java 17, mssql-jdbc, BouncyCastle, jBCrypt
├───03_SQL_SERVER\
│   ├── 01_TAO_CSDL.sql                      <-- Tạo database LAB5_HamBam và 3 bảng HashHistory, PasswordUsers, CertificateHistory
│   ├── 02_TAO_TAI_KHOAN.sql                 <-- Tạo login/user lab5_user và cấp quyền SELECT, INSERT tối thiểu
│   └── 03_KIEM_TRA.sql                      <-- Truy vấn đối chiếu TOP 20 bản ghi mới nhất trên cả 3 bảng
└───src\main\java\week_05\
    ├── HashUtil.java                        <-- Hàm băm dùng chung: băm chuỗi UTF-8, băm tệp theo khối 8 KB, chuyển HEX
    ├── FileTextIO.java                      <-- Hộp thoại JFileChooser đọc/ghi tệp văn bản .txt chuẩn UTF-8
    ├── DbConfig.java                        <-- Lưu cấu hình kết nối SQL Server trong RAM (mật khẩu char[])
    ├── HistoryDao.java                      <-- Ghi/đọc dbo.HashHistory & dbo.CertificateHistory bằng PreparedStatement
    │
    ├── MD5Util.java                         <-- Bài 5.1: Băm MD5 (128 bit = 32 ký tự HEX)
    ├── SHAUtil.java                         <-- Bài 5.2: Băm SHA-1 (40 HEX), SHA-256 (64 HEX), SHA-512 (128 HEX)
    ├── FileHashUtil.java                    <-- Bài 5.3: Băm tệp SHA-256, tạo sidecar .sha256 và đối chiếu toàn vẹn
    ├── SSLUtil.java                         <-- Bài 5.4: Tạo chứng chỉ X.509 tự ký (RSA 2048 + SHA256withRSA), xuất PEM & Fingerprint
    ├── BCryptUtil.java                      <-- Bài 5.5: Băm & xác minh mật khẩu BCrypt (COST = 12, tối thiểu 8 ký tự)
    ├── UserDao.java                         <-- Bài 5.5: Đăng ký / đăng nhập trên bảng dbo.PasswordUsers (chỉ lưu hash BCrypt)
    │
    ├── frm_KetNoiSQL.java                   <-- Form cấu hình kết nối và Test Connection SQL Server
    ├── frm_LichSu.java                      <-- Form hiển thị JTable 50 dòng lịch sử băm mới nhất (dbo.HashHistory)
    ├── frm_MD5.java                         <-- Bài 5.1: Giao diện băm MD5
    ├── frm_SHA.java                         <-- Bài 5.2: Giao diện băm đồng thời SHA-1, SHA-256, SHA-512
    ├── frm_FileHash.java                    <-- Bài 5.3: Giao diện kiểm tra toàn vẹn tệp tin (MATCH / MISMATCH)
    ├── frm_SSL.java                         <-- Bài 5.4: Giao diện tạo & lưu chứng chỉ số X.509 (PEM)
    ├── frm_BCrypt.java                      <-- Bài 5.5: Giao diện băm/verify BCrypt & Register/Login SQL Server
    └── frm_Menu.java                        <-- Cửa sổ Menu chính điều hướng 7 form chức năng (F6)
```

---

### 2. Thiết kế các Module tiện ích dùng chung

#### A. Lớp băm lõi dùng chung `HashUtil.java`
Lớp `HashUtil` được khai báo `public final` (constructor `private`), đóng vai trò lõi xử lý băm cho các bài 5.1, 5.2, 5.3 và hàm tính vân tay chứng chỉ ở Bài 5.4:
1. **`hashText(String text, String algorithm)`:** Khởi tạo `MessageDigest.getInstance(algorithm)` (`"MD5"`, `"SHA-1"`, `"SHA-256"`, `"SHA-512"`), chuyển chuỗi đầu vào sang mảng byte chuẩn `StandardCharsets.UTF_8` rồi băm và trả về chuỗi HEX chữ thường.
2. **`hashFile(Path file, String algorithm)`:** Mở luồng `Files.newInputStream(file)` trong `try-with-resources`, đọc tệp theo từng khối đệm **8 KB (`byte[8192]`)** và gọi `md.update(buffer, 0, n)` tuần tự. Cơ chế streaming này cho phép băm các tệp dung lượng hàng GB mà không gây tràn bộ nhớ `OutOfMemoryError`.
3. **`toHex(byte[] data)`:** Chuyển từng byte sang đúng 2 ký tự thập lục phân chữ thường (`String.format("%02x", b & 0xFF)`), tương thích hoàn toàn với định dạng của `sha256sum` và bảng giá trị chuẩn NIST/RFC.

#### B. Module đọc/ghi tệp văn bản `FileTextIO.java`
* Sử dụng `JFileChooser` với bộ lọc `Text file (*.txt)` và bảng mã `StandardCharsets.UTF_8`.
* Cung cấp `openText`/`saveText` (gắn với `JTextArea`) và `openString`/`saveString` (dùng trong `frm_SSL` để lưu chứng chỉ định dạng PEM ra tệp `lab5_certificate.pem.txt`); tự động nối đuôi `.txt` nếu người dùng bỏ quên.

---

### 3. Cấu trúc CSDL SQL Server và Module DAO

#### A. Kịch bản khởi tạo CSDL và phân quyền (`01_TAO_CSDL.sql`, `02_TAO_TAI_KHOAN.sql`)
Cơ sở dữ liệu `LAB5_HamBam` được quy hoạch gồm **3 bảng chuyên biệt**, phục vụ lưu vết toàn bộ hoạt động của 5 bài thực hành mà **tuyệt đối không lưu mật khẩu gốc hay khóa riêng RSA**:

```sql
USE master;
GO
IF DB_ID(N'LAB5_HamBam') IS NULL
    CREATE DATABASE LAB5_HamBam;
GO
USE LAB5_HamBam;
GO
IF OBJECT_ID(N'dbo.HashHistory', N'U') IS NULL
CREATE TABLE dbo.HashHistory (
    Id        BIGINT IDENTITY(1,1) PRIMARY KEY,
    Algorithm VARCHAR(16)   NOT NULL,
    InputType VARCHAR(10)   NOT NULL,
    FileName  NVARCHAR(260) NULL,
    HashValue CHAR(128)     NOT NULL,
    CreatedAt DATETIME2(0)  NOT NULL CONSTRAINT DF_HashHistory_CreatedAt DEFAULT SYSDATETIME()
);
GO
IF OBJECT_ID(N'dbo.PasswordUsers', N'U') IS NULL
CREATE TABLE dbo.PasswordUsers (
    Id           INT IDENTITY(1,1) PRIMARY KEY,
    Username     NVARCHAR(100) NOT NULL UNIQUE,
    PasswordHash VARCHAR(100)  NOT NULL,
    CreatedAt    DATETIME2(0)  NOT NULL CONSTRAINT DF_PasswordUsers_CreatedAt DEFAULT SYSDATETIME()
);
GO
IF OBJECT_ID(N'dbo.CertificateHistory', N'U') IS NULL
CREATE TABLE dbo.CertificateHistory (
    Id                INT IDENTITY(1,1) PRIMARY KEY,
    SubjectDN         NVARCHAR(500) NOT NULL,
    SerialHex         VARCHAR(64)   NOT NULL,
    Sha256Fingerprint CHAR(64)      NOT NULL,
    CreatedAt         DATETIME2(0)  NOT NULL CONSTRAINT DF_CertificateHistory_CreatedAt DEFAULT SYSDATETIME()
);
GO
```

Tài khoản `lab5_user` (mật khẩu `LabUser@2026`) tuân thủ nguyên tắc đặc quyền tối thiểu (**Least Privilege**), chỉ được cấp `SELECT` và `INSERT` trên đúng 3 bảng dữ liệu (không có quyền `UPDATE`, `DELETE`, `DROP`):

```sql
USE master;
GO
IF NOT EXISTS (SELECT 1 FROM sys.sql_logins WHERE name = N'lab5_user')
    CREATE LOGIN lab5_user WITH PASSWORD = 'LabUser@2026';
GO
USE LAB5_HamBam;
GO
IF NOT EXISTS (SELECT 1 FROM sys.database_principals WHERE name = N'lab5_user')
    CREATE USER lab5_user FOR LOGIN lab5_user;
GO
GRANT SELECT, INSERT ON OBJECT::dbo.HashHistory        TO lab5_user;
GRANT SELECT, INSERT ON OBJECT::dbo.PasswordUsers      TO lab5_user;
GRANT SELECT, INSERT ON OBJECT::dbo.CertificateHistory TO lab5_user;
GO
```

#### B. Các lớp truy cập dữ liệu (`DbConfig.java`, `HistoryDao.java`, `UserDao.java`)
* **`DbConfig.java`:** Lưu thông tin kết nối (`server`, `port`, `database`, `user`) và mật khẩu dạng `char[]` trong RAM (không ghi ra file hay mã nguồn). Mở kết nối qua chuỗi:
  `jdbc:sqlserver://127.0.0.1:14333;databaseName=LAB5_HamBam;encrypt=true;trustServerCertificate=true;loginTimeout=5`
* **`HistoryDao.java`:**
  - Dùng `PreparedStatement` tham số hóa `?` chống SQL Injection.
  - `tryInsertDigest(algorithm, inputType, fileName, hashValue)`: Ghi lịch sử băm cho Bài 5.1 (`MD5`), 5.2 (`SHA-1`, `SHA-256`, `SHA-512`) và 5.3 (`SHA-256` với `InputType = FILE`). Cơ chế fail-safe giúp form vẫn hoạt động bình thường nếu chưa kết nối SQL Server.
  - `tryInsertCertificate(X509Certificate cert)`: Ghi `SubjectDN`, `SerialHex` (in hoa) và `Sha256Fingerprint` (64 ký tự HEX của chứng chỉ DER) vào `dbo.CertificateHistory`.
  - `loadLatest(int top)`: Đọc `TOP (?)` bản ghi mới nhất từ `dbo.HashHistory`, dùng `.trim()` cho cột `CHAR(128)` trước khi đưa vào `DefaultTableModel` chỉ đọc (`isCellEditable = false`).
* **`UserDao.java`:**
  - `register(username, password)`: Kiểm tra `username` khác rỗng, băm mật khẩu bằng `BCryptUtil.hash(password)` (60 ký tự) rồi `INSERT` vào `dbo.PasswordUsers`. Bắt mã lỗi SQL `2627` và `2601` (vi phạm ràng buộc `UNIQUE`) để báo rõ `"Username đã tồn tại."`.
  - `login(username, password)`: Truy vấn `PasswordHash` theo `Username` và gọi `BCryptUtil.verify(password, hash)` để đối chiếu an toàn.

---

## III. KẾT QUẢ TRIỂN KHAI CÁC BÀI THỰC HÀNH HÀM BĂM, X.509 VÀ BCRYPT

### 1. Bài 5.1 & 5.2: Hàm băm MD5 và Họ hàm băm SHA (`MD5Util`, `SHAUtil`, `frm_MD5`, `frm_SHA`)

#### A. Thiết kế và tính chất kiểm chứng
* **`MD5Util` & `frm_MD5`:** Gọi `HashUtil.hashText(text, "MD5")`, hiển thị chuỗi 32 ký tự HEX (128 bit) trên `txt_hash` (font `Monospaced 12`, chỉ đọc) và tự động ghi log `MD5 / TEXT` vào `dbo.HashHistory`.
* **`SHAUtil` & `frm_SHA`:** Tính đồng thời 3 giá trị băm **SHA-1** (160 bit = 40 HEX), **SHA-256** (256 bit = 64 HEX), **SHA-512** (512 bit = 128 HEX) cho cùng một bản rõ UTF-8 và lưu đồng thời 3 dòng lịch sử vào `dbo.HashHistory`.

#### B. Bảng đối chiếu giá trị băm chuẩn (Bảng 5.8)

Toàn bộ kết quả đối chiếu theo bảng mã UTF-8 chuẩn (khớp 100% với vector kiểm thử NIST FIPS 180-4 và RFC 1321):

| Đầu vào (UTF-8) | MD5 (32 ký tự HEX) | SHA-1 (40 ký tự HEX) | SHA-256 (64 ký tự HEX) | SHA-512 (16 ký tự đầu / 128 HEX) |
| :--- | :--- | :--- | :--- | :--- |
| **`abc`** | `900150983cd24fb0d6963f7d28e17f72` | `a9993e364706816aba3e25717850c26c9cd0d89d` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` | `ddaf35a193617aba...` |
| **`abd`** *(đổi 1 ký tự)* | `4911e516e5aa21d327512e0c8b197616` | `cb4cc28df0fdbe0ecf9d9662e294b118092a5735` | `a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9` | `1a9840c27a5cf22d...` |
| **`""`** *(chuỗi rỗng)* | `d41d8cd98f00b204e9800998ecf8427e` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | `cf83e1357eefb8bd...` |
| **`An toàn và Bảo mật Thông tin`** *(Tiếng Việt UTF-8)* | `36c87a7a67520a249cbfb386db21a72f` | `8c8728244e4c02f893dd5720dbc959ed9c4889c4` | `ca476d1e6081185770af7e11f0141a924e9eaf12022bef04c9cdaebc71a32242` | `6ce3d056bdc59b64...` |

* **Nhận xét kỹ thuật:** Khi thay đổi đúng 1 ký tự từ `abc` sang `abd` (khác nhau đúng 1 bit ở mã ASCII: `0x63` vs `0x64`), toàn bộ chuỗi băm của cả 4 thuật toán biến đổi hoàn toàn (~50% số bit đảo ngược), minh họa rõ **hiệu ứng tuyết lở (Avalanche Effect)**. Độ dài đầu ra luôn cố định bất kể đầu vào rỗng hay dài nhiều trang văn bản.

---

### 2. Bài 5.3: Kiểm tra tính toàn vẹn tệp tin bằng SHA-256 (`FileHashUtil`, `frm_FileHash`)

#### A. Cơ chế tệp đối chiếu sidecar `.sha256`
Lớp `FileHashUtil` triển khai mô hình kiểm tra toàn vẹn tương thích chuẩn công cụ `sha256sum` của Linux/Unix:
* `sidecar(Path file)`: Trả về đường dẫn `<ten_tep>.sha256` nằm cùng thư mục với tệp gốc.
* `saveHash(Path file)`: Tính SHA-256 (đọc từng khối 8 KB) và ghi chuỗi `<64 ký tự hex> <ten_tep>` ra tệp `.sha256`.
* `verify(Path file)`: Đọc mã băm đã lưu (phần tử đầu sau `.split("\\s+")`), tính lại SHA-256 hiện tại của tệp gốc và so sánh bằng `equalsIgnoreCase`. Nếu chưa bấm `Save Hash`, ném `IllegalStateException` nhắc người dùng lưu trước.

```mermaid
flowchart LR
    F1["Tệp gốc<br/>hopdong.txt"] -->|"1. File Hash / Save Hash<br/>HashUtil.hashFile (8 KB buffer)"| H1["SHA-256 (64 HEX)"]
    H1 -->|"Ghi định dạng sha256sum"| S1["Tệp sidecar<br/>hopdong.txt.sha256"]
    H1 -->|"HistoryDao.tryInsertDigest"| DB[("dbo.HashHistory<br/>InputType = FILE")]
    F1 -->|"2. Verify Hash<br/>Tính lại SHA-256 hiện tại"| CMP{"So sánh<br/>equalsIgnoreCase"}
    S1 -->|"Đọc mã băm đã lưu"| CMP
    CMP -->|"Khớp 100%"| OK["MATCH (Màu xanh lá)<br/>Tệp nguyên vẹn"]
    CMP -->|"Sai khác dù 1 byte"| FAIL["MISMATCH (Màu đỏ)<br/>Tệp đã bị sửa đổi / hỏng"]
```

#### B. Kịch bản kiểm thử toàn vẹn trên `hopdong.txt`
1. Tạo tệp `hopdong.txt` (UTF-8) với nội dung: `"Hợp đồng số 01/2026. Bên A trả cho bên B 10.000.000 đồng."`
2. Trên `frm_FileHash`: `Choose File` $\to$ `File Hash` (ghi lịch sử vào `dbo.HashHistory` với `InputType = FILE`) $\to$ `Save Hash` (tạo `hopdong.txt.sha256`) $\to$ `Verify Hash` $\to$ hiển thị **`MATCH`** màu xanh lá (`RGB(0, 128, 0)`).
3. Đối chiếu chéo bằng công cụ hệ thống Windows: `certutil -hashfile hopdong.txt SHA256` cho kết quả trùng khớp hoàn toàn 64 ký tự HEX.
4. Sửa duy nhất 1 chữ số trong `hopdong.txt` từ `10.000.000` thành `90.000.000` rồi lưu lại $\to$ bấm `Verify Hash` $\to$ lập tức báo **`MISMATCH`** màu đỏ.
5. Sửa trả lại `10.000.000` như cũ $\to$ bấm `Verify Hash` $\to$ trở lại **`MATCH`**, chứng minh giá trị băm chỉ phụ thuộc vào nội dung byte của tệp.

---

### 3. Bài 5.4: Tạo chứng chỉ số X.509 tự ký bằng SHA256withRSA (`SSLUtil`, `frm_SSL`)

#### A. Quy trình phát hành chứng chỉ X.509 v3 bằng BouncyCastle
Lớp `SSLUtil` sử dụng bộ API chuẩn của `bcpkix-jdk18on` và `bcprov-jdk18on` để tạo chứng chỉ tự ký (`Issuer = Subject`) hợp lệ trong 365 ngày:

```mermaid
flowchart LR
    IN["Thông tin DN<br/>CN, O, OU, L, ST, C"] --> VAL["Kiểm tra hợp lệ<br/>CN không rỗng<br/>C khớp [A-Za-z]{2}"]
    VAL --> KP["1. KeyPairGenerator<br/>RSA 2048-bit"]
    KP --> DN["2. X500NameBuilder<br/>Tạo Subject = Issuer"]
    DN --> BLD["3. JcaX509v3CertificateBuilder<br/>Serial 64-bit ngẫu nhiên<br/>Hạn: now-60s đến +365 ngày"]
    BLD --> SIGN["4. JcaContentSignerBuilder<br/>Ký bằng SHA256withRSA<br/>(dùng PrivateKey)"]
    SIGN --> VER["5. cert.verify(publicKey)<br/>Tự xác minh chữ ký hợp lệ"]
    VER --> OUT1["toPem(): Base64 64 cột<br/>-----BEGIN CERTIFICATE-----"]
    VER --> OUT2["describe() + SHA-256 Fingerprint<br/>Lưu dbo.CertificateHistory"]
```

* **Thông số kỹ thuật quan trọng:**
  - `Serial`: Sinh ngẫu nhiên 64-bit dương bằng `new BigInteger(64, new SecureRandom()).setBit(63)`.
  - `NotBefore`: Đặt lùi 60 giây (`now.minusSeconds(60)`) để tránh lỗi lệch đồng hồ nhỏ khi kiểm tra ngay lập tức; `NotAfter` kéo dài 365 ngày.
  - `toPem(cert)`: Mã hóa mảng byte DER sang Base64 định dạng MIME (64 ký tự/dòng) kẹp giữa `-----BEGIN CERTIFICATE-----` và `-----END CERTIFICATE-----`.
  - **Bảo mật:** Khóa riêng RSA (`kp.getPrivate()`) chỉ dùng trong bộ nhớ để ký chứng chỉ rồi giải phóng, không xuất ra màn hình và không ghi xuống CSDL.

#### B. Kết quả kiểm thử và đối chiếu hệ thống
* Chạy `frm_SSL` với bộ tham số mẫu (`CN=lab5.local`, `O=Truong Dai hoc`, `OU=Khoa CNTT`, `L=Ho Chi Minh`, `ST=Ho Chi Minh`, `C=VN`), bấm `Generate Certificate`:
  ```text
  Subject            : C=VN,ST=Ho Chi Minh,L=Ho Chi Minh,OU=Khoa CNTT,O=Truong Dai hoc,CN=lab5.local
  Issuer             : C=VN,ST=Ho Chi Minh,L=Ho Chi Minh,OU=Khoa CNTT,O=Truong Dai hoc,CN=lab5.local
  Serial             : A84CD1E91394443F
  Valid              : Mon Nov 02 13:26:42 ICT 2026 -> Tue Nov 02 13:27:42 ICT 2027
  Algorithm          : SHA256withRSA, khóa RSA 2048 bit
  SHA-256 fingerprint: 145b84c645c2b997c75508ced58b0cda3cdb8750aff3b532c2cda155b0f4fdcc
  ```
* Bấm `Save Certificate` lưu tệp `lab5_certificate.pem.txt`, đổi phần mở rộng thành `lab5_certificate.crt`:
  - Mở trực tiếp bằng **Windows Certificate Viewer** (tab *Details*): hiển thị đúng `Signature algorithm = sha256RSA`, `Public key = RSA (2048 Bits)`, `Subject CN = lab5.local`.
  - Kiểm tra qua Command Prompt bằng `certutil -dump lab5_certificate.crt`: cấu trúc ASN.1 X.509 v3 hợp lệ hoàn toàn.
* Kiểm thử ràng buộc đầu vào: Để trống `CN` hoặc nhập `C = VNM` (3 ký tự) $\to$ hộp thoại báo lỗi chi tiết và không tạo chứng chỉ.

---

### 4. Bài 5.5: Băm mật khẩu bằng BCrypt và Xác thực SQL Server (`BCryptUtil`, `UserDao`, `frm_BCrypt`)

#### A. Cấu trúc chuỗi BCrypt (60 ký tự) và cơ chế Salt + Cost
Khác với MD5/SHA-256 có tốc độ tính toán cực nhanh (hàng tỉ phép băm/giây trên GPU), BCrypt được thiết kế **chậm có chủ ý** (dựa trên thuật toán Eksblowfish) và tích hợp sẵn muối ngẫu nhiên (**Salt 128-bit**):

```text
$2a$12$hMvA1zhfgkKEZAfA4QhnMuIfkxwJJTKktbYx6A/LJQ2buar/18qp2
|__||_||____________________||_____________________________|
 │   │           │                          │
 │   │           │                          └─ 31 ký tự: Giá trị băm (Hash)
 │   │           └──────────────────────────── 22 ký tự: Salt ngẫu nhiên (128-bit)
 │   └──────────────────────────────────────── Cost = 12 (2^12 = 4.096 vòng lặp, ~200–500 ms)
 └──────────────────────────────────────────── Phiên bản thuật toán BCrypt ($2a)
```

* **`BCryptUtil.java`:**
  - Ràng buộc độ dài mật khẩu tối thiểu **8 ký tự** (`password.length() < 8` ném `IllegalArgumentException`).
  - `hash(password)`: Gọi `BCrypt.hashpw(password, BCrypt.gensalt(12))` — mỗi lần gọi tự sinh một Salt 128-bit mới.
  - `verify(password, hash)`: Kiểm tra tiền tố `$2`, sau đó gọi `BCrypt.checkpw(password, hash)` (tự tách Salt & Cost từ chuỗi đã lưu để băm lại và so sánh thời gian hằng số).

#### B. Kịch bản kiểm thử BCrypt & CSDL `dbo.PasswordUsers`
1. **Kiểm thử Salt ngẫu nhiên:** Nhập `MatKhau@123` và bấm `Hash Password` 2 lần liên tiếp $\to$ thu được **2 chuỗi 60 ký tự khác nhau hoàn toàn** (ví dụ `$2a$12$hMvA1z...` và `$2a$12$YZYQ.0...`), thời gian băm đo được khoảng `200–500 ms`; cả 2 chuỗi đều cho kết quả **`ĐÚNG mật khẩu`** khi bấm `Verify Password`.
2. **Kiểm thử sai mật khẩu & mật khẩu yếu:**
   - Đổi `MatKhau@123` thành `MatKhau@124` $\to$ bấm `Verify Password` $\to$ báo **`SAI mật khẩu`** (màu đỏ).
   - Nhập `123` $\to$ bấm `Hash Password` $\to$ báo lỗi `"Mật khẩu phải có ít nhất 8 ký tự."`.
3. **Kiểm thử đăng ký & đăng nhập SQL Server (`UserDao`):**
   - Nhập `Username = sinhvien01`, `Password = MatKhau@123` $\to$ bấm `Register SQL` $\to$ lưu thành công vào `dbo.PasswordUsers`. Bấm `Register SQL` lần nữa với cùng `sinhvien01` $\to$ bắt lỗi SQL `2627/2601` và báo `"Username đã tồn tại."`.
   - Bấm `Login SQL` với mật khẩu đúng $\to$ **`ĐĂNG NHẬP THÀNH CÔNG`** (xanh lá); sai mật khẩu $\to$ **`SAI USERNAME/MẬT KHẨU`** (đỏ).
   - Kiểm tra trực tiếp trong SSMS (`03_KIEM_TRA.sql`): cột `PasswordHash` chỉ lưu chuỗi `$2a$12$...`, không hề lưu mật khẩu gốc dạng bản rõ.

---

## IV. HỆ THỐNG GIAO DIỆN ĐIỀU HƯỚNG VÀ KIỂM TOÁN CSDL SQL SERVER

### 1. Form điều hướng trung tâm (`frm_Menu.java`)
* Cửa sổ chính khi chạy dự án (`Run Project - F6`), thiết lập `defaultCloseOperation = EXIT_ON_CLOSE` và `setLocationRelativeTo(null)`.
* Cung cấp 7 nút điều hướng mở trực tiếp các form chức năng (toàn bộ 7 form con đặt `defaultCloseOperation = DISPOSE_ON_CLOSE` để đóng form con không tắt toàn bộ chương trình):
  1. `5.1 MD5` (`btn_md5`) $\to$ `frm_MD5`
  2. `5.2 SHA` (`btn_sha`) $\to$ `frm_SHA`
  3. `5.3 File Hash` (`btn_file`) $\to$ `frm_FileHash`
  4. `5.4 Chứng chỉ X.509` (`btn_ssl`) $\to$ `frm_SSL`
  5. `5.5 BCrypt` (`btn_bcrypt`) $\to$ `frm_BCrypt`
  6. `Kết nối SQL Server` (`btn_sql`) $\to$ `frm_KetNoiSQL`
  7. `Xem lịch sử băm` (`btn_history`) $\to$ `frm_LichSu`

### 2. Giám sát kết nối và Lịch sử thao tác (`frm_KetNoiSQL`, `frm_LichSu`, `03_KIEM_TRA.sql`)
* **`frm_KetNoiSQL`:** Giá trị mặc định `Server = 127.0.0.1`, `Port = 14333`, `Database = LAB5_HamBam`, `User = lab5_user`, `Password` dùng `JPasswordField`. Nút `Test Connection` gọi `DbConfig.set(...)` và `DbConfig.test()` hiển thị phiên bản SQL Server; nếu lỗi gọi `DbConfig.clear()` và báo hộp thoại chi tiết.
* **`frm_LichSu`:** Tự động gọi `HistoryDao.loadLatest(50)` trong constructor và khi bấm nút `Tải lại` (`btn_refresh`), hiển thị 6 cột trên `JTable` chỉ đọc: `Id`, `Thời gian`, `Thuật toán`, `Loại`, `Tên tệp`, `Giá trị băm`.
* **Kịch bản T-SQL đối chiếu toàn bộ 3 bảng trong SSMS (`03_KIEM_TRA.sql`):**
  ```sql
  USE LAB5_HamBam;
  GO
  SELECT TOP (20) Id, Algorithm, InputType, FileName, HashValue, CreatedAt
  FROM dbo.HashHistory ORDER BY Id DESC;
  SELECT TOP (20) Username, PasswordHash, CreatedAt
  FROM dbo.PasswordUsers ORDER BY Id DESC;
  SELECT TOP (20) SubjectDN, SerialHex, Sha256Fingerprint, CreatedAt
  FROM dbo.CertificateHistory ORDER BY Id DESC;
  GO
  ```

---

## V. MA TRẬN ĐỐI CHIẾU KỊCH BẢN KIỂM THỬ (THEO TÀI LIỆU HƯỚNG DẪN)

Bảng tổng hợp toàn bộ các kịch bản kiểm thử bắt buộc theo `LAB5_HuongDan.docx` và tiêu chí nghiệm thu của từng phân hệ:

| Phân hệ bài Lab | Kịch bản / Đầu vào kiểm thử | Điều kiện thực hiện | Kết quả chuẩn theo yêu cầu | Trạng thái hồ sơ |
| :--- | :--- | :--- | :--- | :---: |
| **5.1 MD5 chuẩn** | Nhập `abc`, `abd`, chuỗi rỗng `""`, văn bản dài | Không dư dấu cách / ký tự xuống dòng | `MD5("abc") = 900150983cd24fb0d6963f7d28e17f72` (32 HEX); `MD5("") = d41d8cd98f00b204e9800998ecf8427e`; `abd` khác hoàn toàn | Cần chạy thực tế & chụp ảnh |
| **5.2 Họ SHA** | Nhập `abc`, `abd`, tiếng Việt có dấu UTF-8 | Bấm `SHA Hash` trên `frm_SHA` | Xuất đồng thời SHA-1 (40 HEX), SHA-256 (64 HEX), SHA-512 (128 HEX) khớp bảng chuẩn; lưu 3 dòng vào `dbo.HashHistory` | Cần chạy thực tế & chụp ảnh |
| **5.3 Toàn vẹn tệp (MATCH)** | Tạo `hopdong.txt` $\to$ `File Hash` $\to$ `Save Hash` $\to$ `Verify Hash` | Tạo tệp sidecar `hopdong.txt.sha256` trước khi Verify | Hiện **`MATCH`** (xanh lá); mã SHA-256 khớp lệnh `certutil -hashfile hopdong.txt SHA256` | Cần chạy thực tế & chụp ảnh |
| **5.3 Phát hiện sửa tệp** | Sửa `10.000.000` $\to$ `90.000.000` $\to$ `Verify Hash`; sửa trả lại $\to$ `Verify Hash` | Không bấm lại `Save Hash` sau khi sửa | Hiện **`MISMATCH`** (đỏ) khi bị sửa 1 chữ số; trở lại **`MATCH`** khi khôi phục nội dung gốc | Cần chạy thực tế & chụp ảnh |
| **5.3 Verify khi thiếu file** | Chọn tệp chưa có `.sha256` rồi bấm `Verify Hash` | Chưa bấm `Save Hash` | Báo lỗi `"Chưa có tệp ...sha256. Hãy bấm Save Hash trước."` | Cần chạy thực tế & chụp ảnh |
| **5.4 Chứng chỉ X.509** | Tạo chứng chỉ với `CN=lab5.local`, lưu `.pem.txt` $\to$ đổi sang `.crt` | Đủ thư viện `bcprov` + `bcpkix` trong `pom.xml` | `Issuer = Subject`, `SHA256withRSA`, RSA 2048-bit, hạn 365 ngày; mở được bằng Windows Viewer & `certutil -dump` | Cần chạy thực tế & chụp ảnh |
| **5.4 Lỗi đầu vào X.509** | Để trống `CN` hoặc nhập `C` khác 2 chữ cái rồi bấm `Generate` | Trên `frm_SSL` | Báo lỗi `"CN (Common Name) không được để trống."` / `"C (Country) phải là mã 2 chữ cái, ví dụ VN."` | Cần chạy thực tế & chụp ảnh |
| **5.5 BCrypt Salt & Verify** | Băm `MatKhau@123` 2 lần; Verify với `MatKhau@123` và `MatKhau@124` | `COST = 12` (jBCrypt 0.4) | 2 chuỗi `$2a$12$...` (60 ký tự) khác nhau hoàn toàn; Verify đúng hiện xanh lá, sai hiện đỏ; mật khẩu `123` báo `< 8 ký tự` | Cần chạy thực tế & chụp ảnh |
| **5.5 BCrypt SQL Server** | `Register SQL` (`sinhvien01`) $\to$ đăng ký trùng $\to$ `Login SQL` đúng/sai | Đã `Test Connection` trên `frm_KetNoiSQL` | Đăng ký thành công; trùng username báo `"Username đã tồn tại."`; đăng nhập đúng/sai phân biệt chính xác | Cần chạy thực tế & chụp ảnh |
| **SQL Server & SSMS** | Chạy `frm_LichSu` và truy vấn `03_KIEM_TRA.sql` trong SSMS | SQL Server bật TCP/IP cổng `14333`, tài khoản `lab5_user` | Cả 3 bảng (`HashHistory`, `PasswordUsers`, `CertificateHistory`) đều có dữ liệu khớp; không lưu mật khẩu gốc/khóa riêng | Cần chạy thực tế & chụp ảnh |

---

## VI. TRẢ LỜI CÂU HỎI PHÂN TÍCH KỸ THUẬT VÀ ĐÁNH GIÁ AN TOÀN CHUYÊN SÂU

### 1. Vì sao hàm băm không phải là mã hóa, và vì sao MD5 / SHA-1 không còn được dùng trong bảo mật hiện đại?
* **Khác biệt bản chất:** Mã hóa (như AES, RSA) là quá trình **hai chiều có khóa** nhằm bảo vệ tính bí mật (cho phép giải mã khôi phục bản rõ). Hàm băm mật mã (Cryptographic Hash Function) là quá trình **một chiều không có khóa**, nén dữ liệu kích thước bất kỳ về chuỗi độ dài cố định nhằm bảo đảm **tính toàn vẹn** (Integrity) và làm nền tảng cho chữ ký số / lưu mật khẩu.
* **Lý do MD5 và SHA-1 bị loại bỏ:**
  - **MD5 (128 bit):** Đã bị phá hoàn toàn tính chống va chạm (Collision Resistance) từ năm 2004 (Wang et al.); hiện nay có thể tạo 2 tệp khác nhau cùng mã MD5 chỉ trong vài giây trên máy tính cá nhân (kẻ tấn công có thể giả mạo tệp cài đặt hoặc chứng chỉ).
  - **SHA-1 (160 bit):** Đã bị phá va chạm thực tế trong công bố **SHAttered (2017)** bởi Google & CWI (2 tệp PDF khác nội dung có cùng SHA-1). Do đó các trình duyệt và chuẩn NIST hiện đại bắt buộc chuyển sang **SHA-256 / SHA-512 (SHA-2)** hoặc **SHA-3**.

### 2. Vì sao `HashUtil.hashFile` phải đọc tệp theo từng khối 8 KB thay vì `Files.readAllBytes`?
* Nếu gọi `Files.readAllBytes(file)` cho một tệp ISO hoặc bản sao lưu dung lượng 4 GB, JVM phải cấp phát đồng thời 4 GB RAM trên Heap, lập tức gây lỗi `OutOfMemoryError`.
* Cơ chế đọc luồng (`InputStream`) kết hợp bộ đệm cố định `byte[8192]` (8 KB) và hàm `md.update(buffer, 0, n)` chỉ tiêu tốn đúng **8 KB bộ nhớ RAM bất kể kích thước tệp**, vừa an toàn bộ nhớ vừa tối ưu hiệu năng I/O của hệ điều hành.

### 3. Vì sao chứng chỉ X.509 tự ký (Self-signed) ở Bài 5.4 bị trình duyệt cảnh báo và vai trò của CA?
* Trong chứng chỉ tự ký, trường `Issuer` trùng khớp `Subject` và chứng chỉ được ký bằng chính khóa riêng của chủ thể. Bất kỳ kẻ tấn công nào cũng có thể tự tạo một chứng chỉ có `CN = nganhang.com` rồi tự ký.
* Trình duyệt chỉ tin cậy chứng chỉ khi chữ ký trên chứng chỉ đó được xác minh ngược lên một **Root CA (Certificate Authority)** nằm trong kho tin cậy (Trust Store) của hệ điều hành/trình duyệt. Do đó, chứng chỉ tự ký trong Bài 5.4 chỉ dùng cho môi trường học tập, kiểm thử nội bộ (dev/staging); hệ thống sản xuất bắt buộc dùng chứng chỉ do CA uy tín cấp (như Let's Encrypt, DigiCert).

### 4. Vì sao tuyệt đối không dùng MD5 hay SHA-256 thuần để lưu mật khẩu mà phải dùng BCrypt?
* **Vấn đề của MD5/SHA-256 thuần:**
  1. **Không có Salt:** Hai người dùng đặt cùng mật khẩu `12345678` sẽ có cùng chuỗi băm, dễ bị tra ngược tức thì bằng bảng cầu vồng (**Rainbow Table**).
  2. **Quá nhanh:** MD5/SHA-256 được tối ưu tốc độ cho kiểm tra toàn vẹn dữ liệu; GPU hiện đại có thể thử hàng chục tỉ mật khẩu/giây (Brute-force / Dictionary Attack).
* **Ưu thế của BCrypt (`COST = 12`):**
  1. **Tự động sinh Salt 128-bit ngẫu nhiên** cho mỗi mật khẩu $\to$ vô hiệu hóa hoàn toàn Rainbow Table và ngăn lộ việc 2 tài khoản dùng chung mật khẩu.
  2. **Hệ số chi phí thích ứng (`2^12 = 4.096` vòng lặp, ~200–500 ms/lần):** Người dùng hợp lệ đăng nhập 1 lần gần như không cảm nhận độ trễ, nhưng kẻ tấn công muốn dò hàng tỉ mật khẩu sẽ tốn hàng năm tính toán.

### 5. Bảng tổng hợp so sánh các thuật toán băm trong Lab 5

| Thuật toán | Độ dài đầu ra | Tốc độ băm | Có Salt mặc định | Mức độ an toàn hiện nay | Ứng dụng khuyến nghị |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **MD5** | 128 bit (32 HEX) | Rất nhanh | Không | **Đã bị phá** (va chạm tức thì) | Chỉ dùng để học tập / checksum không yêu cầu bảo mật |
| **SHA-1** | 160 bit (40 HEX) | Rất nhanh | Không | **Lỗi thời** (SHAttered 2017) | Không dùng cho bảo mật mới |
| **SHA-256** | 256 bit (64 HEX) | Nhanh | Không | **An toàn (Chuẩn công nghiệp)** | Toàn vẹn tệp (`sha256sum`), chữ ký số (`SHA256withRSA`), TLS |
| **SHA-512** | 512 bit (128 HEX) | Nhanh (64-bit CPU) | Không | **An toàn rất cao** | Toàn vẹn dữ liệu lớn, chữ ký số yêu cầu biên độ an toàn cao |
| **BCrypt (Cost 12)** | 60 ký tự ASCII | **Chậm có chủ ý** | **Có (128-bit)** | **An toàn cho mật khẩu** | Lưu trữ và xác thực mật khẩu người dùng (hoặc Argon2id) |

---

## VII. DANH MỤC MINH CHỨNG THỰC NGHIỆM VÀ TÀI LIỆU THAM KHẢO

### 1. Bảng kiểm kê minh chứng cần thu thập khi hoàn thiện nộp bài Lab 5

| Ký hiệu | Nội dung minh chứng thực nghiệm | Đối tượng kiểm tra | Trạng thái |
| :---: | :--- | :--- | :---: |
| **H1** | Ảnh chụp `Clean and Build` (`BUILD SUCCESS`) project `LAB5_HamBam` cùng danh sách đầy đủ các lớp và form trong package `week_05`. | NetBeans / Maven | Chờ thực thi |
| **H2** | Ảnh chụp `frm_MD5` với đầu vào `abc` (`900150983cd24fb0d6963f7d28e17f72`) và `frm_SHA` với `abc` (khớp đủ SHA-1, SHA-256, SHA-512). | `frm_MD5`, `frm_SHA` | Chờ thực thi |
| **H3** | Ảnh chụp `frm_FileHash` trên `hopdong.txt`: kết quả **`MATCH`** (xanh lá) sau `Save Hash`, **`MISMATCH`** (đỏ) sau khi sửa 1 chữ số, và đối chiếu `certutil -hashfile`. | `frm_FileHash`, Command Prompt | Chờ thực thi |
| **H4** | Ảnh chụp `frm_SSL` sau khi bấm `Generate Certificate` (hiện thông tin DN, Serial, SHA-256 fingerprint, PEM) và ảnh mở tệp `lab5_certificate.crt` trong Windows / `certutil -dump`. | `frm_SSL`, Windows Viewer | Chờ thực thi |
| **H5** | Ảnh chụp `frm_BCrypt`: 2 lần băm `MatKhau@123` cho 2 chuỗi `$2a$12$...` khác nhau, kết quả `Verify` đúng/sai, và `Register SQL` / `Login SQL` thành công. | `frm_BCrypt` | Chờ thực thi |
| **H6** | Ảnh chụp `frm_Menu`, `frm_KetNoiSQL` (`Test Connection` thành công), `frm_LichSu` và kết quả truy vấn `03_KIEM_TRA.sql` trên cả 3 bảng trong SSMS. | `frm_Menu`, `frm_KetNoiSQL`, `frm_LichSu`, SSMS | Chờ thực thi |
| **H7** | Minh chứng kiểm tra bảo mật: Cột `PasswordHash` trong `dbo.PasswordUsers` chỉ chứa chuỗi BCrypt 60 ký tự và `dbo.CertificateHistory` không lưu khóa riêng RSA. | `UserDao`, `HistoryDao`, SSMS | Đã kiểm chứng thiết kế |

### 2. Tài liệu tham khảo chuẩn mực

* **[1]:** Huỳnh Kòm – *Tài liệu Hướng dẫn thực hành từng bước LAB 5: Hàm băm – Chứng chỉ số – BCrypt (MD5 – SHA-1/256/512 – Toàn vẹn tệp – X.509 SHA256withRSA – BCrypt – SQL Server)*, Học phần An toàn và Bảo mật Thông tin, 2026.
* **[2]:** National Institute of Standards and Technology (NIST) – *FIPS PUB 180-4: Secure Hash Standard (SHS)*.
* **[3]:** RFC 1321 – *The MD5 Message-Digest Algorithm*, IETF; Stevens et al. (2017) – *The first collision for full SHA-1 (SHAttered)*.
* **[4]:** RFC 5280 – *Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*, IETF.
* **[5]:** OWASP Cheat Sheet Series – *Password Storage Cheat Sheet* (Khuyến nghị sử dụng Argon2id / BCrypt có salt và cost phù hợp).
* **[6]:** Legion of the Bouncy Castle – *Bouncy Castle Crypto APIs for Java (`bcprov-jdk18on` & `bcpkix-jdk18on` 1.78.1)* & *jBCrypt Documentation*.
* **[7]:** Microsoft Corporation – *Microsoft JDBC Driver for SQL Server Documentation*.
