# Bài 2: Dò Lỗi & Tối Ưu Code Tích Hợp SDK Tracing

## 1. Phân tích các lỗi trong code ban đầu

### 1.1. Hardcode API Key

Trong `LangfuseConfig`, Public Key và Secret Key được ghi trực tiếp trong mã nguồn:

```java
return new LangfuseClient(
    "pk-lf-1234567890abcdef",
    "sk-lf-0987654321fedcba",
    "https://cloud.langfuse.com"
);
```

Đây là một lỗ hổng bảo mật nghiêm trọng vì:

* API Key có thể bị lộ khi đưa source code lên GitHub.
* Secret Key có thể bị sử dụng trái phép.
* Khó thay đổi key giữa Development, Staging và Production.
* Không phù hợp với nguyên tắc quản lý secret của hệ thống production.

**Giải pháp:** chuyển thông tin cấu hình sang `application.yml`, sử dụng biến môi trường để truyền Secret Key và ánh xạ cấu hình bằng `@ConfigurationProperties`.

---

### 1.2. Gửi PII trực tiếp vào Langfuse

Code cũ đưa trực tiếp các thông tin:

```java
"User " + user + " chuyển tiền cho " + toAccount + " số tiền " + amount
```

vào trace.

Các thông tin như:

* Tên hoặc định danh khách hàng.
* Số tài khoản.
* Số tiền giao dịch.

đều có thể được xem là dữ liệu nhạy cảm hoặc dữ liệu có khả năng định danh khách hàng.

Việc gửi nguyên bản các dữ liệu này vào hệ thống tracing làm tăng nguy cơ rò rỉ thông tin khách hàng.

**Giải pháp:** thực hiện PII masking trước khi đưa dữ liệu vào telemetry.

Ví dụ:

```text
Nguyễn Văn A
        ↓
N***********A

0123456789
        ↓
******6789
```

Đối với số tiền, có thể tránh ghi giá trị chính xác nếu không cần thiết cho mục đích debugging.

---

### 1.3. Thiếu `userId` và `sessionId`

Code cũ chỉ tạo một trace:

```java
Trace trace = langfuseClient.trace(
    new Trace()
        .name("bank-transfer")
);
```

nhưng không thiết lập thông tin định danh tập trung.

Điều này gây khó khăn khi:

* Tìm toàn bộ giao dịch của một khách hàng.
* Theo dõi nhiều request trong cùng một phiên.
* Điều tra lỗi của một transaction.
* Phân tích hành vi của một session.

**Giải pháp:** trace cần chứa:

```text
userId
sessionId
```

Trong đó:

* `userId`: định danh khách hàng đã được masking hoặc sử dụng internal ID phù hợp.
* `sessionId`: định danh phiên giao dịch/request flow.

---

### 1.4. Không có xử lý lỗi và trạng thái giao dịch

Code cũ luôn ghi:

```java
trace.output("Thành công chuyển khoản...");
```

mà không thực sự kiểm tra giao dịch có thành công hay không.

Điều này có thể dẫn đến telemetry sai lệch.

Ví dụ:

```text
Transfer thực tế: FAILED
Langfuse: SUCCESS
```

Do đó cần sử dụng `try/catch/finally` để ghi nhận cả trạng thái thành công và thất bại.

---

### 1.5. Sử dụng `System.out.println`

```java
System.out.println("Processing transfer...");
```

Không nên sử dụng `System.out.println()` trong ứng dụng Spring Boot production.

Nên sử dụng logging framework:

```java
private static final Logger log =
        LoggerFactory.getLogger(TransferService.class);
```

và tuyệt đối không log trực tiếp PII hoặc thông tin tài khoản.

---

# 2. Kiến trúc sau khi refactor

Sau khi tối ưu, luồng xử lý có thể được thiết kế:

```text
Client
   |
   v
TransferService
   |
   +---- Mask PII
   |
   +---- Create Langfuse Trace
   |          |
   |          +---- userId
   |          +---- sessionId
   |          +---- masked input
   |
   v
Process Transfer
   |
   +---- SUCCESS --> masked output
   |
   +---- FAILED  --> error status
   |
   v
Langfuse
```

API Key được quản lý riêng thông qua configuration:

```text
Environment Variable
        |
        v
application.yml
        |
        v
@ConfigurationProperties
        |
        v
LangfuseConfig
        |
        v
LangfuseClient
```

---

# 3. Tệp `application.yml`

```yaml
langfuse:
  public-key: ${LANGFUSE_PUBLIC_KEY}
  secret-key: ${LANGFUSE_SECRET_KEY}
  host: ${LANGFUSE_HOST:https://cloud.langfuse.com}
```

Các secret không được ghi trực tiếp vào source code.

Ví dụ khi chạy ứng dụng có thể cấu hình:

```powershell
$env:LANGFUSE_PUBLIC_KEY="pk-lf-xxxxxxxx"
$env:LANGFUSE_SECRET_KEY="sk-lf-xxxxxxxx"
$env:LANGFUSE_HOST="https://cloud.langfuse.com"
```

Trong môi trường Production, có thể sử dụng Secret Manager hoặc cơ chế quản lý secret của hệ thống triển khai thay vì lưu secret trong Git.

---

# 4. Class `LangfuseProperties`

Sử dụng `@ConfigurationProperties` để quản lý cấu hình Langfuse tập trung.

```java
package com.rikkeipay.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "langfuse")
public class LangfuseProperties {

    private String publicKey;
    private String secretKey;
    private String host;

    public String getPublicKey() {
        return publicKey;
    }

    public void setPublicKey(String publicKey) {
        this.publicKey = publicKey;
    }

    public String getSecretKey() {
        return secretKey;
    }

    public void setSecretKey(String secretKey) {
        this.secretKey = secretKey;
    }

    public String getHost() {
        return host;
    }

    public void setHost(String host) {
        this.host = host;
    }
}
```

---

# 5. Class `LangfuseConfig` sau khi refactor

```java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(LangfuseProperties.class)
public class LangfuseConfig {

    @Bean
    public LangfuseClient langfuseClient(
            LangfuseProperties properties) {

        return new LangfuseClient(
                properties.getPublicKey(),
                properties.getSecretKey(),
                properties.getHost()
        );
    }
}
```

### Lợi ích

Class `LangfuseConfig` không còn chứa secret.

Thông tin:

```text
publicKey
secretKey
host
```

được lấy từ `LangfuseProperties`, giúp:

* Tách configuration khỏi source code.
* Dễ thay đổi môi trường.
* Không commit Secret Key lên Git.
* Dễ tích hợp Secret Manager.

---

# 6. Class `TransferService` sau khi refactor

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
public class TransferService {

    private static final Logger log =
            LoggerFactory.getLogger(TransferService.class);

    private final LangfuseClient langfuseClient;

    public TransferService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    public void processTransfer(
            String user,
            String toAccount,
            double amount,
            String sessionId) {

        String userId = maskUser(user);
        String maskedAccount = maskAccount(toAccount);

        Trace trace = langfuseClient.trace(
                new Trace()
                        .name("bank-transfer")
                        .userId(userId)
                        .sessionId(sessionId)
                        .input(
                                "Transfer request from "
                                        + userId
                                        + " to "
                                        + maskedAccount
                        )
        );

        try {

            log.info(
                    "Processing bank transfer. userId={}, sessionId={}",
                    userId,
                    sessionId
            );

            // Thực hiện nghiệp vụ chuyển tiền thực tế
            boolean success = true;

            if (success) {

                trace.output(
                        "Transfer completed successfully. "
                                + "from=" + userId
                                + ", to=" + maskedAccount
                );

                log.info(
                        "Bank transfer completed successfully. sessionId={}",
                        sessionId
                );

            } else {

                trace.output(
                        "Transfer failed. "
                                + "from=" + userId
                                + ", to=" + maskedAccount
                );

                log.warn(
                        "Bank transfer failed. sessionId={}",
                        sessionId
                );
            }

        } catch (Exception ex) {

            trace.output(
                    "Transfer failed due to internal error"
            );

            log.error(
                    "Bank transfer failed. sessionId={}",
                    sessionId,
                    ex
            );

            throw ex;
        }
    }

    private String maskUser(String user) {

        if (user == null || user.isBlank()) {
            return "UNKNOWN";
        }

        if (user.length() <= 2) {
            return "**";
        }

        return user.charAt(0)
                + "*".repeat(user.length() - 2)
                + user.charAt(user.length() - 1);
    }

    private String maskAccount(String account) {

        if (account == null || account.isBlank()) {
            return "********";
        }

        if (account.length() <= 4) {
            return "****";
        }

        return "*".repeat(account.length() - 4)
                + account.substring(account.length() - 4);
    }
}
```

---

# 7. Ví dụ dữ liệu trước và sau khi Masking

### Code cũ

```text
User Nguyễn Văn A chuyển tiền cho 0123456789 số tiền 5000000
```

Dữ liệu này chứa thông tin khách hàng và tài khoản ở dạng plain-text.

### Code mới

```text
User N**********A chuyển tiền cho ******6789
```

Trace không cần chứa số tiền chính xác nếu thông tin này không cần thiết cho việc debug.

Nếu nghiệp vụ bắt buộc phải theo dõi amount, nên cân nhắc:

* Chỉ lưu khoảng giá trị.
* Hash giá trị nếu cần đối chiếu.
* Hoặc lưu amount trong trường được kiểm soát quyền truy cập riêng.

---

# 8. Định danh User và Session

Sau khi refactor, mỗi trace có thể được liên kết với:

```text
userId
   |
   +---- sessionId
             |
             +---- bank-transfer trace
             +---- validation trace
             +---- transaction trace
```

Ví dụ:

```java
.userId(userId)
.sessionId(sessionId)
```

Điều này giúp đội ngũ vận hành có thể truy vấn:

* Toàn bộ trace của một user.
* Toàn bộ trace trong một session.
* Các request liên quan đến cùng một giao dịch.

---
