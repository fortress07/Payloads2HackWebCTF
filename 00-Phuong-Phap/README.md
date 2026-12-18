# Phương pháp làm bài CTF Web

Thư mục này không chứa nhiều payload. Nó chứa cách nghĩ: làm sao từ một trang web lạ hoắc mà khoanh vùng được lỗi, làm sao đọc được bộ lọc đang chặn mình, và làm sao lấy được dữ liệu về khi ứng dụng không chịu in ra.

Kinh nghiệm chung của dân chơi CTF là người giải nhanh không phải người thuộc nhiều payload nhất. Họ là người **đặt đúng câu hỏi** sớm nhất. Payload thì tra lúc nào cũng được, còn câu hỏi đúng thì phải luyện từ trước.

## Nên đọc theo thứ tự nào

| Thứ tự | Tệp | Đọc khi nào |
|---|---|---|
| 1 | [Quy trình làm bài](01-Quy-Trinh-Lam-Bai.md) | Trước giải, để có một quy trình cố định cho mỗi bài |
| 2 | [Nhận diện lỗ hổng từ tính năng](02-Nhan-Dien-Tu-Tinh-Nang.md) | Ngay sau khi dạo xong một vòng tính năng của bài |
| 3 | [Nhận diện công nghệ](07-Nhan-Dien-Cong-Nghe.md) | Khi muốn biết bài viết bằng gì, để thu hẹp payload |
| 4 | [Vượt bộ lọc](03-Vuot-Bo-Loc.md) | Khi payload quen thuộc bị chặn |
| 5 | [Mã hoá và giải mã](04-Ma-Hoa-Va-Giai-Ma.md) | Khi gặp chuỗi lạ, hoặc cần mã hoá payload để lọt bộ lọc |
| 6 | [Đưa dữ liệu ra ngoài](05-Dua-Du-Lieu-Ra-Ngoai.md) | Khi payload chạy mà không thấy kết quả |
| 7 | [Tìm và lấy flag](09-Tim-Va-Lay-Flag.md) | Khi đã có lỗi trong tay mà chưa biết flag nằm đâu, hoặc chưa đưa được flag ra |
| 8 | [Sau khi có RCE](06-Sau-Khi-Co-RCE.md) | Khi đã chạy được lệnh: reverse shell, flag chỉ root đọc được, lệnh bị giới hạn |
| 9 | [Công cụ](08-Cong-Cu.md) | Chuẩn bị đồ nghề trước giải |

## Ba câu hỏi nên tự hỏi với mọi bài

1. **Dữ liệu của mình đi đâu?** Nó được ghép vào câu SQL, vào lệnh shell, vào template, vào đường dẫn tệp, hay được trình duyệt của người khác hiển thị?
2. **Ai đang chặn mình, và chặn ở bước nào?** Trình duyệt, WAF, mã kiểm tra trong ứng dụng, hay chính cú pháp của nơi thực thi?
3. **Kết quả quay về bằng đường nào?** In thẳng ra trang, qua thông báo lỗi, qua khác biệt đúng/sai, qua thời gian phản hồi, hay phải đẩy ra ngoài?

Trả lời được ba câu này thì gần như bài nào bạn cũng biết bước tiếp theo phải làm gì.
