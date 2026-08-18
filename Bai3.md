# BÀI 3: Lập trình phòng thủ chống ảo tưởng tham số

## 1. Phân tích lỗi và điểm yếu

Đoạn code ban đầu có một số rủi ro:

* Tham số là các `String` riêng lẻ nên dễ bị LLM truyền thiếu hoặc sai dữ liệu.
* `LocalDate.parse()` có thể gây `DateTimeParseException` nếu ngày sai định dạng.
* Tham số `null` có thể gây lỗi khi xử lý.
* Không kiểm tra `roomType` trước khi sử dụng.
* Ném `Exception` trực tiếp có thể làm gián đoạn quá trình gọi Tool và trả về HTTP 500.
* Kết quả trả về chỉ là `String`, không cung cấp thông tin rõ ràng cho AI xử lý lỗi.

## 2. Giải pháp Validate phòng thủ

Sử dụng `RoomCheckRequest` để đóng gói dữ liệu đầu vào và `RoomCheckResponse` để đóng gói kết quả.

Các bước kiểm tra:

1. Kiểm tra các tham số có `null` hoặc rỗng hay không.
2. Kiểm tra ngày có đúng định dạng `yyyy-MM-dd` bằng Regex.
3. Sau khi hợp lệ mới thực hiện `LocalDate.parse()`.
4. Kiểm tra `checkIn` phải trước `checkOut`.
5. Nếu dữ liệu sai thì trả về `isSuccess = false` và thông báo lỗi.
6. Không ném Exception ra ngoài để tránh làm crash luồng xử lý.

## 3. Mã nguồn Java sau khi refactor

```java
public record RoomCheckRequest(
        String checkIn,
        String checkOut,
        String roomType
) {}

public record RoomCheckResponse(
        boolean isSuccess,
        boolean isAvailable,
        double pricePerNight,
        String message
) {}
```

```java
@Service
public class BookingService {

    @Tool(description = "Kiểm tra phòng trống dựa trên ngày nhận phòng, ngày trả phòng và loại phòng.")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {

        // 1. Kiểm tra null
        if (request == null) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Thiếu thông tin đặt phòng."
            );
        }

        if (request.checkIn() == null || request.checkIn().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Thiếu ngày nhận phòng."
            );
        }

        if (request.checkOut() == null || request.checkOut().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Thiếu ngày trả phòng."
            );
        }

        if (request.roomType() == null || request.roomType().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Thiếu loại phòng."
            );
        }

        // 2. Kiểm tra định dạng ngày
        String dateRegex = "\\d{4}-\\d{2}-\\d{2}";

        if (!request.checkIn().matches(dateRegex)
                || !request.checkOut().matches(dateRegex)) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Ngày phải có định dạng yyyy-MM-dd."
            );
        }

        // 3. Parse ngày an toàn
        LocalDate start;
        LocalDate end;

        try {
            start = LocalDate.parse(request.checkIn());
            end = LocalDate.parse(request.checkOut());
        } catch (DateTimeParseException e) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Ngày không hợp lệ. Vui lòng kiểm tra lại."
            );
        }

        // 4. Kiểm tra logic ngày
        if (!start.isBefore(end)) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Ngày nhận phòng phải trước ngày trả phòng."
            );
        }

        // 5. Kiểm tra phòng
        boolean isAvailable =
                "Deluxe".equalsIgnoreCase(request.roomType());

        double price = isAvailable ? 1500000 : 0;

        return new RoomCheckResponse(
                true,
                isAvailable,
                price,
                isAvailable
                        ? "Còn phòng trống."
                        : "Hết phòng."
        );
    }
}
```

## Kết luận

Giải pháp mới áp dụng **Defensive Programming**: kiểm tra dữ liệu trước khi xử lý, không tin tuyệt đối vào tham số do LLM gửi và không để Exception làm crash hệ thống.

Khi dữ liệu sai, Tool trả về `RoomCheckResponse` với `isSuccess = false` và thông báo cụ thể. AI có thể đọc thông báo này và yêu cầu khách hàng bổ sung hoặc sửa lại thông tin thay vì làm gián đoạn cuộc hội thoại.
