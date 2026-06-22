# BÀI 5: Thiết kế Quy trình & Prompt cho Rate Limiter (SafePay)

---

# 1. Ý tưởng thiết kế quy trình 3 bước

Mục tiêu là chia bài toán Rate Limiting thành 3 tầng tư duy:

### Tầng 1 — Thuật toán (Algorithm Layer)

→ Hiểu cách giới hạn request ở mức logic đơn máy
→ So sánh Token Bucket vs Fixed Window để chọn nền tảng phù hợp

### Tầng 2 — Kiến trúc phân tán (Distributed Layer)

→ Nhận ra vấn đề sai lệch counter khi scale nhiều server
→ Chuyển state sang Redis để đồng bộ hóa

### Tầng 3 — Implementation + Resilience Layer

→ Code Spring Boot + Redis
→ Xử lý exception, fallback khi Redis fail
→ Áp dụng logging và CoT để đảm bảo production-ready

---

# 2. Prompt Bước 1 — Thuật toán + Trade-offs

```text id="p1"
Bạn là Senior Backend Engineer.

Hãy thiết kế Rate Limiter cho API Gateway với yêu cầu:
- 100 requests / API key / phút

Yêu cầu:
1. Trình bày ít nhất 2 thuật toán phổ biến để làm Rate Limiting:
   - Token Bucket
   - Fixed Window Counter

2. Giải thích cơ chế hoạt động của từng thuật toán

3. So sánh chúng theo bảng:
   - Độ chính xác giới hạn
   - Khả năng burst traffic
   - Memory usage
   - Độ phức tạp triển khai trong Java
   - Phù hợp hệ thống tài chính hay không

4. Kết luận thuật toán phù hợp nhất cho hệ thống SafePay và giải thích lý do
```

---

# 3. Prompt Bước 2 — Distributed System + Redis

```text id="p2"
Tiếp tục vai trò System Architect.

Giả sử hệ thống SafePay chạy trên 3 server (distributed system).

Vấn đề:
- Nếu dùng biến counter trong memory local của từng server → giới hạn 100 requests/phút sẽ bị sai lệch

Yêu cầu:
1. Phân tích vì sao local memory fail trong distributed system
2. Đề xuất giải pháp dùng Redis để làm centralized counter
3. Thiết kế cơ chế:
   - Key design trong Redis (API key + timestamp window)
   - Atomic increment (INCR / EXPIRE)
   - TTL strategy
4. Đánh giá:
   - Latency impact
   - Bottleneck Redis
   - Failure scenario nếu Redis down

5. Đề xuất thêm 1 phương án backup nếu Redis không khả dụng (fallback strategy)
```

---

# 4. Prompt Bước 3 — Code Generation + CoT + Fallback

```text id="p3"
Bạn là Senior Java Spring Boot Engineer.

Hãy suy luận từng bước (Chain-of-Thought) trước khi viết code.

Yêu cầu hệ thống:
- Rate Limiter: 100 requests / minute / API Key
- Sử dụng Spring Boot + Spring Data Redis
- Redis là storage chính

Yêu cầu bắt buộc:

PHASE 1 - Phân tích:
- Giải thích logic rate limiting trong Redis
- Cách tính key theo minute window
- Cách tăng counter atomic

PHASE 2 - Thiết kế:
- Redis key structure
- Flow request API Gateway

PHASE 3 - Implementation:
- Viết code Spring Boot Filter hoặc Interceptor
- Dùng RedisTemplate hoặc StringRedisTemplate
- Trả về HTTP 429 nếu vượt limit

PHASE 4 - Resilience:
- Nếu Redis down:
  + fallback strategy (allow / deny / local cache)
  + log warning bằng @Slf4j

PHASE 5 - Output:
- Code hoàn chỉnh
- Có logging đầy đủ
- Exception handling rõ ràng
```

---

# 5. LOG CHAT MÔ PHỎNG KẾT QUẢ THỰC TẾ

---

## 🧠 Bước 1 — So sánh thuật toán

```text id="log1"
AI:
## Token Bucket
- Mỗi API key có bucket chứa token
- Mỗi request consume 1 token
- Token refill theo thời gian

Ưu điểm:
+ Cho phép burst traffic
+ Mượt, không cứng nhắc

Nhược điểm:
- Phức tạp hơn Fixed Window

---

## Fixed Window Counter
- Đếm request theo mỗi phút

Ưu điểm:
+ Dễ implement
+ Ít tốn tài nguyên

Nhược điểm:
- Lỗi burst boundary (2x limit gần cuối window)

---

## So sánh:

| Tiêu chí | Token Bucket | Fixed Window |
|----------|-------------|--------------|
| Chính xác | Cao | Trung bình |
| Burst | Tốt | Kém |
| Dễ triển khai | Trung bình | Dễ |
| Tài chính phù hợp | ✔ | ✘ |

---

## Kết luận:
→ Token Bucket phù hợp SafePay vì cần kiểm soát traffic mượt và chính xác
```

---

## 🌐 Bước 2 — Redis Distributed Design

```text id="log2"
AI:

## Problem:
Local memory counter không đồng bộ giữa 3 server:
- Server A: 50 requests
- Server B: 60 requests
→ Tổng thực = 110 (vi phạm limit nhưng không phát hiện)

---

## Redis Solution:

Key design:
rate_limit:{api_key}:{minute_timestamp}

Example:
rate_limit:abc123:1700000000

---

## Mechanism:
- INCR key mỗi request
- Nếu key = 1 → set EXPIRE = 60s
- Nếu value > 100 → reject

---

## Atomicity:
Redis INCR là atomic → safe trong distributed system

---

## Failure analysis:

Latency:
- +1 network hop

Bottleneck:
- Redis single node nếu không cluster

---

## Redis down scenario:

Fallback options:
1. Fail-open (allow traffic)
2. Fail-close (block traffic)
3. Local cache (Guava/Caffeine) temporary

---

## Recommendation:
→ Fail-open + circuit breaker (Resilience4j)
```

---

## 💻 Bước 3 — Code Spring Boot Redis Rate Limiter

```java id="code1"
@Slf4j
@Component
public class RateLimitFilter extends OncePerRequestFilter {

    private final StringRedisTemplate redisTemplate;

    private static final long LIMIT = 100;
    private static final long WINDOW = 60;

    public RateLimitFilter(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain)
            throws ServletException, IOException {

        String apiKey = request.getHeader("API-KEY");

        if (apiKey == null) {
            response.setStatus(401);
            return;
        }

        String key = buildKey(apiKey);

        try {
            Long count = redisTemplate
                    .opsForValue()
                    .increment(key);

            if (count == 1) {
                redisTemplate.expire(key, Duration.ofSeconds(WINDOW));
            }

            if (count > LIMIT) {
                log.warn("Rate limit exceeded for API_KEY={}", apiKey);

                response.setStatus(429);
                response.getWriter().write("Too Many Requests");

                return;
            }

        } catch (Exception e) {
            log.error("Redis failure, fallback activated", e);

            // fallback strategy: allow request (fail-open)
        }

        filterChain.doFilter(request, response);
    }

    private String buildKey(String apiKey) {
        long minute = System.currentTimeMillis() / 60000;
        return "rate_limit:" + apiKey + ":" + minute;
    }
}
```

---

# 6. Kết luận

Quy trình 3 bước này đảm bảo:

✔ Hiểu thuật toán trước khi code
✔ Hiểu distributed system trước khi scale
✔ Code production-ready có fallback
✔ Giảm rủi ro DDoS & overload API Gateway
✔ Phù hợp hệ thống tài chính như SafePay

---
