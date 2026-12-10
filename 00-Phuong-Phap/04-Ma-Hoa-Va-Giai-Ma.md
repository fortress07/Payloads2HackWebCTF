# Mã hoá và giải mã

Có hai lúc bạn phải đụng tới mã hoá trong CTF Web:

1. **Gặp một chuỗi lạ** (cookie, token, tham số ẩn) và cần biết nó là gì.
2. **Payload bị chặn**, và bạn muốn mã hoá nó để lọt qua bộ lọc.

Trường hợp thứ hai hay bị hiểu sai nhất. Nhiều người mã hoá payload theo đủ kiểu rồi cầu may. Mã hoá chỉ có tác dụng khi **có ai đó giải mã nó ở phía sau bộ lọc**. Trang này giúp bạn trả lời câu hỏi "ai giải mã, ở bước nào".

![Các lớp giải mã mà dữ liệu đi qua](hinh-anh/cac-lop-giai-ma.svg)

## Mục lục

- [Dữ liệu đi qua những lớp nào](#dữ-liệu-đi-qua-những-lớp-nào)
- [Khi nào mã hoá giúp vượt bộ lọc](#khi-nào-mã-hoá-giúp-vượt-bộ-lọc)
- [Các kiểu mã hoá hay gặp](#các-kiểu-mã-hoá-hay-gặp)
- [Unicode: chuẩn hoá và đổi hoa thường](#unicode-chuẩn-hoá-và-đổi-hoa-thường)
- [Nhận diện chuỗi lạ](#nhận-diện-chuỗi-lạ)
- [Công cụ](#công-cụ)
- [Câu lệnh Python dùng nhanh](#câu-lệnh-python-dùng-nhanh)

## Dữ liệu đi qua những lớp nào

Từ lúc bạn gõ payload đến lúc nó tới nơi thực thi, dữ liệu có thể bị giải mã nhiều lần:

1. **Máy chủ web hoặc framework** giải mã URL (`%27` thành `'`) cho query string và body dạng form.
2. **Framework** phân tích body: form, JSON (`'` thành `'`), XML (`&#x27;` thành `'`), multipart.
3. **Mã ứng dụng** có thể giải mã thêm: `urldecode()` lần nữa, giải base64, giải hex, chuẩn hoá Unicode.
4. **Nơi thực thi** có cú pháp riêng để giải mã: cơ sở dữ liệu hiểu `0x61646d696e` là `admin`, shell hiểu `$'\x41'` là `A`, trình duyệt giải HTML entity trong thuộc tính rồi mới chạy JavaScript.

Bộ lọc có thể đứng ở **bất kỳ** điểm nào giữa các lớp này. Nếu bộ lọc kiểm tra dữ liệu ở lớp 2, mà lớp 3 lại giải mã thêm một lần nữa, thì payload mã hoá thêm một lớp sẽ lọt qua.

## Khi nào mã hoá giúp vượt bộ lọc

Câu hỏi luôn là: **sau bộ lọc, còn ai giải mã nữa không?**

| Tình huống | Mã hoá nên thử | Vì sao chạy |
|---|---|---|
| Ứng dụng giải mã URL thêm một lần sau khi kiểm tra | Mã hoá URL hai lần: `%252e%252e%252f` | Lớp framework giải thành `%2e%2e%2f` (lọt bộ lọc), lớp ứng dụng giải thành `../` |
| Payload nằm trong body JSON, WAF đọc body thô | Escape Unicode của JSON: `'` thay `'` | WAF không thấy dấu nháy, bộ phân tích JSON giải ra dấu nháy thật |
| Payload nằm trong body XML | Entity: `&#x27;` thay `'`, `&#x3c;` thay `<` | Bộ phân tích XML giải entity trước khi ứng dụng dùng giá trị |
| Tham số là chuỗi base64 | Giải mã, sửa nội dung, mã hoá lại | Bộ lọc thường không giải base64 để kiểm tra |
| Payload rơi vào thuộc tính HTML có sự kiện (`onclick="..."`) | HTML entity: `&apos;` thay `'` | Trình duyệt giải entity trong thuộc tính **trước** khi chạy JavaScript |
| Payload rơi vào chuỗi JavaScript | Escape của JavaScript ít khi giúp thoát chuỗi (`\x27` vẫn nằm trong chuỗi) | Nhưng nếu ứng dụng ghép chuỗi vào `eval`, escape sẽ được giải ở lần chạy thứ hai |
| Ứng dụng chuẩn hoá Unicode (NFKC) sau khi kiểm tra | Ký tự toàn chiều rộng: `＜` thay `<` | Bộ lọc không thấy `<`, chuẩn hoá xong mới thành `<` |
| Payload đi vào SQL | Hex `0x...`, `CHAR()`, `CHR()` | Bộ lọc chặn chuỗi `admin`, cơ sở dữ liệu tự giải hex thành `admin` |
| Payload đi vào shell | `$'\x2f'`, `$(printf '\57')`, `base64 -d` | Bộ lọc chặn ký tự thô, shell tự giải mã lúc chạy |

Ngược lại, nếu **không có** bước giải mã nào sau bộ lọc, mã hoá chỉ làm payload thành chuỗi vô nghĩa. Ví dụ gửi `%2527` vào một ứng dụng chỉ giải mã URL một lần thì nó nhận được `%27`, một chuỗi ba ký tự, không phải dấu nháy.

## Các kiểu mã hoá hay gặp

### Mã hoá URL (percent-encoding)

- `'` là `%27`, `"` là `%22`, dấu cách là `%20` (hoặc `+` trong query string và body dạng form), xuống dòng là `%0a`, `#` là `%23`, `&` là `%26`, `+` là `%2b`.
- **Bẫy hay gặp**: chuỗi base64 có dấu `+`. Đưa thẳng vào URL thì `+` biến thành dấu cách. Hãy mã hoá thành `%2b`.
- **Bẫy thứ hai**: `#` trong URL là phần fragment, trình duyệt không gửi lên server. Muốn gửi `#` (comment của MySQL) thì phải viết `%23`.
- Mã hoá hai lần: `%` là `%25`, nên `%27` mã hoá thêm lần nữa thành `%2527`.

### HTML entity

- Dạng có tên: `&lt;` `&gt;` `&quot;` `&apos;` `&amp;`.
- Dạng số thập phân `&#39;` và thập lục phân `&#x27;`. Có thể thêm số 0 ở đầu (`&#0000039;`), và nhiều khi bỏ được dấu chấm phẩy cuối (`&#39`).
- Trình duyệt giải entity trong **nội dung văn bản và giá trị thuộc tính**, nhưng **không** giải bên trong thẻ `<script>` hay `<style>`.

### Escape trong JavaScript

- `\x27`, `'`, `\u{27}`, bát phân `\47` (ngoài strict mode).
- Escape Unicode dùng được cả trong tên biến, tên hàm: `alert(1)` chạy như `alert(1)`. Escape `\x` thì không dùng được trong tên.

### JSON

- `'` là `'`, `<` là `<`, `\/` là `/`.
- Rất hữu ích khi WAF chặn ký tự trong body JSON mà không phân tích JSON.

### XML

- Entity giống HTML: `&#x27;`, `&#39;`, `&lt;`.
- Vùng `<![CDATA[ ... ]]>` giữ nguyên nội dung bên trong, không cần escape.

### Base64 và base64url

- Bảng chữ cái chuẩn dùng `+` và `/`, đệm bằng `=`. Bản base64url (dùng trong JWT) thay bằng `-` và `_`, thường bỏ dấu `=`.
- Độ dài chuỗi base64 có đệm luôn chia hết cho 4.

### Hex

- `61646d696e` là `admin`. Trong MySQL viết `0x61646d696e` hoặc `X'61646d696e'`.

## Unicode: chuẩn hoá và đổi hoa thường

Nhiều ứng dụng Python, Java, .NET chuẩn hoá chuỗi (NFKC) hoặc đổi hoa thường **sau** khi kiểm tra. Một số ký tự Unicode sẽ "biến hình" thành ký tự ASCII:

| Ký tự | Mã | Sau chuẩn hoá hoặc đổi hoa thường |
|---|---|---|
| `＜` `＞` | U+FF1C, U+FF1E | `<` `>` (NFKC) |
| `＇` | U+FF07 | `'` (NFKC) |
| `ｓｅｌｅｃｔ` | Chữ toàn chiều rộng | `select` (NFKC) |
| `ı` (i không chấm) | U+0131 | Viết hoa thành `I` |
| `ſ` (s dài) | U+017F | Viết hoa thành `S` |
| `K` (ký hiệu Kelvin) | U+212A | Viết thường thành `k` |
| `ß` | U+00DF | Viết hoa thành `SS` (Python) |

Ví dụ thực tế: ứng dụng chặn tên đăng ký `admin`, nhưng so sánh bằng `name.upper() == "ADMIN"` ở chỗ khác. Đăng ký `admın` (chữ ı không chấm) sẽ lọt bộ lọc, rồi được coi là `ADMIN` khi so sánh.

Cơ sở dữ liệu cũng có trò tương tự: bảng mã so sánh (collation) của MySQL/MariaDB thường **không phân biệt hoa thường**, và các collation kiểu `PAD SPACE` bỏ qua dấu cách cuối chuỗi. Khi đó `admin`, `ADMIN` và `admin   ` có thể được coi là một.

## Nhận diện chuỗi lạ

Gặp một chuỗi lạ trong cookie hay tham số, nhìn phần đầu là đoán được khá nhiều:

| Chuỗi bắt đầu bằng | Thường là | Làm gì tiếp |
|---|---|---|
| `eyJ` | JSON đã mã hoá base64 (`{"`) | Giải base64. Nếu có 3 phần cách nhau bởi dấu chấm thì là JWT, xem [JWT](../JWT/README.md) |
| `eyJhbGciOi`, `eyJ0eXAiOi` | Phần header của JWT | Xem [JWT](../JWT/README.md) |
| `eyJpdiI6` | Cookie mã hoá của Laravel (`{"iv":...}`) | Cần `APP_KEY` mới giải và ký lại được |
| `.eJy` hoặc `eyJ...` kèm 2 dấu chấm | Cookie phiên của Flask (dấu chấm đầu nghĩa là đã nén zlib) | Giải mã xem nội dung, bẻ khoá bí mật offline nếu khoá yếu |
| `s%3A` (`s:`) | Cookie có ký của Express | Phần sau dấu chấm cuối là chữ ký |
| `rO0AB` (hex `aced0005`) | Đối tượng Java đã tuần tự hoá | Xem [Insecure Deserialization với Java](../Insecure-Deserialization/Java.md) |
| `gASV`, `gAWV`, `gAN`, `gAJ` | Python pickle (giao thức 4, 5, 3, 2) | Rất nguy hiểm nếu server gọi `pickle.loads`, xem [Insecure Deserialization với Python](../Insecure-Deserialization/Python.md) |
| `Tzo` (`O:`), `YTo` (`a:`), `czo` (`s:`) | PHP `serialize()` | Thử sửa thuộc tính, xem [Insecure Deserialization với PHP](../Insecure-Deserialization/PHP.md) |
| `BAh` (hex `0408`) | Ruby Marshal | Xem [Marshal của Ruby](../Insecure-Deserialization/Ruby-va-DotNET.md#marshal) |
| `AAEAAAD/////` | .NET BinaryFormatter | Xem [BinaryFormatter](../Insecure-Deserialization/Ruby-va-DotNET.md#binaryformatter) |
| `/wE` | ASP.NET ViewState | Cần khoá máy (machineKey) để giả mạo, xem [ViewState](../Insecure-Deserialization/Ruby-va-DotNET.md#viewstate) |
| `H4sI` | Dữ liệu nén gzip | Giải base64 rồi giải nén |
| `eJ` | Dữ liệu nén zlib | Giải base64 rồi giải nén |
| `iVBORw0KGgo`, `JVBERi`, `UEsDB` | Ảnh PNG, tệp PDF, tệp ZIP | Giải base64 rồi lưu thành tệp |
| 32, 40 hoặc 64 ký tự hex | Băm MD5, SHA-1, SHA-256 | Tra bảng băm có sẵn, hoặc bẻ offline |
| `$2y$`, `$2b$` | Băm bcrypt | Bẻ offline rất chậm, thường không phải hướng đi |
| 24 ký tự hex | ObjectId của MongoDB | 8 ký tự đầu là thời điểm tạo, các ID tạo gần nhau đoán được |
| UUID có số `1` ở đầu nhóm thứ ba | UUID phiên bản 1 | Sinh theo thời gian, có thể đoán được |

## Công cụ

- **CyberChef**: thao tác "Magic" tự đoán kiểu mã hoá. Ghép nhiều thao tác thành một "công thức" (recipe) để giải nhiều lớp. Có bản offline chạy được không cần mạng.
- **Burp Decoder**: giải và mã hoá nhiều kiểu, có chức năng "Smart decode".
- **Burp Inspector**: bôi đen một đoạn trong request là thấy ngay giá trị đã giải mã. Sửa trong Inspector thì Burp tự mã hoá lại cho đúng.
- **Hackvertor** (extension của Burp): bôi đen đoạn payload, chọn kiểu mã hoá trong menu Hackvertor. Đoạn đó được bọc trong một thẻ và chỉ được mã hoá lúc gửi request, nên bạn vẫn đọc được payload gốc trong Repeater. Rất tiện khi cần thử nhiều lớp mã hoá chồng nhau.

## Câu lệnh Python dùng nhanh

```python
import base64, urllib.parse, binascii, zlib, json

base64.b64decode("ZmxhZw==")                      # b'flag'
base64.urlsafe_b64decode("eyJ1c2VyIjoiYSJ9" + "==")  # thêm đệm nếu thiếu
urllib.parse.unquote("%2527")                     # '%27'  (giải một lần)
urllib.parse.quote("../etc/passwd", safe="")      # mã hoá cả dấu /
binascii.unhexlify("61646d696e")                  # b'admin'
"admin".encode().hex()                            # '61646d696e'
zlib.decompress(base64.urlsafe_b64decode(phan_sau_dau_cham + "=="))  # cookie Flask có nén
```

Với dòng lệnh Linux:

```bash
echo 'ZmxhZw==' | base64 -d
echo -n 'admin' | xxd -p
printf '%s' '61646d696e' | xxd -r -p
python3 -c "import urllib.parse,sys;print(urllib.parse.unquote(sys.argv[1]))" '%2e%2e%2f'
```
