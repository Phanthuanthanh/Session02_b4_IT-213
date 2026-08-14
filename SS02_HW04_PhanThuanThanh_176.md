# Bài 4: Thực hành cấu hình — Cài đặt Hybrid AI Runtime

---

## 1. File `build.gradle`

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.3'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
    maven { url 'https://repo.spring.io/milestone' }
}

ext {
    set('springAiVersion', "1.0.0-M6")
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Spring AI Ollama Starter (Local AI Runtime)
    implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'
    
    // Spring AI OpenAI Starter (Dùng kết nối OpenRouter chuẩn OpenAI)
    implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}

tasks.named('test') {
    useJUnitPlatform()
}
```

---

## 2. Nội dung các file Properties

### 2.1. File `application.properties` (Cấu hình mặc định active profile local)
```properties
# Active profile mặc định khi khởi động ứng dụng
spring.profiles.active=local
```

### 2.2. File `application-local.properties` (Cấu hình kết nối Ollama Local)
```properties
# Endpoint của Ollama server chạy local
spring.ai.ollama.base-url=http://localhost:11434

# Model sử dụng trên Ollama
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

### 2.3. File `application-cloud.properties` (Cấu hình kết nối OpenRouter Cloud)
```properties
# Endpoint của OpenRouter (tương thích OpenAI standard)
spring.ai.openai.base-url=https://openrouter.ai/api/v1

# API Key đọc từ biến môi trường OPENROUTER_API_KEY (không hardcode)
spring.ai.openai.api-key=${OPENROUTER_API_KEY}

# Model chỉ định gọi qua OpenRouter
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

---

## 3. Cách chạy ứng dụng ở profile Cloud từ CLI

Để chạy ứng dụng với profile `cloud` và truyền API key an toàn qua biến môi trường từ dòng lệnh (CLI):

### Cách 1: Sử dụng Gradle Wrapper (`bootRun`)
- **Windows (PowerShell):**
  ```powershell
  $env:OPENROUTER_API_KEY="sk-or-v1-xxxxxxxxxxxx"
  ./gradlew bootRun --args='--spring.profiles.active=cloud'
  ```
- **Linux / macOS (Bash):**
  ```bash
  OPENROUTER_API_KEY="sk-or-v1-xxxxxxxxxxxx" ./gradlew bootRun --args='--spring.profiles.active=cloud'
  ```

### Cách 2: Sử dụng file JAR đóng gói (`java -jar`)
- **CLI chung:**
  ```bash
  java -jar app.jar --spring.profiles.active=cloud
  ```
  *(hoặc truyền dưới dạng JVM system property: `java -Dspring.profiles.active=cloud -jar app.jar`)*
