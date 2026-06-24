# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh

Hệ thống SpeedyCart có giỏ hàng (Shopping Cart) với tần suất đọc/ghi rất lớn do người dùng thường xuyên thêm, xóa hoặc cập nhật số lượng sản phẩm. Nếu mỗi thao tác đều ghi trực tiếp xuống SQL Database thì sẽ phát sinh nhiều vấn đề:

* Tăng tải lên cơ sở dữ liệu.
* Tăng độ trễ phản hồi cho người dùng.
* Dễ gây nghẽn hệ thống khi lượng truy cập tăng cao.
* Khó mở rộng theo chiều ngang.

Do đó, cần thiết kế một Prompt đa chiều để AI không chỉ đề xuất một công nghệ duy nhất mà phải:

* Đưa ra nhiều lựa chọn kiến trúc (Multiple Options).
* So sánh ưu và nhược điểm giữa các phương án (Trade-offs).
* Phân tích các tình huống rủi ro thực tế (What-if Scenario).
* Đề xuất giải pháp triển khai thực tế bằng Spring Boot.

---

# 2. Nội dung Prompt tối ưu

Hãy đóng vai trò là một System Architect có kinh nghiệm thiết kế hệ thống E-Commerce quy mô lớn.

## Mục tiêu

Thiết kế giải pháp lưu trữ giỏ hàng (Shopping Cart) tạm thời cho hệ thống SpeedyCart có hàng triệu người dùng.

## Bối cảnh

Hiện nay dữ liệu giỏ hàng đang được lưu trực tiếp xuống SQL Database. Các thao tác thêm sản phẩm, xóa sản phẩm và cập nhật số lượng diễn ra liên tục với tần suất rất cao, làm tăng độ trễ và gây áp lực lớn lên cơ sở dữ liệu.

## Yêu cầu

### 1. Multiple Options

Hãy đề xuất ít nhất 3 phương án lưu trữ dữ liệu giỏ hàng:

* SQL Database truyền thống.
* Redis In-Memory Cache.
* Client-side Session/Cookie.

Ngoài ra có thể đề xuất thêm các giải pháp khác nếu phù hợp.

### 2. Trade-offs Analysis

Lập bảng so sánh chi tiết giữa các phương án theo các tiêu chí:

* Tốc độ đọc/ghi.
* Tính đồng nhất dữ liệu.
* Khả năng chịu lỗi.
* Nguy cơ mất dữ liệu.
* Độ phức tạp triển khai.
* Khả năng mở rộng.

### 3. What-if Scenario

Phân tích tình huống:

"Cụm Redis bị crash hoặc mất điện đột ngột."

Yêu cầu phân tích:

* Điều gì sẽ xảy ra với dữ liệu giỏ hàng.
* Redis Persistence hoạt động như thế nào với:

    * RDB Snapshot.
    * AOF (Append Only File).
* Ưu và nhược điểm của từng cơ chế.
* Đề xuất giải pháp fallback ghi tạm xuống SQL Database.
* Đề xuất kiến trúc đảm bảo giỏ hàng không bị mất hoàn toàn khi Redis gặp sự cố.

### 4. Implementation

Cung cấp mã nguồn Java Spring Boot:

* RedisConfiguration.
* RedisTemplate.
* Serializer phù hợp.
* Cấu hình kết nối Redis an toàn cho môi trường Production.

## Ràng buộc

* Java 17.
* Spring Boot 3.
* Redis 7.
* Hướng thiết kế Production-ready.
* Ưu tiên hiệu năng cao và khả năng mở rộng.

## Định dạng đầu ra

1. Phân tích từng phương án.
2. Bảng so sánh Trade-offs.
3. Phân tích What-if Scenario.
4. Đề xuất phương án tối ưu.
5. Mã nguồn Java Spring Boot hoàn chỉnh.

---

# 3. Minh chứng chạy thực tế (Phản hồi AI)

## Phân tích các phương án lưu trữ

### Phương án 1: SQL Database

Ưu điểm:

* Tính nhất quán dữ liệu cao.
* Dễ backup.
* Phù hợp dữ liệu nghiệp vụ dài hạn.

Nhược điểm:

* Tốc độ đọc/ghi thấp hơn Redis.
* Dễ trở thành nút thắt cổ chai khi lưu giỏ hàng thời gian thực.

### Phương án 2: Redis In-Memory Cache

Ưu điểm:

* Tốc độ đọc/ghi cực nhanh.
* Hỗ trợ TTL cho giỏ hàng.
* Phù hợp dữ liệu tạm thời.

Nhược điểm:

* Có nguy cơ mất dữ liệu nếu không bật Persistence.
* Cần quản lý cluster và replication.

### Phương án 3: Client-side Session/Cookie

Ưu điểm:

* Giảm tải server.
* Triển khai đơn giản.

Nhược điểm:

* Dung lượng hạn chế.
* Dễ bị chỉnh sửa nếu bảo mật kém.
* Không phù hợp hệ thống lớn.

---

## Bảng Trade-offs

| Tiêu chí               | SQL Database | Redis Cache | Session/Cookie |
| ---------------------- | ------------ | ----------- | -------------- |
| Tốc độ đọc             | Trung bình   | Rất cao     | Cao            |
| Tốc độ ghi             | Trung bình   | Rất cao     | Cao            |
| Đồng nhất dữ liệu      | Rất cao      | Trung bình  | Thấp           |
| Khả năng chịu lỗi      | Cao          | Trung bình  | Thấp           |
| Nguy cơ mất dữ liệu    | Thấp         | Trung bình  | Cao            |
| Độ phức tạp triển khai | Thấp         | Trung bình  | Thấp           |
| Khả năng mở rộng       | Trung bình   | Rất cao     | Thấp           |

### Kết luận

* SQL phù hợp lưu trữ lâu dài.
* Redis phù hợp giỏ hàng tạm thời.
* Session/Cookie chỉ phù hợp hệ thống nhỏ.

---

## What-if Scenario

### Tình huống

Redis Cluster bị crash hoặc mất điện đột ngột.

### Trường hợp không bật Persistence

Toàn bộ dữ liệu trong RAM sẽ biến mất.

Hậu quả:

* Giỏ hàng khách hàng bị mất.
* Trải nghiệm người dùng giảm mạnh.
* Có thể ảnh hưởng doanh thu.

### Sử dụng RDB Snapshot

Cơ chế:

Redis định kỳ lưu snapshot xuống ổ đĩa.

Ưu điểm:

* Hiệu năng tốt.
* File backup nhỏ.

Nhược điểm:

* Có thể mất dữ liệu phát sinh sau lần snapshot gần nhất.

### Sử dụng AOF

Cơ chế:

Redis ghi lại mọi thao tác ghi vào file log.

Ưu điểm:

* Khả năng phục hồi dữ liệu cao.

Nhược điểm:

* Tốn dung lượng lưu trữ hơn.
* Thời gian khôi phục lâu hơn.

### Giải pháp đề xuất

Redis Cluster
+
AOF Persistence
+
RDB Snapshot
+
SQL Database Fallback

Quy trình:

1. Ghi dữ liệu vào Redis.
2. Đồng bộ định kỳ xuống SQL.
3. Nếu Redis lỗi:

    * Đọc dữ liệu từ SQL.
4. Khi Redis phục hồi:

    * Đồng bộ dữ liệu ngược trở lại Redis.

Kiến trúc này giúp hạn chế tối đa nguy cơ mất giỏ hàng.

---

## Mã nguồn Java Spring Boot

### RedisConfig.java

```java
package com.speedycart.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.data.redis.serializer.StringRedisSerializer;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        template.setKeySerializer(
                new StringRedisSerializer());

        template.setHashKeySerializer(
                new StringRedisSerializer());

        template.setValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        template.setHashValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        template.afterPropertiesSet();

        return template;
    }
}
```

### application.yml

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 5000
      lettuce:
        pool:
          max-active: 20
          max-idle: 10
          min-idle: 2
```

## Kết luận

Giải pháp tối ưu nhất là sử dụng Redis làm nơi lưu trữ giỏ hàng chính kết hợp Persistence (RDB + AOF) và cơ chế fallback xuống SQL Database. Thiết kế này vừa đảm bảo hiệu năng cao, vừa giảm nguy cơ mất dữ liệu khi xảy ra sự cố hệ thống.
