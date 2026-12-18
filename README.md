<p align="center">
  <img src="hinh-anh/banner.svg" alt="Payloads2HackWebCTF: kho payload Web CTF bằng tiếng Việt" width="100%">
</p>

# Payloads2HackWebCTF

Kho payload và kỹ thuật tấn công Web dành cho người chơi CTF, viết hoàn toàn bằng tiếng Việt, kể cả chữ trong hình minh hoạ.

Repo lấy cảm hứng và nhiều nội dung từ [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings), nhưng không dịch lại nguyên xi. Mình chỉ giữ những payload thực tế, có khả năng xuất hiện trong một bài CTF Web, rồi viết thêm phần phân tích cho từng cái: vì sao nó chạy, nên dùng trong tình huống nào, và bị chặn thì xoay xở ra sao. Mục tiêu là để bạn hiểu cách payload vận hành, chứ không chỉ chép một chuỗi ký tự rồi cầu may.

## Mục lục

- [Repo này dành cho ai](#repo-này-dành-cho-ai)
- [Cách dùng trong giờ thi](#cách-dùng-trong-giờ-thi)
- [Phương pháp: đọc trước tiên](#phương-pháp-đọc-trước-tiên)
- [Các nhóm lỗ hổng](#các-nhóm-lỗ-hổng)
- [Lời giải các lab PortSwigger](#lời-giải-các-lab-portswigger)
- [Nguyên tắc của repo](#nguyên-tắc-của-repo)
- [Quy ước trong repo](#quy-ước-trong-repo)
- [Đóng góp](#đóng-góp)
- [Ghi nhận nguồn và giấy phép](#ghi-nhận-nguồn-và-giấy-phép)

## Repo này dành cho ai

- Bạn đã biết sơ sơ các lỗi Web phổ biến, nhưng hay bí khi payload "chuẩn" bị chặn hoặc không thấy kết quả.
- Bạn chơi Jeopardy CTF dạng hộp đen (không có mã nguồn), muốn rút ngắn thời gian từ lúc mở bài đến lúc tìm ra lỗi.
- Bạn đang luyện [PortSwigger Web Security Academy](https://portswigger.net/web-security) và muốn có thêm một bản tra cứu bằng tiếng Việt.

Repo không dạy lại từ con số không. Mỗi trang có phần "Hiểu nhanh" để bạn nắm cơ chế, còn lại tập trung vào chuyện làm sao để khai thác được trong giờ thi.

## Cách dùng trong giờ thi

1. Mở bài, bật Burp, bấm qua mọi tính năng. Sau đó tra bảng [Nhận diện lỗ hổng từ tính năng](00-Phuong-Phap/02-Nhan-Dien-Tu-Tinh-Nang.md) để có danh sách giả thuyết.
2. Với mỗi giả thuyết, mở thư mục nhóm lỗi tương ứng, đọc mục **Phát hiện nhanh** rồi gửi payload thăm dò rẻ nhất trước.
3. Payload bị chặn thì đọc [Vượt bộ lọc](00-Phuong-Phap/03-Vuot-Bo-Loc.md) và mục **Vượt bộ lọc** trong trang của nhóm lỗi đó.
4. Payload chạy mà không thấy kết quả trả về thì xem [Đưa dữ liệu ra ngoài](00-Phuong-Phap/05-Dua-Du-Lieu-Ra-Ngoai.md).
5. Đã có lỗi trong tay mà chưa biết flag nằm đâu, hoặc chưa đưa được flag ra, thì xem [Tìm và lấy flag](00-Phuong-Phap/09-Tim-Va-Lay-Flag.md) và mục **Lấy flag** trong trang của nhóm lỗi đó. Mỗi mục **Lấy flag** có payload dò chỗ cất flag và payload đưa flag ra cho từng tình huống, đều đã chạy thử với flag thật.
6. Đã chạy được lệnh mà cần reverse shell, hoặc flag chỉ root mới đọc được, thì xem [Sau khi có RCE](00-Phuong-Phap/06-Sau-Khi-Co-RCE.md).

Mẹo tra nhanh trên GitHub: nhấn phím `t` để tìm tệp theo tên, hoặc gõ từ khoá vào ô tìm kiếm của repo (ví dụ `jinja2`, `waitfor`, `$regex`).

## Phương pháp: đọc trước tiên

Đây là phần quan trọng nhất của repo. Payload thì tra lúc nào cũng được, còn cách nghĩ thì phải luyện từ trước.

| Tệp | Nội dung |
|---|---|
| [01. Quy trình làm bài](00-Phuong-Phap/01-Quy-Trinh-Lam-Bai.md) | Làm một bài từ đầu đến cuối, chia thời gian trong giải 4 tiếng, khi nào nên mở gợi ý |
| [02. Nhận diện lỗ hổng từ tính năng](00-Phuong-Phap/02-Nhan-Dien-Tu-Tinh-Nang.md) | Bảng tra: tính năng nào hay dính lỗi gì, phép thử đầu tiên là gì |
| [03. Vượt bộ lọc](00-Phuong-Phap/03-Vuot-Bo-Loc.md) | Mổ payload thành từng "vai", 4 bước đọc bộ lọc, các kiểu sai hay gặp của bộ lọc |
| [04. Mã hoá và giải mã](00-Phuong-Phap/04-Ma-Hoa-Va-Giai-Ma.md) | Dữ liệu đi qua những lớp giải mã nào, nhận diện chuỗi lạ (base64, JWT, pickle...) |
| [05. Đưa dữ liệu ra ngoài](00-Phuong-Phap/05-Dua-Du-Lieu-Ra-Ngoai.md) | Các kênh lấy kết quả: phản hồi, lỗi, đúng/sai, thời gian, kênh ngoài, ngay trong ứng dụng |
| [06. Sau khi có RCE](00-Phuong-Phap/06-Sau-Khi-Co-RCE.md) | Tìm flag, reverse shell, đọc tệp khi bị giới hạn lệnh |
| [07. Nhận diện công nghệ](00-Phuong-Phap/07-Nhan-Dien-Cong-Nghe.md) | Đoán ngôn ngữ, framework từ header, cookie, trang lỗi, và "đặc sản lỗi" của từng nền tảng |
| [08. Công cụ](00-Phuong-Phap/08-Cong-Cu.md) | Burp Suite và các công cụ nhỏ gọn, không gây ảnh hưởng tới hệ thống của ban tổ chức |
| [09. Tìm và lấy flag](00-Phuong-Phap/09-Tim-Va-Lay-Flag.md) | Flag hay nằm ở đâu, cách dò theo thứ bạn đang có (lệnh shell, mã ngôn ngữ, đọc tệp, truy vấn, SSRF, XSS, token), cách đưa flag ra và những cái bẫy làm payload đúng trông như sai |

## Các nhóm lỗ hổng

| Nhóm lỗ hổng | Nội dung chính |
|---|---|
| [SQL Injection](SQL-Injection/README.md) | Vượt đăng nhập, UNION, error-based, blind, đọc ghi tệp, RCE. Có trang riêng cho MySQL, PostgreSQL, SQLite, MSSQL, Oracle |
| [NoSQL Injection](NoSQL-Injection/README.md) | Tiêm toán tử MongoDB (`$ne`, `$regex`, `$where`), dò dữ liệu từng ký tự |
| [Command Injection](Command-Injection/README.md) | Chèn lệnh hệ điều hành, chèn tham số, vượt lọc dấu cách, từ khoá, ký tự đặc biệt |
| [Server-Side Template Injection](Server-Side-Template-Injection/README.md) | Nhận diện template engine, từ `{{7*7}}` lên RCE: Jinja2, Twig, Freemarker, EJS, ERB... |
| [XSS](XSS/README.md) | Payload theo ngữ cảnh, vượt bộ lọc, vượt CSP, lấy dữ liệu qua bot admin |
| [Path Traversal và LFI](Path-Traversal-LFI/README.md) | Đọc tệp ngoài thư mục cho phép, wrapper PHP, từ LFI lên RCE, tính mã PIN Werkzeug |
| [File Upload](File-Upload/README.md) | Vượt kiểm tra đuôi tệp, MIME, magic bytes, tải lên tệp cấu hình |
| [SSRF](SSRF/README.md) | Vượt lọc địa chỉ nội bộ, lợi dụng khác biệt khi phân tích URL, gopher tới dịch vụ nội bộ |
| [JWT](JWT/README.md) | Giả mạo token: không kiểm tra chữ ký, `alg: none`, khoá yếu, `kid`, `jku`, `jwk`, nhầm thuật toán |
| [Insecure Deserialization](Insecure-Deserialization/README.md) | PHP object injection, phar, Python pickle và YAML, Java, Node.js, Ruby, .NET |

**Sắp có (đợt 2):** Code Injection, XXE Injection, CRLF Injection, các kiểu tiêm khác (XPath, LDAP, SSI, CSV, XSLT), Prototype Pollution, Information Disclosure, Authentication, Access Control và IDOR, OAuth, API Testing, GraphQL, CSRF, CORS, Clickjacking, DOM-based, WebSockets, Open Redirect, CSS Injection và XS-Leaks, Business Logic, Race Condition, HTTP Request Smuggling, Web Cache Poisoning, Web Cache Deception, HTTP Host Header, mẹo riêng của PHP, mật mã trong Web, tấn công ứng dụng LLM, MCP server.

## Lời giải các lab PortSwigger

Thư mục `PayLoadsLabPortSwigger` (sắp có) sẽ gom payload của toàn bộ **278 lab trong 32 chủ đề** của Web Security Academy, đếm theo trang [All labs](https://portswigger.net/web-security/all-labs) vào tháng 12/2026. Mỗi lab có mức độ, ý tưởng khai thác, payload hoặc PoC dùng được ngay, và những bẫy hay gặp. Nội dung được viết lại bằng lời của repo, không chép lời giải gốc.

## Nguyên tắc của repo

- **Chỉ dùng cho CTF, lab luyện tập và hệ thống bạn được phép kiểm thử.** Mang payload đi thử trên hệ thống của người khác khi chưa được cho phép là vi phạm pháp luật.
- **Không có công cụ hay payload gây gián đoạn dịch vụ.** Repo cố ý không giới thiệu các công cụ quét tự động, dò thư mục, dò mật khẩu trực tuyến hay bắn hàng loạt payload, cũng không có payload kiểu làm treo, làm sập máy chủ. Mọi kỹ thuật đều làm bằng tay trong Burp hoặc bằng script nhỏ có giới hạn tốc độ. Nhiều giải CTF cấm hẳn những công cụ đó, và bắn bừa cũng chẳng giúp bạn hiểu bài hơn.
- **Ghi rõ đã chạy thử hay chưa.** Trang nào có payload đã chạy thử sẽ ghi môi trường thử ở đầu trang. Payload chưa thử được (ví dụ cần phần mềm thương mại) sẽ ghi rõ nguồn.

## Quy ước trong repo

| Ký hiệu | Ý nghĩa |
|---|---|
| `ATTACKER` | Tên miền hoặc địa chỉ bạn kiểm soát để nhận request (Burp Collaborator, webhook.site, máy chủ riêng) |
| `/flag` | Vị trí flag giả định. Trong bài thật, flag có thể nằm ở tệp, biến môi trường hay cơ sở dữ liệu |
| `id`, `cat /flag` | Lệnh thử nghiệm. Khi thi bạn thay bằng lệnh mình cần |
| `-- -` | Chú thích SQL kèm một dấu cách phía sau (MySQL bắt buộc có dấu cách sau `--`) |
| `%0a`, `%27`... | Ký tự đã mã hoá URL. Gửi trong URL hoặc body dạng form thì giữ nguyên, gửi trong JSON thì giải mã trước |

## Đóng góp

Bạn thấy payload sai, thiếu kỹ thuật hay muốn bổ sung, cứ mở issue hoặc pull request. Một vài quy ước nhỏ để repo đồng đều:

- Viết bằng tiếng Việt, giọng thân thiện, có giải thích vì sao payload chạy và dùng khi nào.
- Không dùng dấu gạch ngang dài trong câu. Muốn ngắt ý thì dùng dấu phẩy, dấu hai chấm, ngoặc đơn hoặc tách thành câu mới.
- Payload phải chạy thử được và ghi môi trường đã thử.
- Không thêm công cụ hay payload gây gián đoạn dịch vụ.

## Ghi nhận nguồn và giấy phép

- Repo phát hành theo giấy phép [MIT](LICENSE).
- Nhiều payload được tham khảo và chuyển thể từ [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) (giấy phép MIT). Chi tiết nguồn và giấy phép gốc nằm trong [GHI-NHAN-NGUON.md](GHI-NHAN-NGUON.md).
- Repo không liên kết và không được bảo trợ bởi PortSwigger hay tác giả PayloadsAllTheThings. Tên các sản phẩm thuộc về chủ sở hữu tương ứng.
