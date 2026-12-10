# Nhận diện lỗ hổng từ tính năng

Trong CTF hộp đen, bạn không đọc được mã nguồn. Thứ duy nhất bạn có là **tính năng** của ứng dụng. Tin vui là lập trình viên (kể cả người ra đề) hay code một tính năng theo cùng vài cách quen thuộc. Mỗi cách lại có kiểu lỗi đặc trưng. Nhìn tính năng mà đoán được cách code, bạn sẽ đoán được lỗi.

Câu hỏi cốt lõi luôn là: **"Nếu viết vội, mình sẽ code tính năng này thế nào, và mình đang tin vào cái gì?"**

## Mục lục

- [Cách dùng trang này](#cách-dùng-trang-này)
- [Bảng tra nhanh](#bảng-tra-nhanh)
- [Chi tiết theo nhóm tính năng](#chi-tiết-theo-nhóm-tính-năng)
- [Dấu hiệu từ tên tham số](#dấu-hiệu-từ-tên-tham-số)
- [Dấu hiệu từ thông báo lỗi](#dấu-hiệu-từ-thông-báo-lỗi)
- [Dấu hiệu từ đề bài](#dấu-hiệu-từ-đề-bài)
- [Lưu ý an toàn khi thăm dò](#lưu-ý-an-toàn-khi-thăm-dò)

## Cách dùng trang này

1. Dạo hết tính năng của bài (xem [Quy trình làm bài](01-Quy-Trinh-Lam-Bai.md)).
2. Với mỗi tính năng, tìm dòng tương ứng trong [Bảng tra nhanh](#bảng-tra-nhanh) để có danh sách lỗi nên nghĩ tới.
3. Đọc phần chi tiết bên dưới để lấy **phép thử đầu tiên**: request rẻ nhất giúp xác nhận hoặc loại bỏ giả thuyết.
4. Có dấu hiệu dương tính rồi thì mở trang của nhóm lỗi đó để khai thác.

Một tính năng có thể dính nhiều lỗi cùng lúc. Đừng dừng lại ở giả thuyết đầu tiên nếu nó thất bại.

## Bảng tra nhanh

| Tính năng bạn thấy | Nên nghĩ tới |
|---|---|
| Đăng nhập, đăng ký, quên mật khẩu | SQL injection, NoSQL injection, mass assignment, liệt kê tài khoản, token đặt lại mật khẩu yếu, Host header |
| Tìm kiếm, lọc, sắp xếp, phân trang | SQL injection (cả trong `ORDER BY`), NoSQL injection, XSS phản xạ, rò rỉ dữ liệu qua ORM |
| Bình luận, hồ sơ, tên hiển thị, bài viết | XSS lưu trữ, template injection, second-order SQL injection |
| "Gửi cho admin xem", báo cáo, phản hồi, liên hệ | XSS có bot, CSRF, lấy trang nội bộ qua trình duyệt của bot |
| Tải lên tệp, ảnh đại diện, nhập dữ liệu | File upload, XSS qua SVG, XXE qua SVG/DOCX, zip slip, deserialization |
| Xem hoặc tải tệp theo tên (`?file=`, `?page=`) | Path traversal, LFI |
| Nhập URL (xem trước liên kết, lấy ảnh từ URL, webhook) | SSRF, open redirect |
| Công cụ mạng (ping, nslookup, whois, traceroute) | Command injection, argument injection |
| Thiệp, lời chào, email mẫu, "xem trước", giao diện tuỳ biến | Template injection (phía server hoặc phía client), format string |
| Xuất PDF, chụp ảnh trang, in hoá đơn | SSRF và đọc tệp cục bộ qua trình duyệt không giao diện, XSS phía server |
| Nhận XML, SVG, DOCX, XLSX, RSS, SOAP | XXE |
| Cookie hoặc token trông lạ (base64, có dấu chấm, hex dài) | JWT, cookie ký bằng khoá yếu, deserialization, mật mã dùng sai |
| Giỏ hàng, thanh toán, mã giảm giá, chuyển điểm, rút tiền | Lỗi logic nghiệp vụ, race condition |
| ID trong URL hoặc body (`/order/1002`, `{"id":7}`) | IDOR, kiểm soát truy cập, mass assignment |
| API JSON, tài liệu API (`/swagger.json`) | Mass assignment, NoSQL injection, nhầm kiểu dữ liệu, endpoint ẩn |
| Endpoint GraphQL | Introspection, IDOR qua truy vấn, injection trong tham số |
| Chat trực tuyến dùng WebSocket | XSS qua tin nhắn, CSWSH, injection trong tin nhắn |
| Đổi email, đổi mật khẩu, cài đặt tài khoản | CSRF, IDOR, thiếu kiểm tra mật khẩu cũ |
| Chuyển hướng sau đăng nhập (`?next=`), đăng nhập bằng Google/GitHub | Open redirect, cấu hình OAuth sai |
| Chọn ngôn ngữ, giao diện (`?lang=en`, `?theme=dark`) | LFI, path traversal |
| Trang có bộ nhớ đệm (header `X-Cache`, `Age`) | Web cache poisoning, web cache deception |
| Chatbot, trợ lý AI trong ứng dụng | Prompt injection, LLM gọi API nguy hiểm |
| Sao lưu, khôi phục, nhập JSON/YAML | Deserialization, zip slip, XXE |
| Chạy code trực tuyến, máy tính biểu thức, "sandbox" | Code injection, thoát sandbox |
| Mã OTP, mã xác nhận, giới hạn số lần thử | Lỗi logic, race condition, dùng lại mã |

## Chi tiết theo nhóm tính năng

### Đăng nhập, đăng ký, quên mật khẩu

**Vì sao hay dính:** form đăng nhập đi thẳng vào cơ sở dữ liệu với câu truy vấn kiểu `WHERE username='...' AND password='...'`. Đăng ký thì hay nhận nguyên object người dùng gửi lên rồi lưu luôn. Quên mật khẩu thì phải sinh token và gửi email, rất dễ sinh token đoán được hoặc dựng đường dẫn từ header `Host`.

**Phép thử đầu tiên:**

```text
username=admin'-- -&password=x            # SQL injection kiểu chuỗi
username=admin&password[$ne]=x            # NoSQL injection qua tham số dạng mảng
{"username":"admin","password":{"$ne":null}}   # NoSQL injection qua JSON
username=admin&password[]=x               # đổi kiểu dữ liệu, xem lỗi gì
```

Khi đăng ký, thêm các trường "đặc quyền" xem server có nhận không:

```json
{"username":"toi","password":"123","role":"admin","isAdmin":true,"admin":1}
```

**Dấu hiệu dương tính:** đăng nhập được không cần mật khẩu, lỗi cú pháp SQL, lỗi kiểu dữ liệu, thông báo "sai mật khẩu" khác "không tồn tại tài khoản" (liệt kê được tài khoản), sau khi đăng ký thấy quyền admin.

Thêm vài ý nữa nên thử: đăng ký tên `admin ` (thừa dấu cách) hoặc `Admin` để xem có đè lên tài khoản thật không, đổi header `Host` khi bấm quên mật khẩu xem đường dẫn trong email có đổi theo không.

Đọc tiếp: [SQL Injection](../SQL-Injection/README.md), [NoSQL Injection](../NoSQL-Injection/README.md), [JWT](../JWT/README.md).

### Tìm kiếm, lọc, sắp xếp, phân trang

**Vì sao hay dính:** tìm kiếm thường là `WHERE name LIKE '%...%'`. Sắp xếp thì không thể dùng tham số hoá cho tên cột, nên lập trình viên hay ghép thẳng vào `ORDER BY`. Từ khoá tìm kiếm lại thường được in ra trang ("Kết quả cho: ...").

**Phép thử đầu tiên:**

```text
q=abc'                     # lỗi cú pháp?
q=abc' AND '1'='1          # ra kết quả như q=abc ?
q=abc' AND '1'='2          # ra rỗng?
q=%                        # ký tự đại diện của LIKE: ra tất cả?
sort=name                  # so với
sort=(CASE WHEN 1=1 THEN name ELSE price END)
q=<b>xyz</b>               # thẻ HTML có được giữ nguyên khi in ra?
```

**Dấu hiệu dương tính:** cặp đúng/sai cho kết quả khác nhau, `%` trả về mọi thứ, thứ tự sắp xếp đổi theo biểu thức, chữ `xyz` hiện đậm.

Đọc tiếp: [SQL Injection](../SQL-Injection/README.md), [XSS](../XSS/README.md).

### Bình luận, hồ sơ, tên hiển thị, bài viết

**Vì sao hay dính:** dữ liệu được lưu lại rồi hiển thị cho người khác (kể cả admin). Nếu hiển thị thiếu mã hoá thì thành XSS lưu trữ. Nếu tên của bạn được ghép vào một chuỗi template ("Xin chào {tên}") trước khi render thì thành template injection.

**Phép thử đầu tiên:**

```text
<b>test</b>"'<>              # xem ký tự nào bị mã hoá khi hiển thị
{{7*7}}${7*7}<%= 7*7 %>      # xem có chỗ nào hiện 49
```

**Dấu hiệu dương tính:** thẻ HTML được giữ nguyên, ở đâu đó trên trang (hoặc trong email, PDF) hiện số `49`.

Đọc tiếp: [XSS](../XSS/README.md), [Server-Side Template Injection](../Server-Side-Template-Injection/README.md).

### "Gửi cho admin xem", báo cáo, phản hồi, liên hệ

**Vì sao hay dính:** trong CTF, câu "admin sẽ xem nội dung bạn gửi" gần như luôn có nghĩa là có một con bot (thường là Chrome không giao diện) đăng nhập sẵn bằng tài khoản admin và mở nội dung của bạn. Mục tiêu là chạy được JavaScript trong trình duyệt của bot.

**Phép thử đầu tiên:** gửi một nội dung có tải tài nguyên từ máy bạn, để xem bot có mở không và có ra được Internet không:

```html
<img src="https://ATTACKER/bot-da-mo">
```

**Dấu hiệu dương tính:** máy chủ của bạn nhận request, `User-Agent` có chữ `HeadlessChrome`. Nếu không nhận được gì, có thể bot không ra được Internet. Khi đó phải lấy dữ liệu ngay trong ứng dụng (xem [Đưa dữ liệu ra ngoài](05-Dua-Du-Lieu-Ra-Ngoai.md)).

Đọc tiếp: [XSS](../XSS/README.md), đặc biệt phần lấy dữ liệu qua bot.

### Tải lên tệp, ảnh đại diện, nhập dữ liệu

**Vì sao hay dính:** kiểm tra tệp đúng cách là việc khó. Lập trình viên hay chỉ kiểm tra đuôi tệp, hoặc `Content-Type` do trình duyệt tự khai, hoặc vài byte đầu tệp. Tệp lại thường được lưu trong thư mục web, truy cập trực tiếp được.

**Phép thử đầu tiên:** tải lên một tệp hợp lệ trước để biết tệp được lưu ở đâu, tên có bị đổi không. Sau đó đổi dần từng thứ: đuôi tệp, `Content-Type`, nội dung.

```text
anh.png  ->  anh.php  ->  anh.php.png  ->  anh.phtml  ->  anh.svg (chứa script)
```

**Dấu hiệu dương tính:** tệp `.php` được chạy (thấy kết quả thay vì mã nguồn), tệp SVG chạy được script khi mở trực tiếp.

Đọc tiếp: [File Upload](../File-Upload/README.md).

### Xem hoặc tải tệp theo tên

**Vì sao hay dính:** cách code nhanh nhất là `open("files/" + ten_tep)`. Lập trình viên tin rằng tên tệp chỉ là tên, không chứa `../`.

**Phép thử đầu tiên:**

```text
file=../../../../../../etc/passwd
file=....//....//....//....//etc/passwd
file=/etc/passwd
file=..%2f..%2f..%2f..%2fetc%2fpasswd
page=php://filter/convert.base64-encode/resource=index     # nếu là PHP include
```

**Dấu hiệu dương tính:** thấy dòng `root:x:0:0:root:/root:/bin/bash`, hoặc một chuỗi base64 dài giải mã ra mã nguồn PHP.

Đọc tiếp: [Path Traversal và LFI](../Path-Traversal-LFI/README.md).

### Nhập URL: xem trước liên kết, lấy ảnh từ URL, webhook

**Vì sao hay dính:** server phải tự gửi request tới URL bạn đưa. Nếu không kiểm tra kỹ, bạn có thể bắt server gửi request tới chính nó (`127.0.0.1`) hoặc mạng nội bộ, nơi có những dịch vụ không yêu cầu đăng nhập.

**Phép thử đầu tiên:**

```text
url=https://ATTACKER/ssrf-test          # server có gọi ra không, User-Agent là gì
url=http://127.0.0.1/                   # có lấy được trang nội bộ không
url=http://127.0.0.1:6379/              # thử cổng của dịch vụ nội bộ hay gặp
url=file:///etc/passwd                  # có hỗ trợ scheme file không
```

**Dấu hiệu dương tính:** nhận được request từ IP của server, nội dung trang nội bộ hiện ra, thông báo lỗi khác nhau giữa cổng mở và cổng đóng.

Đọc tiếp: [SSRF](../SSRF/README.md).

### Công cụ mạng và hệ thống

Ping, traceroute, nslookup, whois, "kiểm tra máy chủ", nén và giải nén, chuyển đổi định dạng ảnh hay video.

**Vì sao hay dính:** cách làm nhanh nhất là gọi chương trình có sẵn của hệ điều hành qua shell và ghép dữ liệu người dùng vào câu lệnh.

**Phép thử đầu tiên:**

```text
127.0.0.1;id
127.0.0.1|id
127.0.0.1%0aid
127.0.0.1$(id)
127.0.0.1`id`
127.0.0.1;sleep 3          # dùng khi không thấy kết quả in ra
```

**Dấu hiệu dương tính:** thấy `uid=...` trong kết quả, hoặc phản hồi chậm đúng 3 giây.

Đọc tiếp: [Command Injection](../Command-Injection/README.md).

### Thiệp, lời chào, email mẫu, "xem trước", giao diện tuỳ biến

**Vì sao hay dính:** để chèn tên người dùng vào một mẫu, lập trình viên hay ghép chuỗi rồi đưa cả chuỗi cho template engine render. Lúc này dữ liệu của bạn trở thành **mã template**.

**Phép thử đầu tiên:**

```text
{{7*7}}   ${7*7}   <%= 7*7 %>   #{7*7}   {7*7}   *{7*7}
${{<%[%'"}}%\.            # chuỗi "phá" cú pháp, gây lỗi ở hầu hết engine
```

**Dấu hiệu dương tính:** hiện `49`, hoặc trang lỗi có tên engine (`jinja2.exceptions`, `Twig\Error`, `freemarker.core`...). Nếu chỉ hiện `49` trên trình duyệt mà mã nguồn trang vẫn là `{{7*7}}` thì đó là template phía client (AngularJS, Vue), tức là XSS.

Đọc tiếp: [Server-Side Template Injection](../Server-Side-Template-Injection/README.md).

### Xuất PDF, chụp ảnh trang, in hoá đơn

**Vì sao hay dính:** nhiều thư viện tạo PDF thực chất là một trình duyệt chạy trên server. Nó render HTML có chứa dữ liệu của bạn, tức là HTML của bạn được chạy **trên server**.

**Phép thử đầu tiên:** điền vào các trường sẽ xuất hiện trong PDF:

```html
<img src="https://ATTACKER/pdf">
<iframe src="file:///etc/passwd" width="800" height="800"></iframe>
<script>document.write(location.href)</script>
```

**Dấu hiệu dương tính:** máy bạn nhận request từ server, nội dung `/etc/passwd` nằm trong PDF, PDF in ra một đường dẫn `file://` hoặc `http://127.0.0.1`.

Đọc tiếp: [SSRF](../SSRF/README.md), [XSS](../XSS/README.md).

### Nhận XML, SVG, DOCX, XLSX

**Vì sao hay dính:** trình phân tích XML cũ hoặc cấu hình sai cho phép khai báo thực thể ngoài (external entity), đọc được tệp trên server. DOCX, XLSX, SVG đều là XML bên trong.

**Phép thử đầu tiên:** nếu API nhận JSON, thử đổi sang XML (`Content-Type: application/xml`) với cùng nội dung. Rồi thử một thực thể nội bộ vô hại:

```xml
<?xml version="1.0"?>
<!DOCTYPE r [<!ENTITY t "XXE_OK">]>
<r>&t;</r>
```

**Dấu hiệu dương tính:** chữ `XXE_OK` hiện ra ở chỗ đáng lẽ là `&t;`.

### Cookie hoặc token trông lạ

**Vì sao hay dính:** trạng thái đăng nhập được lưu ở phía client. Nếu khoá ký yếu, thuật toán dùng sai, hoặc server giải tuần tự hoá object từ cookie, bạn có thể tự tạo cookie của admin.

**Phép thử đầu tiên:** giải mã cookie trước (xem [Mã hoá và giải mã](04-Ma-Hoa-Va-Giai-Ma.md)). Sau đó sửa một ký tự rồi gửi lại, xem server báo lỗi gì:

```text
eyJ...  . eyJ... . abc...    # JWT, xem trang JWT
.eJy...                      # cookie phiên của Flask (nén), thử bẻ khoá bí mật offline
rO0AB...                     # Java serialized object
gASV... / gAN9...            # Python pickle
Tzo0Oi... (O:4:")            # PHP serialize
```

**Dấu hiệu dương tính:** server chấp nhận token đã sửa, lỗi lộ tên lớp hay hàm giải tuần tự hoá (`unserialize()`, `pickle`, `ObjectInputStream`).

Đọc tiếp: [JWT](../JWT/README.md), [Insecure Deserialization](../Insecure-Deserialization/README.md).

### Giỏ hàng, thanh toán, mã giảm giá, chuyển điểm

**Vì sao hay dính:** đây là nơi lập trình viên hay quên mất người dùng có thể gửi **bất kỳ giá trị nào**, và có thể gửi **nhiều request cùng lúc**.

**Phép thử đầu tiên:**

```text
quantity=-1          price=0          price=0.0001
quantity=99999999999 (tràn số)         coupon dùng hai lần
```

Và gửi cùng một request (dùng mã giảm giá, rút tiền) nhiều lần **song song** bằng tính năng gửi nhóm của Burp Repeater.

**Dấu hiệu dương tính:** tổng tiền âm, số dư tăng vô lý, mã giảm giá được áp dụng nhiều lần.

### ID trong URL hoặc body

**Vì sao hay dính:** server kiểm tra bạn đã đăng nhập, nhưng quên kiểm tra **đối tượng đó có phải của bạn không**.

**Phép thử đầu tiên:** tạo hai tài khoản, lấy ID của tài khoản này dùng cho tài khoản kia. Thử ID nhỏ (`1`, `0`), ID của admin, đổi `GET` thành `PUT`/`DELETE`.

**Dấu hiệu dương tính:** xem hoặc sửa được dữ liệu của người khác.

### API JSON và tài liệu API

**Vì sao hay dính:** framework hay gán thẳng object JSON vào model (mass assignment). Dữ liệu JSON lại có kiểu, nên server mong một chuỗi mà bạn gửi object hay mảng thì nhiều chuyện lạ xảy ra.

**Phép thử đầu tiên:** tìm tài liệu API (`/swagger.json`, `/openapi.json`, `/api-docs`, `/v2/api-docs`), thử thêm trường lạ vào body, đổi kiểu dữ liệu từng trường, thử phiên bản API cũ (`/api/v1/` khi ứng dụng dùng `/api/v2/`).

### Chọn ngôn ngữ, giao diện, trang

**Vì sao hay dính:** cách làm phổ biến ở PHP là `include("lang/" . $_GET['lang'] . ".php")`.

**Phép thử đầu tiên:**

```text
lang=../../../../etc/passwd
lang=php://filter/convert.base64-encode/resource=index
lang=en%00              # rất cũ, PHP trước 5.3.4
```

Đọc tiếp: [Path Traversal và LFI](../Path-Traversal-LFI/README.md).

### Chạy code trực tuyến, máy tính biểu thức, "sandbox"

**Vì sao hay dính:** dùng `eval` để tính biểu thức là cách nhanh nhất. "Sandbox" tự viết thì gần như luôn có lỗ.

**Phép thử đầu tiên:**

```text
7*7                          # tính đúng 49 chưa chắc là eval
__import__('os').getcwd()    # Python
require('os').hostname()     # Node.js, nếu có require
this.constructor.constructor('return process')().version   # Node.js không có require
```

## Dấu hiệu từ tên tham số

Tên tham số là gợi ý miễn phí. Lập trình viên đặt tên theo đúng chức năng:

| Tên tham số | Nên nghĩ tới |
|---|---|
| `file`, `path`, `page`, `doc`, `folder`, `template`, `lang`, `include`, `view` | Path traversal, LFI |
| `url`, `uri`, `link`, `src`, `dest`, `target`, `webhook`, `callback`, `feed`, `image_url` | SSRF, open redirect |
| `next`, `redirect`, `return`, `returnUrl`, `continue`, `goto` | Open redirect, XSS qua `javascript:` |
| `cmd`, `exec`, `command`, `ip`, `host`, `domain`, `ping` | Command injection |
| `id`, `uid`, `user_id`, `order`, `account`, `invoice` | IDOR, SQL injection kiểu số |
| `sort`, `order`, `orderby`, `column`, `dir` | SQL injection trong `ORDER BY` |
| `q`, `search`, `query`, `keyword`, `filter`, `where` | SQL/NoSQL injection, XSS phản xạ |
| `name`, `greeting`, `message`, `title`, `subject` | Template injection, XSS |
| `xml`, `data`, `soap`, `feed` | XXE |
| `callback`, `jsonp`, `cb` | JSONP: XSS, vượt CSP |
| `debug`, `test`, `admin`, `dev`, `role`, `isAdmin` | Tính năng ẩn, leo quyền |
| `token`, `jwt`, `session`, `auth`, `key`, `sig` | Giả mạo token |

## Dấu hiệu từ thông báo lỗi

Một dòng lỗi có thể cho biết chính xác lỗ hổng và công nghệ:

| Thông báo lỗi chứa | Ý nghĩa |
|---|---|
| `You have an error in your SQL syntax` | SQL injection, MySQL/MariaDB |
| `unterminated quoted string`, `syntax error at or near` | SQL injection, PostgreSQL |
| `unrecognized token`, `near "...": syntax error` | SQL injection, SQLite |
| `Unclosed quotation mark after the character string` | SQL injection, MSSQL |
| `ORA-01756`, `ORA-00933` | SQL injection, Oracle |
| `MongoServerError`, `CastError`, `unknown operator: $...` | NoSQL injection, MongoDB/Mongoose |
| `jinja2.exceptions`, `UndefinedError` | Template injection, Jinja2 |
| `Twig\Error`, `Twig_Error_Syntax` | Template injection, Twig |
| `freemarker.core.`, `FreeMarker template error` | Template injection, Freemarker |
| `include(): Failed opening`, `failed to open stream` | LFI, PHP |
| `sh: 1: ...: not found`, `/bin/sh: ...` | Command injection |
| `unserialize(): Error at offset` | PHP deserialization |
| `_pickle.UnpicklingError`, `invalid load key` | Python pickle |
| `java.io.StreamCorruptedException`, `ObjectInputStream` | Java deserialization |
| `DOCTYPE is disallowed`, `External entity` | Bộ phân tích XML, có thể XXE |
| `invalid signature`, `jwt malformed`, `alg` | JWT |
| `Werkzeug Debugger`, `Traceback (most recent call last)` | Flask/Python ở chế độ debug |
| `Whitelabel Error Page` | Spring Boot |
| `Cannot GET /...` | Node.js Express |

## Dấu hiệu từ đề bài

- Đề nói "admin sẽ xem", "bot", "báo cáo cho quản trị viên": bài phía client, có bot.
- Đề nói "flag ở /flag.txt" hoặc "đọc được tệp": path traversal, LFI, XXE, SSRF với `file://`, hoặc RCE.
- Đề nói "trở thành admin", "đăng nhập với tư cách admin": giả mạo phiên, SQL/NoSQL injection, mass assignment, lỗi logic.
- Đề nói "nhanh lên", "giới hạn", "chỉ một lần", "khuyến mãi": race condition.
- Đề nhắc tới tên thư viện, phiên bản cụ thể: tra CVE của phiên bản đó.
- Đề có tệp `Dockerfile` hoặc `docker-compose.yml`: xem flag được đặt bằng biến môi trường hay tệp, ứng dụng chạy bằng user nào.

## Lưu ý an toàn khi thăm dò

- Ở những tính năng **thay đổi dữ liệu** (đổi mật khẩu, xoá, cập nhật hồ sơ), tránh payload kiểu `' OR 1=1-- -`. Nếu nó lọt vào một câu `UPDATE` hay `DELETE`, nó có thể sửa hoặc xoá toàn bộ bảng, làm hỏng bài của cả giải. Ưu tiên phép thử kiểu `AND`, hoặc phép thử chỉ đọc.
- Thăm dò bằng tay, từng request một. Không cần bắn hàng nghìn request mới tìm ra lỗi.
- Đừng thử trên hạ tầng của ban tổ chức (trang chấm điểm, trang đăng ký) nếu đề không cho phép.
