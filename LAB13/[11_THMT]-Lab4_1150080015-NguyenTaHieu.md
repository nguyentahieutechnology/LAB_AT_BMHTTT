# BÁO CÁO THỰC HÀNH BÀI SỐ 04
## TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET
### (JAVA SWING GUI BUILDER – APACHE MAVEN – ALICE – BOB – DESCS – SOCKET CLI – SOCKET SWING – AES-GCM – MICROSOFT SQL SERVER)

* **Học phần:** An toàn và Bảo mật Thông tin
* **Họ và tên sinh viên:** Nguyễn Tạ Hiếu
* **Mã số sinh viên (MSSV):** 1150080015
* **Lớp chuyên ngành:** 11_THMT
* **Tài liệu chuẩn hóa:** LAB 4 - Hướng dẫn thực hành từng bước Trao đổi khóa Diffie–Hellman và TCP Socket (`LAB4_HuongDan.docx`)
* **Project triển khai:** `LAB4_DHSocket` (Package: `week_04`) tại `C:\BaoMat\LAB4_DHSocket`
* **Tệp mã nguồn nộp kèm:** `LAB4_DHSocket.zip` (Toàn bộ source code Java Swing Maven và các script SQL CSDL)

---

## I. THÔNG TIN SINH VIÊN VÀ MÔI TRƯỜNG THỰC HÀNH

### 1. Bảng quy hoạch thông số môi trường chuẩn hóa

Hệ thống thực hành Lab 4 được thiết kế theo chuẩn tài liệu hướng dẫn trên nền tảng Java 17 LTS, Apache Maven, hệ quản trị cơ sở dữ liệu Microsoft SQL Server và công cụ thiết kế giao diện NetBeans GUI Builder:

| Thành phần hệ thống | Phiên bản / Cấu hình chi tiết | Vai trò và Chức năng triển khai |
| :--- | :--- | :--- |
| **Hệ điều hành Host** | Windows 10/11 Professional 64-bit | Môi trường máy trạm phát triển ứng dụng và kiểm thử giao tiếp TCP Socket (localhost / máy ảo LAN). |
| **Java Development Kit** | Eclipse Temurin JDK 17.0.21+9 (LTS)<br>• Đường dẫn: `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.9-hotspot`<br>• Chuẩn biên dịch: `maven.compiler.release=17` | Biên dịch (`javac`) và thực thi JVM (`java`), cung cấp JCA/JCE (`DH`, `SHA-256`, `DES/CBC/PKCS5Padding`, `AES/GCM/NoPadding`) và `java.net.*` (`ServerSocket`, `Socket`). |
| **Apache Maven** | Maven 3.9.9 (Portable runtime)<br>• Đường dẫn: `C:\Users\Admin\AppData\Local\Programs\apache-maven-3.9.9\bin` | Quản trị cấu trúc project, tự động tải và đóng gói thư viện phụ thuộc (`pom.xml`). |
| **Apache NetBeans** | NetBeans IDE (Matisse GUI Builder) | Công cụ lập trình trực quan hỗ trợ thiết kế kéo thả giao diện đồ họa Java Swing (`JFrame Form`). |
| **Hệ quản trị CSDL** | Microsoft SQL Server (MSSQLSERVER)<br>• Cổng kết nối TCP: `14333`<br>• Database: `LAB4_DHSocket`<br>• Tài khoản: `lab4_user` / `LabUser@2026` | Lưu trữ lịch sử sự kiện thao tác (`dbo.EventHistory`) gồm tác nhân, thao tác, thời gian và trạng thái `SUCCESS`/`FAIL`. |
| **Thư viện JDBC** | `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11` | Type-4 JDBC Driver kết nối SQL Server qua TLS (`encrypt=true;trustServerCertificate=true`). |

### 2. Cấu hình `pom.xml` và thư viện Maven

Toàn bộ các thuật toán Diffie–Hellman (`DH`), hàm băm `SHA-256`, mã hóa `DES`, `AES-GCM` và giao tiếp mạng `TCP Socket` đều đã tích hợp sẵn trong bộ thư viện chuẩn của Java SE (JDK 17). Do đó, tệp `pom.xml` chỉ cần khai báo duy nhất thư viện kết nối SQL Server (`mssql-jdbc`) và cấu hình lớp khởi chạy mặc định là `week_04.frm_Menu`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>vn.edu.lab</groupId>
    <artifactId>LAB4_DHSocket</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.release>17</maven.compiler.release>
        <!-- Lớp chạy khi bấm Run Project (F6) -->
        <exec.mainClass>week_04.frm_Menu</exec.mainClass>
    </properties>

    <dependencies>
        <!-- Microsoft JDBC Driver - kết nối SQL Server -->
        <dependency>
            <groupId>com.microsoft.sqlserver</groupId>
            <artifactId>mssql-jdbc</artifactId>
            <version>12.8.1.jre11</version>
        </dependency>
    </dependencies>
</project>
```

---

## II. THIẾT KẾ KIẾN TRÚC PROJECT VÀ CÁC MODULE DÙNG CHUNG

### 1. Cấu trúc tổ chức mã nguồn chuẩn hóa

Toàn bộ mã nguồn được tổ chức trong package `week_04` của project `LAB4_DHSocket`, phân tách rõ giữa lớp tiện ích mật mã & trao đổi tệp, lớp kết nối CSDL (DAO), giao thức TCP Socket và các cửa sổ giao diện Swing:

```text
C:\BaoMat\LAB4_DHSocket\
│   pom.xml                                  <-- Cấu hình Maven, Java 17 và mssql-jdbc
├───data_lab4\                               <-- Thư mục trao đổi khóa công khai & khóa DES (sinh khi chạy 4.1)
│   ├── A.pub                                <-- Khóa công khai DH của Alice (Base64 X.509)
│   ├── B.pub                                <-- Khóa công khai DH của Bob (Base64 X.509)
│   ├── A.txt                                <-- Khóa DES 8 byte (16 ký tự HEX) của Alice
│   └── B.txt                                <-- Khóa DES 8 byte (16 ký tự HEX) của Bob
├───03_SQL_SERVER\
│   ├── 01_Tao_CSDL.sql                      <-- Tạo database LAB4_DHSocket và bảng dbo.EventHistory
│   ├── 02_Tao_User_SQL.sql                  <-- Tạo login/user lab4_user và cấp quyền SELECT, INSERT
│   └── 03_Kiem_Tra.sql                      <-- Truy vấn đối chiếu TOP 20 bản ghi và tổng số sự kiện
└───src\main\java\week_04\
    ├── CryptoUtil.java                      <-- DH 2048-bit, SHA-256 fingerprint/KDF, DES-CBC, AES-GCM, Hex/Base64
    ├── LocalExchange.java                   <-- Đọc/ghi A.pub, B.pub, A.txt, B.txt trong data_lab4
    ├── FileTextIO.java                      <-- Hộp thoại JFileChooser đọc/ghi tệp .txt chuẩn UTF-8
    │
    ├── DbConfig.java                        <-- Lưu cấu hình kết nối SQL Server trong RAM (mật khẩu char[])
    ├── HistoryDao.java                      <-- Ghi/đọc bảng dbo.EventHistory bằng PreparedStatement
    ├── frm_KetNoiSQL.java                   <-- Form cấu hình kết nối và Test Connection SQL Server
    ├── frm_LichSu.java                      <-- Form hiển thị JTable 50 sự kiện gần nhất
    │
    ├── frm_Alice.java                       <-- Bài 4.1: Giao diện Alice sinh khóa DH và dẫn xuất khóa DES
    ├── frm_Bob.java                         <-- Bài 4.1: Giao diện Bob dùng chung (p, g) với Alice và dẫn xuất DES
    ├── frm_DESCS.java                       <-- Bài 4.1: Mã hóa/giải mã DES-CBC bằng khóa chung từ A.txt / B.txt
    │
    ├── SocketProtocol.java                  <-- Bài 4.2: Giao thức bắt tay DH + mã hóa kênh truyền AES-GCM
    ├── socket_Server.java                   <-- Bài 4.2: Server TCP chế độ dòng lệnh (CLI)
    ├── socket_Client.java                   <-- Bài 4.2: Client TCP chế độ dòng lệnh (CLI)
    ├── ServerWorker.java                    <-- Bài 4.2: Luồng nền chạy ServerSocket tránh treo Swing EDT
    ├── frm_socket_Server.java               <-- Bài 4.2: Giao diện Swing TCP Socket Server
    ├── frm_socket_Client.java               <-- Bài 4.2: Giao diện Swing TCP Socket Client
    │
    └── frm_Menu.java                        <-- Cửa sổ Menu chính điều hướng toàn bộ form (F6)
```

---

### 2. Thiết kế các Module tiện ích dùng chung

#### A. Tiện ích mật mã học `CryptoUtil.java`
Lớp `CryptoUtil` được khai báo `public final` (constructor `private`, dùng chung một thể hiện `SecureRandom`), cung cấp đầy đủ các nhóm hàm:

1. **Chuyển đổi định dạng dữ liệu:**
   - `toHex(byte[])` / `fromHex(String)`: Chuyển đổi mảng byte sang chuỗi HEX in hoa (2 ký tự/byte) và kiểm tra tính hợp lệ của chuỗi HEX đầu vào.
   - `toBase64(byte[])` / `fromBase64(String)`: Chuyển đổi chuẩn Base64 để lưu khóa công khai (`A.pub`, `B.pub`), truyền qua socket và hiển thị bản mã.
2. **Thỏa thuận khóa Diffie–Hellman (DH 2048-bit):**
   - `generateDhKeyPair()`: Phía khởi tạo (Alice hoặc Socket Server) sinh cặp khóa DH 2048-bit; Java JCA tự cung cấp tham số chuẩn $(p, g)$.
   - `generateDhKeyPair(PublicKey peer)`: Phía đáp ứng (Bob hoặc Socket Client) trích xuất bộ tham số `((DHPublicKey) peer).getParams()` để bảo đảm dùng **cùng số nguyên tố $p$ và phần tử sinh $g$**.
   - `importPublicKey(byte[] x509)`: Khôi phục đối tượng `PublicKey` từ mảng byte chuẩn `X509EncodedKeySpec` thông qua `KeyFactory.getInstance("DH")`.
   - `sharedSecret(PrivateKey mine, PublicKey peer)`: Sử dụng `KeyAgreement.getInstance("DH")` tính bí mật chung $K$ dài 256 byte ($K = B^a \bmod p = A^b \bmod p$).
3. **Dẫn xuất khóa phiên (KDF) và vân tay kiểm tra (Fingerprint):**
   - `fingerprint(byte[] secret)`: Băm `SHA-256(secret)` và lấy **16 ký tự HEX đầu tiên** (64 bit) để hai bên đối chiếu nhanh trên giao diện/console nhằm phát hiện tấn công xen giữa (MITM).
   - `deriveDesKey(byte[] secret)`: Băm `SHA-256("LAB4-DES" || secret)` và lấy **8 byte đầu** làm khóa DES (Bài 4.1).
   - `deriveAesKey(byte[] secret)`: Băm `SHA-256("LAB4-AES" || secret)` và lấy **16 byte đầu** làm khóa AES-128 (Bài 4.2). Việc gắn tiền tố phân tách miền (`"LAB4-DES"` và `"LAB4-AES"`) bảo đảm khóa dẫn xuất cho hai bài độc lập nhau về mặt mật mã.
4. **Thuật toán mã hóa đối xứng:**
   - **DES-CBC (minh họa cho Bài 4.1 - `frm_DESCS`):** `encryptDes(text, keyHex)` / `decryptDes(encoded, keyHex)` sử dụng `DES/CBC/PKCS5Padding`, sinh IV ngẫu nhiên 8 byte, đóng gói kết quả dưới dạng `Base64(IV 8 byte || bản mã)`. Yêu cầu khóa đúng 8 byte (16 ký tự HEX).
   - **AES-GCM (bảo mật kênh truyền Bài 4.2 - Socket):** `encryptAesGcm(plain, aesKey)` / `decryptAesGcm(encoded, aesKey)` sử dụng `AES/GCM/NoPadding`, sinh IV ngẫu nhiên 12 byte và Authentication Tag 128 bit (16 byte), đóng gói dưới dạng `Base64(IV 12 byte || bản mã || tag 16 byte)`. Kiểm tra bản mã tối thiểu 28 byte ($12 + 16$) trước khi giải mã.

#### B. Kênh trao đổi tệp cục bộ `LocalExchange.java`
* Sử dụng thư mục `data_lab4` nằm trực tiếp trong thư mục project (`Path.of("data_lab4")`).
* Cung cấp `savePublicKey` / `loadPublicKey` (lưu/đọc `A.pub`, `B.pub` dạng Base64 UTF-8) và `saveText` / `loadText` (lưu/đọc khóa DES `A.txt`, `B.txt`).
* Nếu tệp chưa tồn tại, ném `IllegalStateException` hướng dẫn rõ thứ tự thao tác (ví dụ: bên kia phải bấm `Generate` trước hoặc bấm `Encrypt Secret Key`).
* **Nguyên tắc an toàn:** Khóa riêng (`PrivateKey`) và bí mật chung (`secret`) chỉ tồn tại trong bộ nhớ của form đang chạy, tuyệt đối không ghi ra tệp.

#### C. Module đọc/ghi tệp văn bản `FileTextIO.java`
* Sử dụng `JFileChooser` với bộ lọc `Text file (*.txt)` và bảng mã `StandardCharsets.UTF_8`.
* Cung cấp `openText` / `saveText` gắn với `JTextArea` (dùng trong `frm_DESCS`) và `openString` / `saveString`; tự động thêm đuôi `.txt` nếu người dùng bỏ qua khi lưu.

---

### 3. Cấu trúc CSDL SQL Server và Module DAO

#### A. Kịch bản khởi tạo CSDL và phân quyền (`01_Tao_CSDL.sql`, `02_Tao_User_SQL.sql`)
Cơ sở dữ liệu `LAB4_DHSocket` lưu vết kiểm toán các sự kiện thao tác vào bảng `dbo.EventHistory` (chỉ lưu tác nhân, tên thao tác, kết quả và thời gian; **không** lưu bản rõ, bản mã, khóa riêng hay bí mật chung):

```sql
USE master;
GO
IF DB_ID(N'LAB4_DHSocket') IS NULL
BEGIN
    CREATE DATABASE LAB4_DHSocket;
END;
GO
USE LAB4_DHSocket;
GO
IF OBJECT_ID(N'dbo.EventHistory', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.EventHistory (
        id BIGINT IDENTITY(1,1) NOT NULL PRIMARY KEY,
        event_time DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        actor NVARCHAR(80) NOT NULL,
        action_name NVARCHAR(100) NOT NULL,
        result_status NVARCHAR(50) NOT NULL
    );
END;
GO
```

Tài khoản `lab4_user` (mật khẩu `LabUser@2026`) được cấu hình theo nguyên tắc đặc quyền tối thiểu (Least Privilege), chỉ được cấp `SELECT` và `INSERT` trên `dbo.EventHistory`:

```sql
USE master;
GO
IF NOT EXISTS (SELECT 1 FROM sys.server_principals WHERE name=N'lab4_user')
BEGIN
    CREATE LOGIN lab4_user WITH PASSWORD=N'LabUser@2026', CHECK_POLICY=ON;
END;
GO
USE LAB4_DHSocket;
GO
IF NOT EXISTS (SELECT 1 FROM sys.database_principals WHERE name=N'lab4_user')
BEGIN
    CREATE USER lab4_user FOR LOGIN lab4_user;
END;
GO
GRANT SELECT, INSERT ON dbo.EventHistory TO lab4_user;
GO
```

#### B. Quản lý kết nối `DbConfig.java` và `HistoryDao.java`
* **`DbConfig.java`:** Lưu thông tin kết nối (`server`, `port`, `database`, `user`) và mật khẩu kiểu `char[]` trong bộ nhớ RAM (không ghi ra file cấu hình hay mã nguồn). Mở kết nối JDBC theo chuỗi:
  `jdbc:sqlserver://127.0.0.1:14333;databaseName=LAB4_DHSocket;encrypt=true;trustServerCertificate=true;loginTimeout=5`
* **`HistoryDao.java`:**
  - Sử dụng `PreparedStatement` với tham số `?` để phòng chống SQL Injection và cắt gọn `action_name` tối đa 100 ký tự phù hợp schema.
  - Phương thức `tryInsert(actor, action, result)` kiểm tra `DbConfig.isReady()` và bọc trong `try-catch`: nếu người dùng chưa kết nối SQL Server hoặc SQL Server chưa bật, ứng dụng chỉ trả về thông báo trạng thái `(Chưa kết nối SQL Server - chưa lưu lịch sử)` hoặc `(Lỗi lưu lịch sử: ...)`, giúp các thao tác Diffie–Hellman, DES và Socket vẫn vận hành bình thường (Fail-safe).

---

## III. KẾT QUẢ TRIỂN KHAI CÁC BÀI THỰC HÀNH DIFFIE–HELLMAN VÀ TCP SOCKET

### 1. Bài 4.1: Giao thức Diffie–Hellman (`frm_Alice`, `frm_Bob`, `frm_DESCS`)

#### A. Cơ sở toán học của trao đổi khóa Diffie–Hellman
Giao thức Diffie–Hellman (DH) cho phép hai bên thiết lập một bí mật chung thông qua kênh truyền công khai mà không cần chia sẻ bí mật trước đó, dựa trên độ khó của **bài toán Logarit rời rạc (Discrete Logarithm Problem - DLP)** trên nhóm nhân $\mathbb{Z}_p^*$:

1. **Tham số công khai:** Chọn số nguyên tố lớn $p$ và phần tử sinh $g$ (trong thực tế Java dùng khóa 2048 bit; minh họa số nhỏ: $p = 23, g = 5$).
2. **Khóa riêng (bí mật cục bộ):**
   - Alice chọn số bí mật $a$ (ví dụ $a = 6$).
   - Bob chọn số bí mật $b$ (ví dụ $b = 15$).
3. **Khóa công khai (gửi qua kênh không an toàn):**
   - Alice tính $A = g^a \bmod p$ (ví dụ $5^6 \bmod 23 = 8$) $\to$ xuất ra `A.pub`.
   - Bob tính $B = g^b \bmod p$ (ví dụ $5^{15} \bmod 23 = 19$) $\to$ xuất ra `B.pub`.
4. **Tính bí mật chung:**
   - Alice tính $K = B^a \bmod p = (g^b)^a \bmod p = g^{ab} \bmod p$ ($19^6 \bmod 23 = 2$).
   - Bob tính $K = A^b \bmod p = (g^a)^b \bmod p = g^{ab} \bmod p$ ($8^{15} \bmod 23 = 2$).
5. **Băm dẫn xuất khóa & Vân tay:**
   - Kẻ nghe lén biết $p, g, A, B$ nhưng không thể tính hiệu quả $a$ hay $b$ với $p$ dài 2048 bit.
   - Bí mật chung 256 byte được băm SHA-256 để lấy vân tay 16 ký tự HEX đối chiếu chống MITM và dẫn xuất khóa DES 8 byte cho `frm_DESCS`.

```mermaid
flowchart LR
    subgraph ALICE["frm_Alice (Khởi tạo p, g)"]
        A1["1. Alice's Key Generate<br/>Sinh DH 2048-bit (a, A)"]
        A2["3. Bob's Key Display<br/>Đọc B.pub"]
        A3["4. Make Secret Key<br/>K = B^a mod p<br/>Fingerprint SHA-256"]
        A4["5. Encrypt Secret Key<br/>deriveDesKey(K) -> A.txt"]
        A1 --> A2 --> A3 --> A4
    end

    subgraph CHANNEL["Thư mục data_lab4 (Kênh công khai cục bộ)"]
        APUB["A.pub (Base64 X.509)"]
        BPUB["B.pub (Base64 X.509)"]
        ATXT["A.txt (DES Key 16 HEX)"]
        BTXT["B.txt (DES Key 16 HEX)"]
    end

    subgraph BOB["frm_Bob (Dùng cùng p, g)"]
        B1["2. Bob's Key Generate<br/>Đọc A.pub lấy (p,g), sinh (b, B)"]
        B2["3. Alice's Key Display<br/>Đọc A.pub"]
        B3["4. Make Secret Key<br/>K = A^b mod p<br/>Fingerprint SHA-256"]
        B4["5. Encrypt Secret Key<br/>deriveDesKey(K) -> B.txt"]
        B1 --> B2 --> B3 --> B4
    end

    A1 -->|Lưu| APUB
    APUB -->|Đọc p, g| B1
    B1 -->|Lưu| BPUB
    BPUB -->|Đọc| A2
    APUB -->|Đọc| B2
    A4 -->|Lưu| ATXT
    B4 -->|Lưu| BTXT
    ATXT --> DESCS["frm_DESCS<br/>Mã hóa / Giải mã DES-CBC"]
    BTXT --> DESCS
```

#### B. Kịch bản vận hành và kiểm thử `frm_Alice` & `frm_Bob`
* **Kiểm thử ràng buộc thứ tự:** Nếu mở `frm_Bob` và bấm `Bob's Key Generate` trước khi Alice sinh khóa, hệ thống thông báo lỗi `"Chưa có tệp ...A.pub. Bên kia phải bấm nút Generate trước."` (ghi log `Bob / GENERATE_KEY / FAIL`). Điều này đúng với thiết kế vì Bob phải lấy cùng tham số $(p, g)$ từ khóa công khai của Alice.
* **Trình tự chuẩn:**
  1. `frm_Alice` $\to$ bấm `Alice's Key Generate`: sinh cặp khóa DH 2048-bit, hiển thị chuỗi Base64 lên `txt_mykey` và lưu `data_lab4\A.pub`.
  2. `frm_Bob` $\to$ bấm `Bob's Key Generate`: đọc `A.pub`, sinh cặp khóa dùng chung $(p, g)$, hiển thị lên `txt_mykey` và lưu `data_lab4\B.pub`.
  3. Alice bấm `Bob's Key Display` (đọc `B.pub`); Bob bấm `Alice's Key Display` (đọc `A.pub`).
  4. Cả hai bấm `Make Secret Key`: tính `secret` 256 byte và hiển thị vân tay SHA-256 lên `txt_fingerprint`. Vân tay hai bên trùng khớp tuyệt đối (theo ví dụ mẫu trong tài liệu hướng dẫn: `786DA3BBD229EA2F`).
  5. Cả hai bấm `Encrypt Secret Key`: dẫn xuất khóa DES 8 byte (16 ký tự HEX, ví dụ mẫu: `95264EEF24F5F710`), lưu ra `A.txt` và `B.txt`.
* **Lưu ý đồng bộ khóa:** Nếu Alice bấm `Alice's Key Generate` lại sau khi Bob đã tạo khóa, tham số $(p, g)$ và cặp khóa sẽ thay đổi làm vân tay hai bên khác nhau; cần chạy lại đủ các bước 2 $\to$ 5.

#### C. Kiểm thử mã hóa/giải mã DES bằng khóa chung (`frm_DESCS`)
* **Kịch bản Alice gửi – Bob nhận:**
  1. Trên `frm_DESCS`, bấm `Open Alice's Key` để nạp chuỗi HEX 16 ký tự từ `data_lab4\A.txt` vào `txt_key`.
  2. Nhập bản rõ vào `txt_plaintext` và bấm `Encrypt` $\to$ thu được bản mã Base64 (`DES/CBC/PKCS5Padding`) tại `txt_ciphertext`, ghi log `DESCS / ENCRYPT / SUCCESS`.
  3. Xóa trống `txt_plaintext`, bấm `Open Bob's Key` để nạp khóa từ `data_lab4\B.txt` (giống khóa của Alice), rồi bấm `Decrypt` $\to$ khôi phục nguyên vẹn bản rõ ban đầu, ghi log `DESCS / DECRYPT / SUCCESS`.
* **Kiểm thử lưu tệp và sai khóa:**
  - Dùng `Save to File` / `Open File` để lưu bản mã ra tệp `.txt` (`descs_ciphertext.txt`) và nạp lại để giải mã.
  - Sửa 1 ký tự trong `txt_key` rồi bấm `Decrypt` $\to$ giải mã thất bại (lỗi padding/sai khóa), hiện hộp thoại cảnh báo và ghi log `DESCS / DECRYPT / FAIL`.

---

### 2. Bài 4.2: Diffie–Hellman với TCP Socket (`SocketProtocol`, CLI & Swing)

#### A. Giao thức thiết lập kênh bảo mật `SocketProtocol.java`
Lớp `SocketProtocol` đóng gói toàn bộ quy trình bắt tay Diffie–Hellman và mã hóa xác thực AES-GCM trên kết nối TCP (cổng mặc định `12345`) thông qua lớp `Channel` (`AutoCloseable`):

```mermaid
sequenceDiagram
    autonumber
    participant S as TCP Server (Port 12345)
    participant C as TCP Client (127.0.0.1 / LAN)

    S->>S: accept() kết nối từ Client<br/>setSoTimeout(15000)
    S->>S: generateDhKeyPair() (2048-bit DH)
    S->>C: writeUTF(Base64(Server PublicKey X.509))
    C->>C: importPublicKey(serverPub)<br/>generateDhKeyPair(serverPub) (cùng p, g)
    C->>S: writeUTF(Base64(Client PublicKey X.509))
    S->>S: sharedSecret -> deriveAesKey(16B)
    C->>C: sharedSecret -> deriveAesKey(16B)
    Note over S,C: Cả hai bên có cùng khóa AES-128 & cùng keyFingerprint()<br/>setSoTimeout(0) - Sẵn sàng trao đổi bản tin
    C->>C: encryptAesGcm(plaintext, aesKey)<br/>[IV 12B || Ciphertext || Tag 16B]
    C->>S: writeUTF(Base64(packet))
    S->>S: decryptAesGcm(ciphertext, aesKey)
    C->>S: Đóng socket (EOFException phía Server)
    S->>S: Đóng Channel, quay lại chờ Client mới
```

* **Giới hạn gói tin:** Mỗi bản tin sử dụng `DataOutputStream.writeUTF` / `DataInputStream.readUTF`, kiểm tra độ dài bản rõ UTF-8 không vượt quá `16.000 byte`.
* **Bảo vệ chống treo bắt tay:** Trong quá trình trao đổi khóa công khai DH ban đầu, socket được đặt `setSoTimeout(15000)` (tối đa 15 giây); sau khi thiết lập xong `Channel` mới trả về `setSoTimeout(0)` để chờ nhận tin nhắn liên tục.

#### B. Chế độ dòng lệnh CLI (`socket_Server.java`, `socket_Client.java`)
* `socket_Server`: Mở `ServerSocket(12345)`, phục vụ tuần tự từng Client trong vòng lặp vô hạn. Khi Client gửi `exit` hoặc ngắt kết nối (`EOFException`), Server in `"Client da ngat ket noi. Cho client moi..."` và tiếp tục chờ kết nối mới.
* `socket_Client`: Kết nối tới `127.0.0.1:12345`, in vân tay khóa AES, đọc từng dòng từ bàn phím (`UTF-8`), mã hóa AES-GCM và gửi tới Server cho đến khi gõ `exit`.
* **Minh chứng đầu ra chuẩn theo tài liệu hướng dẫn (gửi `"Hello Server"` và `"Xin chao Lab 4"`):**
  - Phía Client:
    ```text
    CLIENT: da ket noi 127.0.0.1:12345 | khoa AES (van tay) = B00AF18D63CAB4A0
    Nhap thong diep (exit de thoat): Da gui ciphertext: KX/Pb4hjIUawRtSczkv27do/0NghtsX+O4Gy8z6MYeVUC8E1SMz7qw==
    Nhap thong diep (exit de thoat): Da gui ciphertext: qN/5+KNbSuVr9ujxIzxWqeVSdSFkgQTnUBTMu86nb5SeaJ72wsIwKLgo
    Nhap thong diep (exit de thoat): CLIENT: da ngat ket noi.
    ```
  - Phía Server:
    ```text
    SERVER: dang nghe cong TCP 12345 ...
    Client ket noi tu /127.0.0.1:39472 | khoa AES (van tay) = B00AF18D63CAB4A0
      Ciphertext nhan duoc: KX/Pb4hjIUawRtSczkv27do/0NghtsX+O4Gy8z6MYeVUC8E1SMz7qw==
      Plaintext  giai ma  : Hello Server
      Ciphertext nhan duoc: qN/5+KNbSuVr9ujxIzxWqeVSdSFkgQTnUBTMu86nb5SeaJ72wsIwKLgo
      Plaintext  giai ma  : Xin chao Lab 4
    Client da ngat ket noi. Cho client moi...
    ```

#### C. Chế độ giao diện Swing và luồng nền (`ServerWorker`, `frm_socket_Server`, `frm_socket_Client`)
* **Xử lý đa luồng với `ServerWorker.java`:**
  - Nếu gọi `serverSocket.accept()` trực tiếp trong sự kiện nút `Start` trên giao diện Swing, Event Dispatch Thread (EDT) sẽ bị khóa cứng (đứng hình toàn bộ cửa sổ).
  - `ServerWorker` khởi tạo luồng nền daemon (`new Thread(this::loop, "server-" + port)`) để chạy vòng lặp `accept()` và `ch.receive()`.
  - Mọi dòng log được gửi về `frm_socket_Server` qua `Consumer<String>` bọc trong `SwingUtilities.invokeLater(() -> txt_log.append(line + "\n"))` để bảo đảm an toàn luồng cho Swing.
  - Nút `Stop` đặt `running = false` và đóng `serverSocket.close()` để ngắt lời gọi `accept()` đang chờ.
* **Vòng đời kết nối & Khóa phiên mới:**
  - Trên `frm_socket_Client`: Bấm `Connect` $\to$ thực hiện bắt tay DH, hiển thị vân tay AES, khóa nút `Connect` và mở khóa nút `Send to Server` và `Disconnect`.
  - Gửi thông điệp tiếng Việt có dấu $\to$ Server hiển thị đồng thời `Ciphertext` (Base64) và `Plaintext` sau giải mã, đồng thời ghi log `Client/SEND` và `Server/RECEIVE` vào SQL Server.
  - Khi `Disconnect` và `Connect` lại: hệ thống tạo cặp khóa DH mới $\to$ vân tay khóa AES mới hoàn toàn (đảm bảo tính **Forward Secrecy** theo từng phiên kết nối).
  - Khi triển khai giữa 2 máy (máy thật – máy ảo): Server mở cổng `12345` (cho phép Java qua Windows Firewall mạng Private), Client nhập IPv4 của Server lấy từ `ipconfig`.

---

## IV. HỆ THỐNG GIAO DIỆN ĐIỀU HƯỚNG VÀ KIỂM TOÁN CSDL SQL SERVER

### 1. Form điều hướng trung tâm (`frm_Menu.java`)
* Cửa sổ chính khi chạy dự án (`Run Project - F6`), thiết lập `defaultCloseOperation = EXIT_ON_CLOSE`.
* Cung cấp 7 nút điều hướng mở trực tiếp từng chức năng (các form con đều đặt `defaultCloseOperation = DISPOSE_ON_CLOSE` và `setLocationRelativeTo(null)`):
  1. `4.1 Alice` (`btn_alice`) $\to$ `frm_Alice`
  2. `4.1 Bob` (`btn_bob`) $\to$ `frm_Bob`
  3. `4.1 DESCS` (`btn_descs`) $\to$ `frm_DESCS`
  4. `4.2 Socket Server` (`btn_server`) $\to$ `frm_socket_Server`
  5. `4.2 Socket Client` (`btn_client`) $\to$ `frm_socket_Client`
  6. `Kết nối SQL Server` (`btn_sql`) $\to$ `frm_KetNoiSQL`
  7. `Xem lịch sử` (`btn_history`) $\to$ `frm_LichSu`

### 2. Giám sát kết nối và Lịch sử thao tác (`frm_KetNoiSQL`, `frm_LichSu`)
* **`frm_KetNoiSQL`:** Thiết lập mặc định `Server = 127.0.0.1`, `Port = 14333`, `Database = LAB4_DHSocket`, `User = lab4_user`, ô `Password` dùng `JPasswordField`. Nút `Test Connection` gọi `DbConfig.set(...)` và `DbConfig.test()` để xác thực kết nối và hiển thị phiên bản SQL Server. Nếu lỗi sẽ gọi `DbConfig.clear()` và báo hộp thoại chi tiết.
* **`frm_LichSu`:** Hiển thị 50 dòng mới nhất từ `dbo.EventHistory` qua `HistoryDao.loadLatest(50)` trên `JTable` (chỉ đọc, `isCellEditable = false`) với 5 cột: `ID`, `Thời gian`, `Tác nhân`, `Thao tác`, `Kết quả`.
* **Các sự kiện được ghi nhận theo từng phân hệ:**
  - `Alice`: `GENERATE_KEY`, `READ_B.PUB`, `MAKE_SECRET`, `SAVE_A.TXT` (`SUCCESS`/`FAIL`).
  - `Bob`: `GENERATE_KEY`, `READ_A.PUB`, `MAKE_SECRET`, `SAVE_B.TXT` (`SUCCESS`/`FAIL`).
  - `DESCS`: `ENCRYPT`, `DECRYPT` (`SUCCESS`/`FAIL`).
  - `Server`: `START <port>`, `STOP`, `ACCEPT <remoteAddr>`, `RECEIVE`, `CLIENT_DISCONNECT`.
  - `Client`: `CONNECT <host>:<port>`, `CONNECT` (`FAIL`), `SEND`, `DISCONNECT`.
* **Kịch bản T-SQL đối chiếu trong SSMS (`03_Kiem_Tra.sql`):**
  ```sql
  USE LAB4_DHSocket;
  GO
  SELECT TOP (20) id, event_time, actor, action_name, result_status
  FROM dbo.EventHistory ORDER BY id DESC;
  GO
  SELECT COUNT_BIG(*) AS TotalEvents FROM dbo.EventHistory;
  GO
  ```

---

## V. MA TRẬN ĐỐI CHIẾU KỊCH BẢN KIỂM THỬ (THEO TÀI LIỆU HƯỚNG DẪN)

Bảng tổng hợp các kịch bản kiểm thử bắt buộc theo `LAB4_HuongDan.docx` và tiêu chí nghiệm thu của từng phân hệ:

| Phân hệ bài Lab | Kịch bản / Đầu vào kiểm thử | Điều kiện thực hiện | Kết quả chuẩn theo yêu cầu | Trạng thái hồ sơ |
| :--- | :--- | :--- | :--- | :---: |
| **4.1 Bob trước Alice** | Bấm `Bob's Key Generate` đầu tiên | Chưa tồn tại `data_lab4\A.pub` | Hiện lỗi `"Chưa có tệp ...A.pub"`; log `Bob/GENERATE_KEY/FAIL` | Cần chạy thực tế & chụp ảnh |
| **4.1 Trao đổi DH** | Alice Generate $\to$ Bob Generate $\to$ Display $\to$ Make Secret Key | Đúng thứ tự, không Generate lại giữa chừng | Hai form có `Vân tay SHA-256` và `Shared secret` giống nhau 100% | Cần chạy thực tế & chụp ảnh |
| **4.1 Khóa DES chung** | Alice & Bob bấm `Encrypt Secret Key` | Đã có `secret` trên cả hai form | Tạo `data_lab4\A.txt` và `B.txt` chứa cùng khóa DES 16 ký tự HEX | Cần chạy thực tế & chụp ảnh |
| **4.1 DESCS chuẩn** | Mã hóa bằng `A.txt`, giải mã bằng `B.txt` | Nạp `Open Alice's Key` rồi `Open Bob's Key` | Bản rõ giải mã khôi phục đúng từng ký tự; hỗ trợ `Save`/`Open File` | Cần chạy thực tế & chụp ảnh |
| **4.1 DESCS sai khóa** | Sửa 1 ký tự trong ô `Key (HEX)` rồi bấm `Decrypt` | Bản mã hợp lệ, khóa bị sai 1 ký tự | Báo `"Giải mã thất bại (sai khóa hoặc bản mã hỏng)"`; log `FAIL` | Cần chạy thực tế & chụp ảnh |
| **4.2 Socket CLI** | Chạy `socket_Server`, sau đó chạy `socket_Client` | Cổng `12345`; gửi `"Hello Server"`, `"Xin chao Lab 4"`, `"exit"` | Vân tay AES 2 bên trùng nhau; Server giải mã đúng; gõ `exit` Server chờ client mới | Cần chạy thực tế & chụp ảnh |
| **4.2 Socket Swing** | `frm_socket_Server` Start $\to$ `frm_socket_Client` Connect & Send | Nhập thông điệp tiếng Việt có dấu | Giao diện Server không treo; hiện `Ciphertext` & `Plaintext` tiếng Việt đúng | Cần chạy thực tế & chụp ảnh |
| **4.2 Đổi phiên kết nối** | Client bấm `Disconnect` rồi `Connect` lại | Server vẫn đang chạy ở cổng `12345` | Server báo ngắt kết nối; phiên mới sinh khóa AES với **vân tay mới khác trước** | Cần chạy thực tế & chụp ảnh |
| **4.2 Lỗi kết nối / cổng** | Client `Connect` khi Server đã `Stop`; Start 2 Server cùng cổng | Port `12345` | Client báo `"Không kết nối được..."`; Server báo `"Address already in use"` | Cần chạy thực tế & chụp ảnh |
| **SQL Server & History** | `frm_KetNoiSQL` Test Connection $\to$ thao tác 4.1, 4.2 $\to$ `frm_LichSu` | Dịch vụ SQL Server bật TCP/IP cổng `14333` | `frm_LichSu` và SSMS (`03_Kiem_Tra.sql`) khớp nhau, không lưu plaintext/khóa riêng | Cần chạy thực tế & chụp ảnh |

---

## VI. TRẢ LỜI CÂU HỎI PHÂN TÍCH KỸ THUẬT VÀ ĐÁNH GIÁ AN TOÀN CHUYÊN SÂU

### 1. Vì sao Diffie–Hellman không mã hóa dữ liệu trực tiếp và cần hàm băm SHA-256?
* **Bản chất của Diffie–Hellman:** DH là giao thức **thỏa thuận khóa (Key Agreement)**, tạo ra một phần tử toán học $K = g^{ab} \bmod p$ dài 2048 bit (256 byte) mà hai bên đều biết. Nó không phải thuật toán mã hóa thông điệp.
* **Vai trò của SHA-256 trong `deriveDesKey` và `deriveAesKey`:**
  1. **Rút gọn và chuẩn hóa độ dài khóa:** DES cần đúng 8 byte (64 bit), AES-128 cần đúng 16 byte (128 bit), trong khi $K$ dài tới 256 byte.
  2. **Làm đều phân bố ngẫu nhiên (Entropy Extraction):** Giá trị $g^{ab} \bmod p$ không phân bố đều từng bit trên toàn bộ không gian byte. Hàm băm SHA-256 nén và trộn đều entropy của $K$ thành chuỗi byte ngẫu nhiên đồng nhất.
  3. **Phân tách miền khóa (Domain Separation):** Việc ghép tiền tố `"LAB4-DES"` và `"LAB4-AES"` trước khi băm bảo đảm hai khóa dẫn xuất từ cùng một `secret` hoàn toàn độc lập về mặt mật mã.

### 2. Lỗ hổng Man-in-the-Middle (MITM) của Diffie–Hellman thuần và vai trò của Fingerprint
* **Nguy cơ MITM:** Giao thức DH cơ bản không xác thực danh tính của `A.pub` và `B.pub`. Nếu kẻ tấn công (Mallory) đứng giữa, hắn có thể chặn `A.pub` để gửi `M.pub` cho Bob và chặn `B.pub` để gửi `M'.pub` cho Alice. Khi đó, Alice chia sẻ khóa $K_1$ với Mallory và Bob chia sẻ khóa $K_2$ với Mallory; Mallory giải mã và đọc trộm/sửa đổi mọi dữ liệu ở giữa.
* **Cách khắc phục trong bài Lab và thực tế:**
  - Trong Lab 4: Hai bên hiển thị `fingerprint(secret)` (16 ký tự HEX đầu của `SHA-256(secret)`) và đối chiếu trực tiếp qua kênh ngoài (so sánh trên hai cửa sổ `frm_Alice`/`frm_Bob` hoặc `frm_socket_Server`/`frm_socket_Client`). Nếu có MITM, $K_1 \neq K_2$ nên hai vân tay sẽ khác nhau.
  - Trong thực tế (như TLS/HTTPS): Khóa công khai DH/ECDH được ký bằng **chữ ký số** gắn với chứng thư số (X.509 Certificate) do CA phát hành.

### 3. Tại sao Bob (và Socket Client) phải tạo cặp khóa sau khi nhận khóa công khai từ Alice (Server)?
* Để phép tính $B^a \bmod p = A^b \bmod p$ hội tụ về cùng một giá trị $g^{ab} \bmod p$, cả hai bên **bắt buộc phải tính trên cùng nhóm toán học** xác định bởi cặp tham số công khai $(p, g)$.
* Trong mã nguồn, `CryptoUtil.generateDhKeyPair()` của Alice/Server tự sinh hoặc lấy tham số chuẩn 2048-bit. Bob/Client gọi `CryptoUtil.generateDhKeyPair(peerKey)` để trích xuất `((DHPublicKey) peer).getParams()` (`DHParameterSpec`) trước khi chạy `KeyPairGenerator`. Nếu tự sinh bộ $(p', g')$ khác, hàm `KeyAgreement.doPhase` sẽ báo lỗi hoặc tạo ra bí mật chung hoàn toàn sai lệch.

### 4. So sánh chế độ mã hóa DES-CBC (Bài 4.1) và AES-GCM (Bài 4.2)

| Tiêu chí kỹ thuật | DES-CBC (`frm_DESCS` - Bài 4.1) | AES-GCM (`SocketProtocol` - Bài 4.2) |
| :--- | :--- | :--- |
| **Mục đích trong Lab** | Minh họa trực quan mã hóa khóa đối xứng cổ điển bằng khóa chung từ file. | Bảo mật kênh truyền mạng thực tế (Socket CLI & Swing). |
| **Độ dài khóa hiệu dụng** | **56 bit** (lưu 8 byte có 8 bit parity) – đã lỗi thời, dễ bị vét cạn trong thực tế. | **128 bit** (`deriveAesKey` lấy 16 byte) – chuẩn an toàn công nghiệp hiện đại. |
| **Kích thước khối & IV** | Khối 64 bit (8 byte), IV 8 byte, dùng đệm `PKCS5Padding`. | Khối 128 bit (16 byte), IV/Nonce 12 byte, `NoPadding` (luồng đếm CTR). |
| **Tính toàn vẹn (AEAD)** | **Không có**: CBC chỉ bảo vệ bí mật, dễ bị tấn công sửa bit / Padding Oracle nếu không kèm MAC. | **Có (AEAD)**: Tự động gắn **Authentication Tag 128 bit (16 byte)**; phát hiện mọi sửa đổi bản mã trên đường truyền. |

### 5. Kiến trúc đa luồng trong Java Swing (`ServerWorker`) và an toàn giao diện (EDT)
* Mọi sự kiện nút bấm trên Java Swing chạy trên **Event Dispatch Thread (EDT)**. Lời gọi `serverSocket.accept()` và `in.readUTF()` là các tác vụ **blocking I/O** (chờ vô thời hạn đến khi có kết nối hoặc gói tin).
* Nếu đặt trực tiếp trong `btn_startActionPerformed`, EDT bị chặn khiến cửa sổ `frm_socket_Server` không thể vẽ lại giao diện hay nhận thao tác bấm nút `Stop`.
* Giải pháp trong bài Lab tách vòng lặp mạng sang luồng nền daemon (`ServerWorker`), đồng thời đẩy mọi lệnh cập nhật `txt_log` quay lại EDT thông qua `SwingUtilities.invokeLater(...)` để tránh xung đột bộ nhớ giao diện Swing.

---

## VII. DANH MỤC MINH CHỨNG THỰC NGHIỆM VÀ TÀI LIỆU THAM KHẢO

### 1. Bảng kiểm kê minh chứng cần thu thập khi hoàn thiện nộp bài Lab 4

| Ký hiệu | Nội dung minh chứng thực nghiệm | Đối tượng kiểm tra | Trạng thái |
| :---: | :--- | :--- | :---: |
| **H1** | Ảnh chụp `Clean and Build` (`BUILD SUCCESS`) project `LAB4_DHSocket` và cấu trúc thư mục `data_lab4` chứa `A.pub`, `B.pub`, `A.txt`, `B.txt`. | NetBeans / Maven & `data_lab4` | Chờ thực thi |
| **H2** | Ảnh chụp song song `frm_Alice` và `frm_Bob` sau khi hoàn thành đủ 4 nút: vân tay SHA-256 và khóa DES (HEX) trùng nhau; ảnh thông báo lỗi khi Bob bấm Generate trước Alice. | `frm_Alice` & `frm_Bob` | Chờ thực thi |
| **H3** | Ảnh chụp `frm_DESCS` mã hóa bằng `A.txt`, giải mã thành công bằng `B.txt`, và hộp thoại báo lỗi khi sửa 1 ký tự khóa. | `frm_DESCS` | Chờ thực thi |
| **H4** | Ảnh chụp 2 tab Output chạy CLI (`socket_Server` và `socket_Client`) với vân tay AES trùng khớp, gửi `"Hello Server"` và `"Xin chao Lab 4"`. | `socket_Server` & `socket_Client` | Chờ thực thi |
| **H5** | Ảnh chụp `frm_socket_Server` và `frm_socket_Client` trao đổi thông điệp tiếng Việt có dấu, ngắt kết nối và kết nối lại tạo vân tay AES mới. | `frm_socket_Server` & `frm_socket_Client` | Chờ thực thi |
| **H6** | Ảnh chụp `frm_Menu`, `frm_KetNoiSQL` (Test Connection thành công), `frm_LichSu` và kết quả truy vấn `03_Kiem_Tra.sql` trong SSMS. | `frm_Menu`, `frm_KetNoiSQL`, `frm_LichSu`, SSMS | Chờ thực thi |
| **H7** | Minh chứng kiểm tra bảo mật: Không lưu khóa riêng (`PrivateKey`) ra đĩa (`data_lab4` chỉ có `.pub` và khóa DES dẫn xuất) và `dbo.EventHistory` không lưu plaintext/key. | `LocalExchange`, `HistoryDao` | Đã kiểm chứng thiết kế |

### 2. Tài liệu tham khảo chuẩn mực

* **[1]:** Huỳnh Kòm – *Tài liệu Hướng dẫn thực hành từng bước LAB 4: Trao đổi khóa Diffie–Hellman và TCP Socket (Alice – Bob – DESCS – Socket CLI – Socket Swing – SQL Server)*, Học phần An toàn và Bảo mật Thông tin, 2026.
* **[2]:** RFC 2631 – *Diffie-Hellman Key Agreement Method*, IETF.
* **[3]:** RFC 3526 / RFC 7919 – *More Modular Exponential (MODP) Diffie-Hellman groups / Negotiated Finite Field Diffie-Hellman Ephemeral Parameters*, IETF.
* **[4]:** National Institute of Standards and Technology (NIST) – *SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography*.
* **[5]:** National Institute of Standards and Technology (NIST) – *SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*.
* **[6]:** Oracle Corporation – *Java Cryptography Architecture (JCA) Reference Guide for JDK 17* & *The Java Tutorials: Custom Networking (All About Sockets)*.
* **[7]:** Microsoft Corporation – *Microsoft JDBC Driver for SQL Server Documentation*.
