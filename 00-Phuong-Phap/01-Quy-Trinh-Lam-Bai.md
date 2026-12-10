# Quy trình làm một bài CTF Web

Trong giải 4 tiếng không có AI, thứ làm bạn mất điểm nhiều nhất thường không phải là thiếu kiến thức. Đó là thời gian chết: loay hoay với một giả thuyết sai quá lâu, quên mất tham số đã thử, hoặc mở bài khó trước bài dễ. Trang này đưa ra một quy trình cố định để bạn áp dụng cho mọi bài, đỡ phải nghĩ "giờ làm gì tiếp".

![Quy trình làm một bài CTF Web](hinh-anh/quy-trinh-lam-bai.svg)

## Mục lục

- [Trước giờ thi: chuẩn bị đồ nghề](#trước-giờ-thi-chuẩn-bị-đồ-nghề)
- [Bước 1: Đọc đề thật kỹ](#bước-1-đọc-đề-thật-kỹ)
- [Bước 2: Dạo một vòng tính năng](#bước-2-dạo-một-vòng-tính-năng)
- [Bước 3: Lập giả thuyết từ tính năng](#bước-3-lập-giả-thuyết-từ-tính-năng)
- [Bước 4: Thử rẻ trước, đắt sau](#bước-4-thử-rẻ-trước-đắt-sau)
- [Bước 5: Khai thác và lấy flag](#bước-5-khai-thác-và-lấy-flag)
- [Chia thời gian trong giải 4 tiếng](#chia-thời-gian-trong-giải-4-tiếng)
- [Khi nào nên mở gợi ý](#khi-nào-nên-mở-gợi-ý)
- [Khi bế tắc: danh sách tự hỏi](#khi-bế-tắc-danh-sách-tự-hỏi)
- [Mẫu ghi chép cho mỗi bài](#mẫu-ghi-chép-cho-mỗi-bài)
- [Sau giải](#sau-giải)

## Trước giờ thi: chuẩn bị đồ nghề

Chuẩn bị kỹ một lần, giải nào cũng dùng lại được:

- **Burp Suite** (bản Community là đủ) kèm trình duyệt có sẵn của Burp, để khỏi phải cấu hình proxy.
- **CyberChef bản offline**: tải tệp HTML về máy, mở bằng trình duyệt là dùng được, không cần mạng.
- **Một chỗ nhận request từ máy đích**: Burp Collaborator (bản Pro), webhook.site, hoặc một máy chủ có IP công khai. Cần cho XSS, SSRF, blind injection.
- **Python 3 kèm thư viện `requests`** để viết script nhỏ khi phải lặp lại nhiều lần (ví dụ dò dữ liệu từng ký tự).
- **Một tệp ghi chép** theo [mẫu ở cuối trang](#mẫu-ghi-chép-cho-mỗi-bài).
- **Đọc luật giải**: định dạng flag, có cấm công cụ tự động không, giới hạn số request, mở gợi ý mất bao nhiêu điểm. Rất nhiều giải cấm dò quét hàng loạt, vi phạm là bị loại.

## Bước 1: Đọc đề thật kỹ

Đề bài chứa nhiều gợi ý hơn bạn nghĩ:

- **Tên bài** hay là một cách chơi chữ. Bài tên có chữ "pickle" thì nghĩ ngay đến Python pickle. Có "jinja", "template", "render" thì nghĩ đến template injection. "Cookie", "token", "session" thường liên quan đến giả mạo phiên đăng nhập. "Race", "fast", "flash sale" hay là race condition.
- **Mô tả bài** cho biết mục tiêu: "đọc được bí mật của admin", "flag nằm ở /flag.txt", "admin sẽ xem báo cáo của bạn". Câu cuối gần như chắc chắn là bài phía client (XSS, CSRF) có bot đóng vai admin.
- **Điểm và số đội đã giải** (với giải chấm điểm động) cho bạn biết độ khó thật. Bài nhiều đội giải mà mình chưa ra thì thường do mình bỏ sót chỗ nào đó đơn giản.
- **Tệp đính kèm**: có mã nguồn thì đọc code trước, nhanh hơn đoán rất nhiều. Có `Dockerfile` thì xem flag được đặt ở đâu, chạy bằng user nào, dùng phiên bản thư viện nào.

## Bước 2: Dạo một vòng tính năng

Mục tiêu của bước này là **liệt kê**, chưa tấn công vội.

1. Bật Burp, dùng ứng dụng như người dùng bình thường: đăng ký, đăng nhập, bấm mọi nút, điền mọi form, tải lên thử một tệp.
2. Mở **HTTP history** của Burp và ghi lại: các endpoint, tham số (cả trong URL, body, cookie, header), định dạng dữ liệu (form, JSON, XML, multipart).
3. Xem mã nguồn trang (`Ctrl+U`) và các tệp JavaScript. Tìm đường dẫn API ẩn, comment của lập trình viên, khoá hay token để quên, tính năng chỉ admin mới thấy. Nếu có tệp `.js.map` thì đó là mã nguồn gốc chưa nén, đọc rất sướng.
4. Thử tay vài đường dẫn hay có. Chỉ vài request, không phải dò hàng loạt:

```text
/robots.txt   /sitemap.xml   /.git/HEAD   /.env   /backup.zip
/admin   /api   /api/docs   /swagger.json   /openapi.json   /graphql
/debug   /console   /server-status   /.DS_Store   /package.json
```

5. Nhìn header phản hồi (`Server`, `X-Powered-By`, tên cookie) để đoán công nghệ. Chi tiết ở [Nhận diện công nghệ](07-Nhan-Dien-Cong-Nghe.md).
6. Cố tình gây lỗi: gửi kiểu dữ liệu sai, bỏ trống tham số bắt buộc, truy cập trang không tồn tại. Trang lỗi chi tiết (stack trace) là mỏ vàng.

## Bước 3: Lập giả thuyết từ tính năng

Với mỗi tính năng, hãy tự hỏi: **"Nếu mình là lập trình viên đang viết vội, mình sẽ code tính năng này thế nào, và mình đang tin tưởng vào cái gì?"**

Ví dụ một tính năng "kiểm tra máy chủ còn sống không" nhận vào một địa chỉ IP. Cách code nhanh nhất là gọi lệnh `ping` của hệ điều hành và ghép thẳng địa chỉ vào lệnh. Lập trình viên đang tin rằng người dùng chỉ nhập địa chỉ IP. Giả thuyết đầu tiên của bạn là command injection.

Bảng tra đầy đủ nằm ở [Nhận diện lỗ hổng từ tính năng](02-Nhan-Dien-Tu-Tinh-Nang.md). Sau bước này bạn nên có một danh sách giả thuyết, xếp theo thứ tự **khả năng cao nhất và thử rẻ nhất lên trước**.

## Bước 4: Thử rẻ trước, đắt sau

- **Mỗi giả thuyết cần một phép thử quyết định**: một request mà kết quả trả lời rõ ràng có hoặc không. Ví dụ với SQL injection, cặp `' AND '1'='1` và `' AND '1'='2` cho hai kết quả khác nhau là gần như chắc chắn có lỗi.
- **Mỗi lần chỉ đổi một thứ.** Đổi hai thứ cùng lúc thì khi kết quả thay đổi, bạn không biết do cái nào.
- **So sánh phản hồi cẩn thận**: độ dài, mã trạng thái, thời gian phản hồi, header. Dùng Comparer của Burp khi hai phản hồi trông giống nhau.
- **Đặt giới hạn thời gian**: mỗi giả thuyết tối đa 20 đến 30 phút. Hết giờ mà chưa có tiến triển thì ghi lại những gì đã thử rồi chuyển sang giả thuyết khác.

## Bước 5: Khai thác và lấy flag

Xác nhận được lỗi rồi thì nâng cấp dần lên mục tiêu:

1. Đọc lại đề để biết flag nằm đâu: trong cơ sở dữ liệu, trong tệp, trong biến môi trường, hay trong tài khoản admin.
2. Chọn con đường ngắn nhất tới đó. Không cần RCE nếu chỉ cần đọc một bảng trong cơ sở dữ liệu.
3. Kiểm tra định dạng flag trước khi nộp. Nhiều giải giới hạn số lần nộp sai.

## Chia thời gian trong giải 4 tiếng

| Thời điểm | Việc nên làm |
|---|---|
| 15 đến 20 phút đầu | Mở tất cả các bài, đọc đề, ước lượng độ khó. Chọn 2 hoặc 3 bài có vẻ dễ nhất để làm trước |
| Giữa giải | Mỗi bài làm khoảng 60 đến 75 phút rồi luân chuyển nếu bế tắc. Quay lại sau, đầu óc sẽ tỉnh hơn |
| Mỗi giả thuyết | Tối đa 20 đến 30 phút |
| 30 phút cuối | Chốt những bài đang gần xong, nộp flag. Đừng mở bài mới quá khó |

Thêm vài thói quen nhỏ nhưng có ích:

- Ghi chép liên tục, để lúc quay lại bài không phải làm lại từ đầu.
- Đứng dậy nghỉ 5 phút sau mỗi tiếng. Nhiều khi lời giải hiện ra lúc đang đi lấy nước.
- Đừng tiếc công sức đã bỏ ra. Một bài đã ngốn 90 phút không có nghĩa là nó sắp ra.

## Khi nào nên mở gợi ý

Nếu giải có gợi ý mất điểm, hãy tính nhanh:

- Đã thử hết các giả thuyết hợp lý mà vẫn bế tắc, và còn đủ thời gian để làm tiếp sau khi có gợi ý.
- Điểm sau khi trừ vẫn đáng: bài 300 điểm, gợi ý trừ 60 điểm, nếu giải được bạn vẫn có 240 điểm, hơn hẳn 0 điểm.
- Gợi ý thường chỉ ra **hướng** chứ không cho đáp án. Mở sớm vừa phải (khoảng sau 45 phút bế tắc) thường lợi hơn mở lúc gần hết giờ.

## Khi bế tắc: danh sách tự hỏi

Đọc lần lượt từng câu, câu nào trả lời "chưa" thì làm ngay:

- Đã thử **mọi** chỗ đưa dữ liệu vào chưa? Kể cả cookie, header (`User-Agent`, `X-Forwarded-For`, `Referer`), tên tham số, khoá trong JSON, phần đường dẫn URL.
- Đã thử **đổi kiểu dữ liệu** chưa? Chuỗi thành mảng (`a[]=1`), thành object (`{"$ne":1}`), thành số, thành `true`, thành `null`.
- Đã thử **đổi định dạng** chưa? Form sang JSON, JSON sang XML, đổi `Content-Type`.
- Đã thử **đổi phương thức HTTP** chưa? `GET` sang `POST`, `PUT`, `DELETE`, hoặc `HEAD`.
- Thông báo lỗi nói gì? Chép nguyên văn đi tìm trên Google, rất hay ra đúng thư viện đang dùng.
- JavaScript phía client có endpoint hay tính năng nào chưa đụng tới không?
- Lỗi có thể xảy ra ở **bước sau** không? Dữ liệu lưu ở bước này nhưng bị dùng sai ở bước khác (second-order).
- Đọc lại đề lần nữa: có từ nào trong đề mình chưa giải thích được không?
- Mình có đang cố đấm vào bộ lọc, trong khi đường đúng nằm ở chỗ khác?

## Mẫu ghi chép cho mỗi bài

```markdown
# Tên bài (điểm, số đội đã giải)
Mục tiêu theo đề:
Công nghệ đoán được:

## Endpoint và tham số
- POST /api/login {username, password} -> JSON
- GET /download?file=report.pdf

## Giả thuyết (khả năng cao, thử rẻ lên trước)
1. [ ] Path traversal ở /download?file=  -> thử ../../../../etc/passwd
2. [ ] NoSQL injection ở /api/login      -> thử {"$ne":null}

## Đã thử và kết quả
- file=../etc/passwd   -> 400 "invalid file name"  (có lọc ../)
- file=....//etc/passwd -> 200, nội dung lạ        (lọc xoá một lượt?)

## Còn nghi ngờ
```

## Sau giải

Phần này quyết định bạn tiến bộ nhanh hay chậm:

- Đọc writeup của các bài chưa giải được. Với mỗi bài, chép vào sổ tay **kiểu sai** của bộ lọc hoặc của lập trình viên, đừng chỉ chép payload. Đọc thêm về cách ghi chép này ở [Vượt bộ lọc](03-Vuot-Bo-Loc.md).
- Nếu ban tổ chức công bố mã nguồn, hãy dựng lại bài bằng Docker và tự giải lại không nhìn writeup.
- Gom các payload mới học được vào đúng thư mục trong repo này (hoặc bản fork của bạn) để lần sau tra cho nhanh.
