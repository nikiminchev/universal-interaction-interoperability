[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Nguyên tắc kiến trúc

**Đây là bản dịch máy có sự hỗ trợ của AI, chưa được thẩm định độc lập về ngôn ngữ và kỹ thuật.** Chúng tôi hoan nghênh các bản dịch chất lượng do con người thực hiện và các đề xuất sửa lỗi gửi qua pull request. Nếu có khác biệt, hãy lấy [bản gốc tiếng Anh](../../PRINCIPLES.md) làm chuẩn. Bản dịch này không làm thay đổi đặc tả.

1. Tính phổ quát là mặc định, không chỉ giới hạn ở những trường hợp được quy định rõ từ trước.
2. Không phụ thuộc vào hệ điều hành, môi trường máy tính để bàn (desktop environment), trình quản lý cửa sổ, phương thức nhập liệu, thiết bị hay giao thức truyền thông.
3. Không phụ thuộc vào vị trí. Tương tác có thể diễn ra tại chỗ, từ xa, trong môi trường ảo hóa, theo hình thức phân tán hoặc lồng trong một tương tác khác.
4. Mặc định hỗ trợ khả năng tiếp cận và điều chỉnh tỷ lệ hiển thị mà không giả định người dùng có những khả năng nhất định về giác quan hoặc thể chất.
5. Bất cứ khi nào kỹ thuật cho phép, người dùng được quyền kiểm soát cách giải quyết xung đột liên quan đến phím tắt và thao tác nhập liệu, đồng thời có thể hoàn tác những thay đổi đó.
6. Giữ nguyên nội dung người dùng định nhập. Khi có điểm chưa rõ, hãy hỏi lại thay vì âm thầm bỏ qua ý định của người dùng.
7. Theo mặc định, hệ thống phải chịu được cả các lỗi riêng lẻ lẫn các lỗi ảnh hưởng qua lại với nhau.
8. Các biện pháp bảo mật phải dễ tiếp cận với mọi người. Việc bảo đảm khả năng tiếp cận không được đòi hỏi phải giảm mức bảo mật. Việc bảo đảm an toàn cũng không được đòi hỏi phải hy sinh khả năng tiếp cận.
9. Theo mặc định, thiết bị xác thực độc lập với thiết bị đích. Ưu tiên sử dụng bằng chứng mật mã thay vì truyền thông tin bí mật có thể tái sử dụng.
10. Con người và nhiều loại hệ thống AI, bao gồm cả AI vận hành theo một bộ nguyên tắc hiến định (Constitutional AI) và các hệ thống AI khác, tiến hành kiểm thử liên tục và độc lập để phát hiện lỗ hổng. Ghi lại các trường hợp thất bại, biện pháp giảm thiểu rủi ro và kết quả đánh giá lại định kỳ. Chúng tôi không khẳng định việc kiểm thử đã bao quát mọi khả năng.

11. Các thành phần tương tác độc lập được cách ly với nhau theo mặc định, không cần có quy định riêng cho từng trường hợp. Khi được cho phép một cách rõ ràng, vẫn có thể chủ động kích hoạt nhiều thành phần cùng lúc.

## Tiêu chí chung về sự tuân thủ

Hệ thống từng giấu người dùng những tri thức mà nó có sẽ không được công nhận là hỗ trợ tiêu chuẩn này.

Bản gốc tiếng Anh

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Nguyên tắc hài hòa động

Lấy cảm hứng từ âm và dương, nguyên tắc này cho rằng các nguyên tắc đối lập nhưng cần đến nhau không nên mặc nhiên loại trừ nhau. Cần điều hòa chúng theo sự thay đổi của hoàn cảnh. Hài hòa không hàm ý hai bên phải ngang bằng hay buộc phải thỏa hiệp. Khi có thể, hãy tìm cách cải thiện cả hai mặt cùng lúc. Không được viện cớ hài hòa để biện minh cho việc tùy tiện xâm phạm các quyền hoặc vi phạm các bảo đảm về an ninh.

## Đoạn 23 — Hãy dự liệu cả những điều bất ngờ!

Không có kiến trúc hay khuôn khổ kiểm thử nào có thể lường trước mọi tình huống hoặc lỗ hổng trong tương lai. Hãy cởi mở với các cơ chế mới, tiếp thu ý kiến phản biện độc lập, sẵn sàng sửa đổi và chuẩn bị ứng phó với những thất bại ngoài dự kiến.

Các nguyên tắc này là những cam kết trong nghiên cứu và không đặt thêm hạn chế nào về giấy phép.
