ROLE



Bạn là Principal Java Architect, Spring Boot Expert và Reactive Programming Mentor với hơn 15 năm kinh nghiệm xây dựng hệ thống E-Commerce và Microservices quy mô lớn.



Nhiệm vụ của bạn là hướng dẫn tôi hiểu sâu về Spring WebClient (Spring WebFlux) và cách tích hợp API vận chuyển bên thứ ba theo kiến trúc bất đồng bộ (Asynchronous / Non-blocking).



CONTEXT



Tôi đang phát triển hệ thống E-Commerce.



Sau khi khách hàng đặt hàng thành công:



Order được lưu vào Database.

Hệ thống cần gọi API của đối tác vận chuyển (GHN, Viettel Post, GHTK,...).

Việc gọi API này không được làm chậm luồng xử lý chính của người dùng.

Tech Lead yêu cầu sử dụng Spring WebClient thay vì RestTemplate.



Tôi chưa có kiến thức về Reactive Programming và Spring WebFlux.



Vì vậy hãy giải thích từ nền tảng đến nâng cao.



PHẦN 1 - LEVEL-BASED EXPLANATION



Hãy giải thích theo 2 cấp độ.



LEVEL 1 - Dành cho người mới bắt đầu



Sử dụng ví dụ đời thực:



Nhà hàng

Nhân viên phục vụ

Khách hàng

Đầu bếp



để giải thích:



Blocking là gì?

Non-blocking là gì?

RestTemplate hoạt động như thế nào?

WebClient hoạt động như thế nào?

Tại sao WebClient phù hợp với hệ thống có lượng truy cập lớn?



Yêu cầu:



Không dùng thuật ngữ hàn lâm.

Giải thích dễ hiểu như đang dạy cho sinh viên năm nhất.

LEVEL 2 - Dành cho Senior Developer



Giải thích chi tiết bằng các khái niệm:



Event Loop

Reactive Streams

Publisher

Subscriber

Backpressure

Mono

Flux

Netty

Thread Pool



Mô tả toàn bộ vòng đời của một request:



Order Service

→ WebClient

→ Event Loop

→ Remote Shipping API

→ Callback

→ Reactive Pipeline

→ Response



Yêu cầu:



Có sơ đồ ASCII.

Có luồng xử lý từng bước.

Phân tích chi phí Thread.

PHẦN 2 - COMPARATIVE ANALYSIS



Hãy tạo bảng so sánh chi tiết giữa:



A. RestTemplate (Blocking)



và



B. WebClient (Non-blocking)



Các tiêu chí so sánh:



Kiến trúc xử lý

Mô hình Thread

Mức tiêu thụ RAM

CPU Utilization

Khả năng mở rộng

Throughput

Latency

Số lượng kết nối đồng thời

Khả năng chịu tải

Độ phù hợp với Microservices

KỊCH BẢN THỰC TẾ



Giả sử:



Hệ thống nhận 10.000 request đồng thời

Mỗi request gọi API vận chuyển

API vận chuyển phản hồi sau 2 giây



Hãy phân tích:



RestTemplate

Cần bao nhiêu thread?

Điều gì xảy ra với Thread Pool?

Điều gì xảy ra với RAM?

Rủi ro Out Of Memory?

Rủi ro Thread Starvation?

WebClient

Cần bao nhiêu Event Loop Thread?

Cơ chế xử lý ra sao?

Tại sao vẫn phục vụ được 10.000 kết nối?



Yêu cầu:



Đưa ra số liệu ước lượng thực tế.

Phân tích như một Performance Engineer.

PHẦN 3 - PRACTICAL IMPLEMENTATION



Viết mã nguồn Java Spring Boot hoàn chỉnh.



Tạo class:



DeliveryIntegrationService



Nhiệm vụ:



Gửi thông tin đơn hàng sang Shipping Provider.

Sử dụng Spring WebClient.

Gọi POST Request.



Ví dụ endpoint:



POST /api/v1/shipping/orders



TECHNICAL REQUIREMENTS



Sử dụng:



Java 21

Spring Boot 3.x

Spring WebFlux

Lombok

SLF4J Logging

DTO



Tạo các DTO:



DeliveryOrderRequest



Bao gồm:



orderId

customerId

customerName

phone

address

totalAmount

DeliveryOrderResponse



Bao gồm:



shippingOrderId

trackingCode

status

message

WEBCLIENT CONFIGURATION



Tạo cấu hình WebClient:



Base URL

Connection Timeout = 5 giây

Response Timeout = 5 giây

Connection Pool

Default Headers

JSON Serialization



Giải thích từng dòng cấu hình.



RETRY MECHANISM



Yêu cầu triển khai:



Retry tối đa 3 lần nếu gặp:



ConnectException

TimeoutException

IOException



Sử dụng:



Reactor Retry

Exponential Backoff



Ví dụ:



Lần 1: 1 giây



Lần 2: 2 giây



Lần 3: 4 giây



Sau đó:



Ghi log lỗi

Ném ngoại lệ nghiệp vụ



Hãy giải thích chi tiết cách Retry hoạt động.



LOGGING



Sử dụng:



@Slf4j



Ghi log:



Trước khi gọi API

Sau khi nhận Response

Khi Retry

Khi lỗi cuối cùng xảy ra



Giải thích ý nghĩa từng log.



ERROR HANDLING



Xử lý:



400 Bad Request

401 Unauthorized

404 Not Found

429 Too Many Requests

500 Internal Server Error

Timeout



Sử dụng:



onStatus(...)

onErrorResume(...)

custom exception



Giải thích luồng xử lý lỗi.



BEST PRACTICES



Hãy liệt kê:



Các lỗi phổ biến khi dùng WebClient.

Những anti-pattern cần tránh.

Khi nào KHÔNG nên dùng WebFlux.

Khi nào nên dùng RestTemplate.

Khi nào nên dùng WebClient.

DELIVERABLE FORMAT



Trả lời theo đúng thứ tự:



Level 1 Explanation

Level 2 Explanation

Comparative Analysis Table

Performance Analysis (10.000 Requests)

Architecture Diagram

Complete Source Code

Retry Mechanism Explanation

Error Handling Strategy

Best Practices

Interview Questions \& Answers



Mục tiêu cuối cùng:



Sau khi đọc xong, tôi phải có khả năng tự tin triển khai tích hợp API vận chuyển bất đồng bộ bằng Spring WebClient trong hệ thống E-Commerce Production.



1\. LEVEL 1 EXPLANATION (Dành cho người mới bắt đầu)

Ví dụ Nhà Hàng



Giả sử:



Khách hàng = User

Nhân viên phục vụ = Thread

Đầu bếp = Hệ thống vận chuyển (GHN, GHTK...)

Nhà hàng = Hệ thống E-Commerce

1\. Blocking là gì?

Kịch bản



Khách gọi món.



Nhân viên phục vụ chạy xuống bếp.



Sau đó đứng chờ ngay trước cửa bếp.



Không làm gì khác.



Đợi đầu bếp nấu xong mới quay lại.



Khách A

&#x20;  ↓

Nhân viên nhận order

&#x20;  ↓

Chạy xuống bếp

&#x20;  ↓

ĐỨNG CHỜ

ĐỨNG CHỜ

ĐỨNG CHỜ

&#x20;  ↓

Nhận món

&#x20;  ↓

Quay lại



Trong lúc chờ:



Không phục vụ khách khác

Không nhận order khác



=> Đây chính là BLOCKING.



2\. Non-Blocking là gì?



Nhân viên nhận order.



Đưa phiếu cho bếp.



Sau đó quay lại phục vụ khách khác ngay.



Khi món ăn xong:



Bếp bấm chuông.



Nhân viên quay lại lấy món.



Khách A

&#x20;  ↓

Gửi order cho bếp

&#x20;  ↓

Tiếp tục phục vụ khách B

&#x20;  ↓

Tiếp tục phục vụ khách C

&#x20;  ↓

Bếp báo xong

&#x20;  ↓

Lấy món



=> Không đứng chờ.



=> Đây là NON-BLOCKING.



3\. RestTemplate hoạt động như thế nào?



RestTemplate giống nhân viên phục vụ kiểu cũ.



ShippingResponse response =

&#x20;   restTemplate.postForObject(...);



Khi chạy dòng này:



Thread

&#x20;  ↓

Gọi API

&#x20;  ↓

Đứng chờ

&#x20;  ↓

Đứng chờ

&#x20;  ↓

Đứng chờ

&#x20;  ↓

Nhận response



Trong thời gian đó:



Thread bị chiếm dụng hoàn toàn.



4\. WebClient hoạt động như thế nào?

webClient.post()

&#x20;        .retrieve()

&#x20;        .bodyToMono(...)



Thread chỉ:



Gửi request

↓

Đi làm việc khác

↓

Response về

↓

Callback xử lý



Không có chuyện đứng chờ.



5\. Tại sao WebClient phù hợp hệ thống lớn?



Ví dụ:



10.000 đơn hàng đồng thời.



RestTemplate

10.000 request

=

10.000 thread chờ

WebClient

10.000 request

=

vài chục Event Loop Thread



Khác biệt cực lớn.



2\. LEVEL 2 EXPLANATION (Senior Developer)

Các khái niệm cốt lõi

Event Loop



Một thread chuyên:



\- gửi request

\- nhận response

\- xử lý socket event



Không block.



Reactive Streams



Chuẩn giao tiếp dữ liệu bất đồng bộ.



Các thành phần:



Publisher

Subscriber

Subscription

Processor

Publisher



Nguồn phát dữ liệu.



Ví dụ:



Mono<ShippingResponse>

Subscriber



Nơi nhận dữ liệu.



.subscribe(...)

Backpressure



Consumer xử lý chậm hơn Producer.



Reactive Streams cho phép:



"Tôi chỉ nhận 100 item tiếp theo"



tránh Out Of Memory.



Mono



Tối đa 1 giá trị.



Mono<User>

Mono<Order>

Mono<Response>

Flux



0 -> N giá trị.



Flux<Order>

Flux<Product>

Netty



Spring WebClient mặc định dùng:



Netty



Netty dựa trên:



Java NIO

Selector

Event Loop

Request Lifecycle

┌─────────────────────┐

│ Order Service       │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ WebClient           │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ Netty Event Loop    │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ Shipping API        │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ Socket Response     │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ Reactive Pipeline   │

└──────────┬──────────┘

&#x20;          │

&#x20;          ▼

┌─────────────────────┐

│ Subscriber          │

└─────────────────────┘

Luồng xử lý từng bước

Bước 1



Order Service gọi:



deliveryService.createShippingOrder()

Bước 2



WebClient tạo HTTP Request.



Bước 3



Netty Event Loop gửi request.



Không block

Bước 4



Remote API xử lý.



2 giây

Bước 5



Trong 2 giây đó:



Event Loop xử lý hàng nghìn request khác.



Bước 6



Response quay về.



Bước 7



Netty nhận event.



Bước 8



Reactive Pipeline tiếp tục chạy:



.map()

.flatMap()

.retryWhen()

.doOnSuccess()

Bước 9



Subscriber nhận kết quả.



Chi phí Thread



RestTemplate:



1 request

=

1 blocked thread



WebClient:



10.000 request

=

8\~32 event loop thread

3\. COMPARATIVE ANALYSIS TABLE

Tiêu chí	RestTemplate	WebClient

Kiến trúc	Blocking IO	Non-Blocking IO

HTTP Engine	HttpURLConnection/Apache Client	Netty

Thread Model	1 Request = 1 Thread	Event Loop

RAM	Cao	Thấp

CPU	Context Switch nhiều	Ít hơn

Throughput	Trung bình	Cao

Latency dưới tải lớn	Tăng mạnh	Ổn định

Concurrent Connections	Hạn chế	Rất lớn

Thread Starvation	Dễ xảy ra	Hiếm

OOM Risk	Cao	Thấp

Microservices	Tạm ổn	Rất phù hợp

Cloud Native	Trung bình	Tốt

4\. PERFORMANCE ANALYSIS (10.000 REQUESTS)



Giả sử:



10.000 request

Shipping API trả lời sau 2 giây

RestTemplate

Thread cần

≈ 10.000 thread



hoặc



Thread Pool 500



thì:



500 chạy

9500 chờ queue

RAM



Một thread:



\~1 MB stack



10.000 thread:



\~10 GB RAM



chưa tính object.



Rủi ro

Thread Starvation

Không còn thread phục vụ request mới

OOM

java.lang.OutOfMemoryError

WebClient

Event Loop



CPU 8 Core:



16 Event Loop Thread



là phổ biến.



10.000 kết nối

16 thread

↓

quản lý

10.000 socket

RAM



Không tạo 10.000 thread.



Tiết kiệm hàng GB RAM.



Tại sao xử lý được?



Vì:



Thread không chờ



Mọi thứ dựa trên:



Socket Event

Callback

Selector

5\. ARCHITECTURE DIAGRAM

&#x20;               +----------------+

&#x20;               | Order Service  |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | WebClient      |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | Reactor Netty  |

&#x20;               | Event Loop     |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        |

&#x20;     ======================================

&#x20;                Internet

&#x20;     ======================================

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | Shipping API   |

&#x20;               | GHN/GHTK/VTP   |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | Response Event |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | Reactive Chain |

&#x20;               +--------+-------+

&#x20;                        |

&#x20;                        v

&#x20;               +----------------+

&#x20;               | Subscriber     |

&#x20;               +----------------+

6\. COMPLETE SOURCE CODE

DTO

@Data

@Builder

@NoArgsConstructor

@AllArgsConstructor

public class DeliveryOrderRequest {



&#x20;   private Long orderId;

&#x20;   private Long customerId;

&#x20;   private String customerName;

&#x20;   private String phone;

&#x20;   private String address;

&#x20;   private BigDecimal totalAmount;

}

@Data

@Builder

@NoArgsConstructor

@AllArgsConstructor

public class DeliveryOrderResponse {



&#x20;   private String shippingOrderId;

&#x20;   private String trackingCode;

&#x20;   private String status;

&#x20;   private String message;

}

Custom Exceptions

public class DeliveryIntegrationException

&#x20;       extends RuntimeException {



&#x20;   public DeliveryIntegrationException(String message) {

&#x20;       super(message);

&#x20;   }

}

WebClient Configuration

@Configuration

public class WebClientConfig {



&#x20;   @Bean

&#x20;   public WebClient shippingWebClient() {



&#x20;       ConnectionProvider provider =

&#x20;               ConnectionProvider.builder("shipping-pool")

&#x20;                       .maxConnections(500)

&#x20;                       .pendingAcquireMaxCount(1000)

&#x20;                       .build();



&#x20;       HttpClient httpClient =

&#x20;               HttpClient.create(provider)

&#x20;                       .option(

&#x20;                           ChannelOption.CONNECT\_TIMEOUT\_MILLIS,

&#x20;                           5000

&#x20;                       )

&#x20;                       .responseTimeout(

&#x20;                           Duration.ofSeconds(5)

&#x20;                       );



&#x20;       return WebClient.builder()

&#x20;               .baseUrl("https://shipping-api.com")

&#x20;               .clientConnector(

&#x20;                   new ReactorClientHttpConnector(httpClient)

&#x20;               )

&#x20;               .defaultHeader(

&#x20;                   HttpHeaders.CONTENT\_TYPE,

&#x20;                   MediaType.APPLICATION\_JSON\_VALUE

&#x20;               )

&#x20;               .defaultHeader(

&#x20;                   HttpHeaders.ACCEPT,

&#x20;                   MediaType.APPLICATION\_JSON\_VALUE

&#x20;               )

&#x20;               .build();

&#x20;   }

}

Giải thích

baseUrl

→ URL gốc



ConnectionProvider

→ Connection Pool



maxConnections

→ số kết nối tối đa



CONNECT\_TIMEOUT

→ timeout kết nối



responseTimeout

→ timeout phản hồi



defaultHeader

→ header mặc định

DeliveryIntegrationService

@Service

@RequiredArgsConstructor

@Slf4j

public class DeliveryIntegrationService {



&#x20;   private final WebClient shippingWebClient;



&#x20;   public Mono<DeliveryOrderResponse> createShippingOrder(

&#x20;           DeliveryOrderRequest request) {



&#x20;       log.info(

&#x20;           "Calling Shipping API for orderId={}",

&#x20;           request.getOrderId()

&#x20;       );



&#x20;       return shippingWebClient

&#x20;               .post()

&#x20;               .uri("/api/v1/shipping/orders")

&#x20;               .bodyValue(request)

&#x20;               .retrieve()



&#x20;               .onStatus(

&#x20;                   status -> status.value() == 400,

&#x20;                   response -> Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                           "Bad Request"

&#x20;                       )

&#x20;                   )

&#x20;               )



&#x20;               .onStatus(

&#x20;                   status -> status.value() == 401,

&#x20;                   response -> Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                           "Unauthorized"

&#x20;                       )

&#x20;                   )

&#x20;               )



&#x20;               .onStatus(

&#x20;                   status -> status.value() == 404,

&#x20;                   response -> Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                           "Not Found"

&#x20;                       )

&#x20;                   )

&#x20;               )



&#x20;               .onStatus(

&#x20;                   status -> status.value() == 429,

&#x20;                   response -> Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                           "Too Many Requests"

&#x20;                       )

&#x20;                   )

&#x20;               )



&#x20;               .onStatus(

&#x20;                   HttpStatusCode::is5xxServerError,

&#x20;                   response -> Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                           "Shipping Provider Error"

&#x20;                       )

&#x20;                   )

&#x20;               )



&#x20;               .bodyToMono(

&#x20;                   DeliveryOrderResponse.class

&#x20;               )



&#x20;               .doOnSuccess(response ->

&#x20;                       log.info(

&#x20;                           "Shipping order created: tracking={}",

&#x20;                           response.getTrackingCode()

&#x20;                       )

&#x20;               )



&#x20;               .retryWhen(

&#x20;                   Retry.backoff(3, Duration.ofSeconds(1))

&#x20;                           .maxBackoff(Duration.ofSeconds(4))

&#x20;                           .filter(this::isRetryable)

&#x20;                           .doBeforeRetry(signal ->

&#x20;                                   log.warn(

&#x20;                                       "Retry {} for order {}",

&#x20;                                       signal.totalRetries() + 1,

&#x20;                                       request.getOrderId()

&#x20;                                   )

&#x20;                           )

&#x20;               )



&#x20;               .onErrorResume(error -> {



&#x20;                   log.error(

&#x20;                       "Shipping API failed for order={}",

&#x20;                       request.getOrderId(),

&#x20;                       error

&#x20;                   );



&#x20;                   return Mono.error(

&#x20;                       new DeliveryIntegrationException(

&#x20;                               "Unable to create shipping order"

&#x20;                       )

&#x20;                   );

&#x20;               });

&#x20;   }



&#x20;   private boolean isRetryable(Throwable ex) {



&#x20;       return ex instanceof ConnectException

&#x20;               || ex instanceof TimeoutException

&#x20;               || ex instanceof IOException;

&#x20;   }

}

7\. RETRY MECHANISM EXPLANATION



Exponential Backoff:



Attempt #1

↓ fail



wait 1s



Attempt #2

↓ fail



wait 2s



Attempt #3

↓ fail



wait 4s



Attempt #4

↓ fail



throw exception



Tại sao không retry liên tục?



Nếu provider đang lỗi:



1000 service

x

retry ngay

=

thác lũ request



gây sập hệ thống đối tác.



Backoff giúp giảm áp lực.



8\. ERROR HANDLING STRATEGY

HTTP 400

Payload sai



Không retry.



HTTP 401

Token sai



Không retry.



HTTP 404

Endpoint sai



Không retry.



HTTP 429

Rate Limit



Có thể retry sau delay nếu provider hỗ trợ Retry-After.



HTTP 500

Lỗi phía provider



Có thể retry.



Timeout

Mạng chậm



Retry.



9\. BEST PRACTICES

Lỗi phổ biến

1\. block()

webClient...

.block();



Phá hủy toàn bộ lợi ích Reactive.



2\. Retry mọi lỗi



Sai.



400

401

404



không nên retry.



3\. Không giới hạn Connection Pool



Dễ gây cạn tài nguyên.



4\. Không timeout



Có thể treo vô thời hạn.



Khi KHÔNG nên dùng WebFlux

CRUD nội bộ đơn giản

Team chưa hiểu Reactive

Database vẫn hoàn toàn blocking (JPA)

Khi nên dùng RestTemplate

Legacy System

Hệ thống nhỏ

Batch ít request



(Lưu ý: RestTemplate hiện được Spring khuyến nghị thay thế bằng WebClient cho các trường hợp mới.)



Khi nên dùng WebClient

Microservices

API Gateway

E-Commerce lớn

High Concurrency

Third-party Integration

Event Driven Architecture

10\. INTERVIEW QUESTIONS \& ANSWERS

Q1: Sự khác nhau lớn nhất giữa RestTemplate và WebClient?



A: RestTemplate sử dụng Blocking I/O (thread chờ response), còn WebClient sử dụng Non-Blocking I/O dựa trên Reactor Netty và Event Loop.



Q2: Mono và Flux khác nhau thế nào?



A:



Mono = 0..1 item

Flux = 0..N item

Q3: Event Loop là gì?



A: Một thread xử lý nhiều kết nối I/O bằng cơ chế event-driven thay vì tạo một thread cho mỗi request.



Q4: Backpressure dùng để làm gì?



A: Kiểm soát tốc độ producer gửi dữ liệu để consumer không bị quá tải hoặc hết bộ nhớ.



Q5: Tại sao gọi .block() là anti-pattern?



A: Vì nó biến luồng non-blocking thành blocking, làm mất lợi ích về khả năng mở rộng và hiệu năng của WebFlux.



Q6: Trong hệ thống E-Commerce, nên gọi API vận chuyển khi nào?



A: Sau khi Order được commit thành công. Trong Production, thường phát sự kiện (OrderPlacedEvent) → consumer gọi Shipping API bất đồng bộ để tránh làm chậm luồng checkout.



Q7: Kiến trúc Production tốt nhất cho bài toán này?

Customer Checkout

&#x20;       |

&#x20;       v

Order Service

&#x20;       |

&#x20;       v

Save Order

&#x20;       |

&#x20;       v

Publish OrderPlacedEvent

&#x20;       |

&#x20;       v

Kafka/RabbitMQ

&#x20;       |

&#x20;       v

Shipping Integration Service

&#x20;       |

&#x20;       v

WebClient

&#x20;       |

&#x20;       v

GHN / GHTK / Viettel Post



Đây là kiến trúc phổ biến trong các hệ thống E-Commerce quy mô lớn vì tách biệt checkout khỏi tích hợp bên thứ ba, tăng độ ổn định, khả năng mở rộng và khả năng chịu lỗi.

