# Bài 2: Tối ưu Prompt với Multiple Options, Trade-offs và What-if

## 1. Nhận xét Prompt thô

Prompt "Tôi muốn viết hàm gửi email bất đồng bộ trong Spring Boot, viết code cho tôi" chưa nêu quy mô một triệu người dùng, yêu cầu độ tin cậy, SMS, giới hạn của nhà cung cấp hay tiêu chí lựa chọn. AI rất dễ trả về `@Async`, trong khi cách này chỉ chuyển việc sang thread pool trong cùng tiến trình, không tạo hàng đợi bền vững và không phù hợp với tải chiến dịch lớn.

## 2. Prompt sau khi tối ưu

```text
Người dùng:
Hãy đóng vai trò là System Architect chuyên thiết kế hệ thống phân tán bằng Java và Spring Boot.

Bối cảnh: Tôi xây dựng Notification Service gửi email và SMS cho khoảng 1.000.000 người dùng khi có sự kiện khuyến mãi. API nghiệp vụ chỉ được ghi nhận yêu cầu, không được chờ gửi thông báo vì có nguy cơ timeout. Hệ thống cần xử lý bất đồng bộ, chịu được lỗi tạm thời của nhà cung cấp và không gửi trùng một thông báo cho cùng người dùng.

Hãy thực hiện theo thứ tự sau, chưa viết mã nguồn ngay:

1. Multiple Options: Đề xuất ít nhất 3 phương án kiến trúc, bắt buộc xem xét:
   - Spring @Async với thread pool trong ứng dụng;
   - hàng đợi RabbitMQ;
   - Apache Kafka.
   Có thể bổ sung phương án Outbox hoặc hàng đợi dựa trên cơ sở dữ liệu nếu cần.

2. Trade-offs: Lập bảng so sánh từng phương án theo các tiêu chí: độ bền thông điệp, khả năng mở rộng đến 1 triệu người nhận, backpressure, retry/DLQ, thứ tự xử lý, độ phức tạp vận hành, chi phí và nguy cơ gửi trùng. Nêu rõ trường hợp phù hợp của mỗi phương án.

3. Phân tích giả định What-if:
   - Điều gì xảy ra nếu lưu lượng tăng gấp 10 lần trong 5 phút?
   - Điều gì xảy ra nếu nhà cung cấp email/SMS ngừng hoạt động 30 phút?
   - Điều gì xảy ra nếu consumer xử lý xong nhưng lỗi trước khi xác nhận message?
   - Điều gì xảy ra nếu broker tạm thời không truy cập được khi API nhận yêu cầu?
   Với mỗi kịch bản, chỉ ra rủi ro và biện pháp giảm thiểu.

4. Đề xuất một kiến trúc phù hợp nhất cho bối cảnh này. Mô tả luồng từ API đến broker, worker và nhà cung cấp. Bắt buộc đề cập Transactional Outbox, idempotency key, retry có exponential backoff, Dead Letter Queue, giới hạn tốc độ theo nhà cung cấp, metrics và cảnh báo.

5. Chỉ sau phần phân tích mới đưa ra mã giả hoặc đoạn Java Spring Boot ngắn minh họa producer/consumer. Không cần xây dựng toàn bộ dự án.

Giả định: chấp nhận xử lý at-least-once nhưng kết quả nghiệp vụ phải gần như exactly-once nhờ idempotency; độ trễ vài phút trong chiến dịch được chấp nhận. Nếu thiếu dữ kiện, hãy liệt kê giả định thay vì tự ý khẳng định.

Đầu ra bằng tiếng Việt, gồm bảng so sánh, phân tích bốn kịch bản và kết luận có lý do.
```

## 3. Minh chứng phản hồi của AI

```text
Trợ lý AI:

Các giả định
- Một triệu thông báo không nhất thiết phải hoàn tất tức thời; độ trễ vài phút được chấp nhận.
- Hệ thống dùng cơ chế giao nhận at-least-once. Consumer phải chống trùng bằng idempotency key.
- Email và SMS có hạn mức tốc độ khác nhau, vì vậy mỗi kênh có worker và bộ giới hạn tốc độ riêng.

Bảng so sánh

| Phương án | Độ bền | Mở rộng 1 triệu bản tin | Backpressure, retry, DLQ | Vận hành | Nguy cơ gửi trùng | Phù hợp |
|---|---|---|---|---|---|---|
| Spring @Async | Thấp, mất task nếu tiến trình dừng | Thấp đến trung bình, giới hạn bởi một JVM | Phải tự xây dựng; queue đầy có thể làm nghẽn hoặc từ chối task | Đơn giản | Khó kiểm soát khi tiến trình khởi động lại | Tác vụ nhỏ, không quan trọng |
| RabbitMQ | Cao khi dùng durable queue và persistent message | Cao, hỗ trợ nhiều consumer | Ack, retry và DLQ thuận tiện; broker tạo backpressure | Trung bình | Có thể giao lại khi chưa ack | Hàng đợi công việc, định tuyến linh hoạt |
| Apache Kafka | Cao, log được sao chép và lưu theo thời gian | Rất cao nhờ partition và consumer group | Có thể tạm dừng consumer; retry topic/DLQ cần thiết kế | Cao hơn RabbitMQ | At-least-once có thể tạo bản tin lặp | Sự kiện khối lượng lớn, cần replay và mở rộng |
| DB queue + Outbox | Cao trong cùng giao dịch DB | Trung bình; polling gây tải DB | Retry được nhưng backpressure và DLQ phải tự xây | Trung bình | Dễ kiểm soát trạng thái bằng khóa duy nhất | Cầu nối bảo đảm từ DB sang broker |

Phân tích What-if

1. Lưu lượng tăng gấp 10 lần trong 5 phút:
   @Async có thể đầy thread pool và bộ nhớ. Broker hấp thụ đỉnh tải tốt hơn. Kafka có thể tăng partition và consumer; worker vẫn phải giới hạn tốc độ theo quota nhà cung cấp. Cần theo dõi consumer lag, queue depth, thời gian chờ và áp dụng admission control nếu backlog vượt ngưỡng.

2. Nhà cung cấp ngừng 30 phút:
   Không retry liên tục vì sẽ tạo retry storm. Worker áp dụng timeout, circuit breaker và exponential backoff có jitter. Bản tin hết số lần thử được chuyển vào retry topic hoặc DLQ. Khi nhà cung cấp phục hồi, hệ thống phát lại có kiểm soát và vẫn tuân thủ rate limit.

3. Consumer gửi thành công nhưng lỗi trước khi ack:
   Broker sẽ giao lại bản tin. Consumer tra idempotency key, chẳng hạn campaignId:userId:channel, trong bảng NotificationDelivery có unique constraint. Nếu trạng thái đã SENT thì consumer ack mà không gọi lại nhà cung cấp. Nếu nhà cung cấp hỗ trợ idempotency key thì truyền cùng khóa cho cả lần thử lại.

4. Broker không truy cập được khi API nhận yêu cầu:
   Nếu API chỉ publish trực tiếp thì có thể lưu dữ liệu nghiệp vụ thành công nhưng mất sự kiện. Transactional Outbox ghi yêu cầu và outbox event trong cùng một transaction. Outbox relay tiếp tục publish khi broker phục hồi. API có thể trả 202 khi giao dịch DB thành công.

Kiến trúc đề xuất

API -> Database (Campaign + Outbox trong một transaction)
    -> Outbox Relay -> Kafka
    -> Email Consumer Group -> rate limiter -> Email Provider
    -> SMS Consumer Group   -> rate limiter -> SMS Provider
    -> Retry Topic -> DLQ

Kafka phù hợp nhất khi ưu tiên throughput, khả năng mở rộng, lưu giữ sự kiện và replay. RabbitMQ cũng là lựa chọn tốt nếu đội vận hành cần mô hình work queue đơn giản hơn. Transactional Outbox xử lý khoảng trống nhất quán giữa database và broker. Mỗi message chứa eventId/idempotencyKey. Consumer chỉ đánh dấu SENT sau khi nhà cung cấp xác nhận và dùng unique constraint để chống gửi trùng.

Các chỉ số cần giám sát gồm consumer lag, throughput, tỷ lệ thành công, số lần retry, kích thước DLQ, độ trễ đầu-cuối và tỷ lệ throttling của nhà cung cấp. Cảnh báo khi lag tăng liên tục, DLQ có bản tin hoặc tỷ lệ lỗi vượt ngưỡng.

Mã Java minh họa rút gọn

Producer nhận bản ghi outbox và phát event:

public record NotificationRequested(
        String eventId,
        String campaignId,
        Long userId,
        String channel,
        String destination,
        String content) {}

@Service
@RequiredArgsConstructor
class OutboxPublisher {
    private final KafkaTemplate<String, NotificationRequested> kafkaTemplate;

    public CompletableFuture<SendResult<String, NotificationRequested>> publish(
            NotificationRequested event) {
        return kafkaTemplate.send("notification.requested", event.userId().toString(), event);
    }
}

Consumer chỉ xử lý khi idempotency key chưa hoàn tất:

@Component
@RequiredArgsConstructor
class EmailConsumer {
    private final NotificationDeliveryService deliveryService;

    @KafkaListener(topics = "notification.requested", groupId = "email-workers")
    public void consume(NotificationRequested event) {
        if (!"EMAIL".equals(event.channel())) {
            return;
        }
        String key = event.campaignId() + ":" + event.userId() + ":EMAIL";
        deliveryService.sendOnce(key, event);
    }
}

Trong bản hoàn chỉnh, sendOnce phải được bảo vệ bằng unique constraint hoặc thao tác nguyên tử. Lỗi tạm thời được ném lại để retry topic xử lý; lỗi vĩnh viễn được chuyển DLQ. Không dùng @Async như hàng đợi bền vững cho chiến dịch này.
```

## 4. Kết luận

Prompt tối ưu không ép AI chọn công nghệ ngay. Nó yêu cầu nhiều phương án, tiêu chí so sánh định lượng, các tình huống hỏng hóc và các giả định nhất quán. Nhờ vậy, kết quả chuyển từ một hàm `@Async` đơn lẻ sang thiết kế có broker, Outbox, chống trùng, retry, DLQ, backpressure và khả năng quan sát phù hợp với quy mô một triệu người dùng.
