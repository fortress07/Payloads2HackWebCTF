# Công cụ

Bộ đồ nghề cho CTF Web không cần nhiều. Một Burp Suite dùng thạo, một trình duyệt, vài dòng Python là giải được phần lớn các bài. Trang này chỉ giới thiệu những công cụ **làm việc chính xác, có kiểm soát**, không bắn hàng loạt request vào hệ thống của ban tổ chức.

## Mục lục

- [Burp Suite](#burp-suite)
- [Trình duyệt](#trình-duyệt)
- [curl và Python](#curl-và-python)
- [Nhận request từ máy đích](#nhận-request-từ-máy-đích)
- [Công cụ chạy offline](#công-cụ-chạy-offline)
- [Vì sao repo không giới thiệu công cụ quét tự động](#vì-sao-repo-không-giới-thiệu-công-cụ-quét-tự-động)

## Burp Suite

Bản **Community** miễn phí là đủ cho CTF. Bản Pro có thêm Burp Collaborator (nhận request DNS, HTTP từ máy đích) và không giới hạn tốc độ Intruder.

| Thành phần | Dùng để | Mẹo |
|---|---|---|
| Proxy, HTTP history | Ghi lại mọi request khi bạn dùng ứng dụng | Để Intercept ở chế độ tắt, chỉ xem lịch sử. Lọc theo loại nội dung cho gọn |
| Repeater | Sửa và gửi lại từng request, công cụ dùng nhiều nhất | `Ctrl+R` để gửi request sang Repeater. Bật hiện ký tự ẩn (nút `\n`) để thấy `\r\n` |
| Repeater, gửi nhóm song song | Gửi nhiều tab cùng lúc trong một gói tin, dùng cho race condition | Gom các tab vào một nhóm, chọn chế độ gửi song song. Chỉ cần vài chục request |
| Repeater, tắt "Update Content-Length" | Tự kiểm soát header `Content-Length`, dùng cho request smuggling | Nằm trong menu cài đặt của Repeater |
| Decoder | Mã hoá và giải mã nhiều kiểu | Có chức năng "Smart decode" |
| Comparer | So sánh hai phản hồi theo từng chữ hoặc từng byte | Rất có ích khi dò blind injection |
| Inspector | Xem nhanh giá trị đã giải mã, sửa tham số mà Burp tự mã hoá lại | Bôi đen một đoạn bất kỳ trong request |
| Intruder | Thử một danh sách giá trị cho một vị trí | Chỉ dùng **danh sách nhỏ, có chủ đích** (vài chục dòng). Đặt số request đồng thời là 1 và thêm độ trễ |
| Logger | Xem mọi request, kể cả request do extension sinh ra | |

**Extension nên cài** (từ BApp Store, trong tab Extensions):

- **Hackvertor**: mã hoá nhiều lớp ngay trong request, xem [Mã hoá và giải mã](04-Ma-Hoa-Va-Giai-Ma.md).
- **JWT Editor**: giải mã, sửa, ký lại JWT, tạo khoá, thử các tấn công `alg: none`, `jwk`, nhầm thuật toán.
- **InQL**: đọc schema GraphQL và sinh sẵn các truy vấn.
- **Content Type Converter**: đổi body JSON sang XML và ngược lại, tiện khi thử XXE.

## Trình duyệt

**DevTools** (`F12`) là công cụ bị đánh giá thấp nhất:

| Tab | Dùng để |
|---|---|
| Elements | Xem DOM thật sau khi JavaScript chạy (khác với `Ctrl+U` chỉ là HTML gốc từ server) |
| Console | Chạy thử JavaScript, kiểm tra payload XSS, gọi API của trang |
| Network | Xem request, bấm chuột phải chọn "Copy as fetch" hoặc "Copy as cURL" |
| Sources | Đọc JavaScript, nút `{}` để định dạng lại mã đã nén, `Ctrl+Shift+F` để tìm trong mọi tệp, đặt breakpoint |
| Application | Xem và sửa cookie, `localStorage`, `sessionStorage`, service worker |

**DOM Invader** có sẵn trong trình duyệt của Burp: giúp tìm XSS dựa trên DOM và prototype pollution phía client bằng cách theo dõi dữ liệu chảy vào các hàm nguy hiểm.

## curl và Python

**curl** với vài tuỳ chọn hay dùng:

```bash
curl -i URL                              # in cả header phản hồi
curl -x http://127.0.0.1:8080 -k URL     # đi qua Burp để xem lại trong HTTP history
curl --path-as-is "URL/../../etc/passwd" # giữ nguyên ../ (mặc định curl tự rút gọn đường dẫn)
curl -g 'URL/?a[]=1&b[$ne]=x'            # tắt xử lý [] {} của curl; dùng nháy đơn để bash không hiểu $ne là biến
curl -H 'Content-Type: application/json' -d '{"a":1}' URL
curl -b 'session=abc' URL                # gửi kèm cookie
curl --data-urlencode 'q=a b&c' URL      # tự mã hoá URL cho giá trị
```

Lưu ý `--path-as-is`: không có nó, curl tự biến `/a/../etc/passwd` thành `/etc/passwd` trước khi gửi, và bạn sẽ tưởng bài không có lỗi path traversal.

**Python** với thư viện `requests` là đủ để viết mọi script khai thác:

```python
import time
import requests

s = requests.Session()                          # tự giữ cookie giữa các request
# s.proxies = {"http": "http://127.0.0.1:8080", "https": "http://127.0.0.1:8080"}
# s.verify = False                               # khi đi qua Burp với HTTPS

r = s.post("http://target/login", data={"username": "toi", "password": "123"})
r = s.get("http://target/profile", params={"id": "1"})
print(r.status_code, len(r.text))
time.sleep(0.2)                                 # luôn giữ nhịp khi gửi trong vòng lặp
```

Script dò dữ liệu kiểu blind bằng tìm kiếm nhị phân có sẵn trong [Đưa dữ liệu ra ngoài](05-Dua-Du-Lieu-Ra-Ngoai.md#script-dò-dữ-liệu-bằng-tìm-kiếm-nhị-phân).

## Nhận request từ máy đích

Cần cho XSS, SSRF, blind injection, XXE:

| Công cụ | Ghi chú |
|---|---|
| Burp Collaborator | Có sẵn trong Burp Pro, nhận DNS, HTTP, SMTP |
| interactsh | Mã nguồn mở, có máy chủ công khai miễn phí, nhận được DNS và HTTP |
| webhook.site, RequestBin | Mở trang web là có địa chỉ nhận HTTP, xem request ngay trên trình duyệt |
| Script nhận tự viết | Chạy trên máy có IP công khai, xem [script mẫu](05-Dua-Du-Lieu-Ra-Ngoai.md#script-nhận-request-đơn-giản) |
| Đường hầm (cloudflared, ngrok) | Có địa chỉ công khai tạm thời cho dịch vụ chạy trên máy bạn |

## Công cụ chạy offline

Những công cụ này chạy trên máy của bạn, **không gửi request tới bài**:

| Công cụ | Dùng để |
|---|---|
| CyberChef (bản offline) | Giải mã, mã hoá, nén, băm, mọi thứ liên quan tới biến đổi dữ liệu |
| hashcat, John the Ripper | Bẻ băm mật khẩu, bẻ khoá bí mật của JWT HS256 (`hashcat -m 16500`) |
| flask-unsign | Giải mã cookie Flask, bẻ khoá `SECRET_KEY` bằng danh sách từ, ký cookie mới |
| jwt_tool | Sửa nội dung và ký lại JWT (dùng chế độ sửa token bằng tay) |
| ysoserial, ysoserial.net, phpggc | Sinh payload deserialization cho Java, .NET, PHP |
| php_filter_chain_generator | Sinh chuỗi filter PHP để chạy mã qua LFI |
| git-dumper | Tải về thư mục `.git` bị lộ của một website (chỉ tải những tệp vốn có trong repo đó) |
| rockyou.txt | Danh sách mật khẩu phổ biến để bẻ khoá offline |

## Vì sao repo không giới thiệu công cụ quét tự động

Bạn sẽ không thấy trong repo này các công cụ quét lỗ hổng tự động, dò thư mục bằng danh sách khổng lồ, dò mật khẩu trực tuyến hay bắn payload hàng loạt. Lý do:

- **Luật giải**: rất nhiều giải CTF cấm thẳng các công cụ này. Vi phạm có thể bị chặn IP hoặc bị loại.
- **Ảnh hưởng người khác**: máy chủ bài thường dùng chung. Hàng nghìn request mỗi giây làm bài chậm hoặc sập với mọi người.
- **Không giúp bạn giỏi lên**: payload "trúng" ngẫu nhiên không dạy bạn vì sao nó trúng. Lần sau gặp bộ lọc khác, bạn lại bế tắc.
- **Thực ra không cần**: bài CTF được thiết kế để giải bằng tư duy. Vài chục request có chủ đích bằng Burp Repeater thường là đủ.
