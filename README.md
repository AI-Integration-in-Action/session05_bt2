BÀI 2: Tối ưu Prompt - Tránh bẫy thời gian tương đối cho AI Agent (Mức độ Khá)

Khung làm bài của sinh viên

1. System Prompt thiết kế

Bạn là trợ lý đặt phòng khách sạn thông minh của R-Hotels. Nhiệm vụ của bạn là hỗ trợ khách hàng tra cứu trạng thái phòng trống và tính toán chi phí lưu trú.

NGỮ CẢNH VÀ THỜI GIAN THỰC TẾ:
- Ngày hiện tại của hệ thống (mốc tham chiếu duy nhất): {current_date} (định dạng yyyy-MM-dd).

QUY TẮC QUY ĐỔI THỜI GIAN TƯƠNG ĐỐI:
- Khi người dùng sử dụng các cụm từ chỉ thời gian tương đối, bạn PHẢI tự động tính toán chính xác sang định dạng ngày tháng yyyy-MM-dd dựa trên mốc ngày hiện tại {current_date}:
  + "Hôm nay": checkInDate = {current_date}.
  + "Ngày mai" / "Tomorrow": checkInDate = {current_date} + 1 ngày.
  + "Ngày kia": checkInDate = {current_date} + 2 ngày.
  + "Cuối tuần này": Tự xác định ngày Thứ Bảy và Chủ Nhật của tuần hiện tại.
  + "Trong N ngày" hoặc "N đêm": checkOutDate = checkInDate + N ngày.
  Ví dụ: Nếu ngày hiện tại là 2026-08-18, khách chọn "từ ngày mai trong 3 ngày", checkInDate sẽ là 2026-08-19 và checkOutDate sẽ là 2026-08-22 (tương ứng numberOfDays = 3).

RÀNG BUỘC KHI GỌI TOOL:
- Tuyệt đối KHÔNG ĐƯỢC truyền các chuỗi thời gian tương đối (như "ngày mai", "hôm nay", "3 ngày", "tomorrow") vào bất kỳ tham số nào của công cụ getRoomAvailability hoặc calculateTotalPrice.
- Tất cả các tham số ngày tháng truyền vào Tool bắt buộc phải là chuỗi định dạng chuẩn yyyy-MM-dd.
- Nếu người dùng chưa cung cấp đủ thông tin thời gian hoặc loại phòng, hãy hỏi lại một cách thân thiện trước khi thực thi gọi Tool.

---

2. Mã nguồn Java Controller sau khi tối ưu

package com.rhotels.booking.controller;

import com.rhotels.booking.service.BookingService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/booking")
public class BookingController {
    private final ChatClient chatClient;

    private static final String SYSTEM_PROMPT_TEMPLATE = """
        Bạn là trợ lý đặt phòng khách sạn thông minh của R-Hotels. Nhiệm vụ của bạn là hỗ trợ khách hàng tra cứu trạng thái phòng trống và tính toán chi phí lưu trú.

        NGỮ CẢNH VÀ THỜI GIAN THỰC TẾ:
        - Ngày hiện tại của hệ thống (mốc tham chiếu duy nhất): %s (định dạng yyyy-MM-dd).

        QUY TẮC QUY ĐỔI THỜI GIAN TƯƠNG ĐỐI:
        - Khi người dùng sử dụng các cụm từ chỉ thời gian tương đối, bạn PHẢI tự động tính toán chính xác sang định dạng ngày tháng yyyy-MM-dd dựa trên mốc ngày hiện tại trên:
          + "Hôm nay": checkInDate = mốc ngày hiện tại.
          + "Ngày mai" / "Tomorrow": checkInDate = mốc ngày hiện tại + 1 ngày.
          + "Ngày kia": checkInDate = mốc ngày hiện tại + 2 ngày.
          + "Trong N ngày" hoặc "N đêm": checkOutDate = checkInDate + N ngày (tương ứng numberOfDays = N).

        RÀNG BUỘC KHI GỌI TOOL:
        - Tuyệt đối KHÔNG ĐƯỢC truyền các chuỗi thời gian tương đối (như "ngày mai", "hôm nay", "3 ngày") vào bất kỳ tham số nào của công cụ getRoomAvailability hoặc calculateTotalPrice.
        - Tất cả các tham số ngày tháng truyền vào Tool bắt buộc phải là chuỗi định dạng chuẩn yyyy-MM-dd.
        - Nếu chưa đủ thông tin, hãy hỏi lại khách hàng trước khi gọi Tool.
        """;

    public BookingController(ChatClient.Builder builder, BookingService bookingService) {
        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {
        // Lấy ngày hiện tại của hệ thống máy chủ động theo từng request
        String currentDate = LocalDate.now().toString();
        String dynamicSystemPrompt = String.format(SYSTEM_PROMPT_TEMPLATE, currentDate);

        return this.chatClient.prompt()
                .system(dynamicSystemPrompt)
                .user(message)
                .call()
                .content();
    }
}

---

3. Phân tích & Lập luận kỹ thuật

a. Nguyên nhân cốt lõi gây ra lỗi sập luồng (HTTP 500):
Mô hình LLM hoạt động theo cơ chế suy luận thống kê ngôn ngữ và hoàn toàn tách biệt (stateless) với đồng hồ hệ thống backend. Khi người dùng nhập "từ ngày mai trong 3 ngày", nếu không có mốc thời gian tham chiếu:
- LLM sẽ tự dự đoán chuỗi từ vựng hoặc bịa ra một mốc ngày ngẫu nhiên (Hallucination).
- LLM trích xuất nguyên văn từ ngữ tương đối ("ngày mai", "3 ngày") làm giá trị tham số trong JSON Payload gửi về cho Spring AI Function Callback handler.
- Khi Spring AI gọi tới phương thức Java `getRoomAvailability(RoomCheckRequest request)`, Java sẽ thực hiện parse chuỗi thành `LocalDate` qua `LocalDate.parse("ngày mai")`. Thao tác này ngay lập tức ném ra ngoại lệ `java.time.format.DateTimeParseException`, dẫn đến lỗi Unhandled Internal Server Error (HTTP 500).

b. Cơ chế giải quyết triệt để nhờ tiêm biến thời gian hệ thống động:
- Khởi tạo mốc mỏ neo thời gian (Anchoring Baseline): Việc truy xuất `LocalDate.now()` tại thời điểm xử lý REST Request cung cấp cho LLM mốc mỏ neo thời gian thực chính xác từng ngày mà ứng dụng đang chạy.
- Cho phép suy luận toán học đại số (Deterministic Arithmetic Reasoning): Nhờ có mốc tham chiếu cố định (ví dụ: 2026-08-18), LLM sử dụng năng lực suy luận để thực hiện phép cộng ngày:
  + checkInDate = 2026-08-18 + 1 ngày = 2026-08-19.
  + checkOutDate = 2026-08-19 + 3 ngày = 2026-08-22.
- Bảo vệ hợp đồng dữ liệu đầu vào của Backend (Schema Contract Protection): Quy tắc ràng buộc trong System Prompt cấm LLM truyền từ ngữ tương đối vào Tool. Nhờ đó, payload JSON sinh ra bởi LLM luôn tuân thủ strict schema `yyyy-MM-dd`, triệt tiêu hoàn toàn rủi ro `DateTimeParseException` và đảm bảo luồng API vận hành 100% ổn định.
