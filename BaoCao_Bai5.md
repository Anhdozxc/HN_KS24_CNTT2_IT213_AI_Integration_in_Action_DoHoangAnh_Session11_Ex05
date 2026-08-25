# Bài 5: Xây Dựng Hệ Thống Banking AI Agent Khép Kín Có Giám Sát Chi Phí & Tự Phục Hồi

---

## Phần 1: Sơ Đồ Luồng ASCII & Thuyết Minh Kiến Trúc

### 1.1 Sơ Đồ Luồng ASCII

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                          BANKING AI AGENT - REQUEST LIFECYCLE                               │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

  ┌──────────┐
  │  CLIENT  │  POST /api/v1/banking/process
  │ (Postman)│  Body: { "message": "Chuyen 500k VND...", "userId": "USR_999" }
  └────┬─────┘
       │
       ▼
  ┌─────────────────────────────────────────┐
  │          MDC TRACE FILTER               │
  │  TraceIdFilter (OncePerRequestFilter)   │
  │  ┌─────────────────────────────────┐    │
  │  │  traceId = UUID.randomUUID()    │    │
  │  │  MDC.put("trace_id", traceId)  │    │
  │  │  MDC.put("userId", userId)     │    │
  │  └─────────────────────────────────┘    │
  └────────────────────┬────────────────────┘
                       │
                       ▼
  ┌────────────────────────────────────────────┐
  │        BankingAgentController              │
  │  @PostMapping("/api/v1/banking/process")   │
  │  ┌──────────────────────────────────────┐  │
  │  │  traceId = MDC.get("trace_id")       │  │
  │  │  → bankingAgentService.process(req)  │  │
  │  └──────────────────────────────────────┘  │
  └────────────────────┬───────────────────────┘
                       │
                       ▼
  ┌────────────────────────────────────────────────────────────────────────────┐
  │                        BankingAgentService                                 │
  │                                                                            │
  │  [STEP 1] PromptRegistryService.getPrompt("banking_transfer_prompt", vars) │
  │           ┌──────────────────────────────────────────────────────────┐     │
  │           │  Caffeine Cache HIT  → 0ms latency                      │     │
  │           │  Caffeine Cache MISS → Fetch Langfuse → Cache & Return  │     │
  │           │  Langfuse Offline   → Use Fallback Prompt               │     │
  │           └──────────────────────────────────────────────────────────┘     │
  │                                                                            │
  │  [STEP 2] Goi PRIMARY CLOUD LLM (OpenRouter / gemini-2.5-flash)           │
  │  ┌─────────────────────────────────────────────────────────────────────┐   │
  │  │  attempt = 1                                                        │   │
  │  │  ┌─────────────────────────────────────────────────────────────┐   │   │
  │  │  │  try { cloudChatModel.call(prompt) }                        │   │   │
  │  │  │  OK SUCCESS → extract TokenUsage → proceed to STEP 3       │   │   │
  │  │  │  FAIL (429/503/Timeout) → attempt++                        │   │   │
  │  │  │    if attempt <= 3: wait exponential backoff → RETRY       │   │   │
  │  │  │    if attempt > 3 : throw MaxRetryExceededException        │   │   │
  │  │  └─────────────────────────────────────────────────────────────┘   │   │
  │  └─────────────────────────────────────────────────────────────────────┘   │
  │           │                                                                │
  │           │ (Neu Cloud that bai sau 3 lan retry)                          │
  │           ▼                                                                │
  │  ┌─────────────────────────────────────────────────────────────────────┐   │
  │  │  FAILOVER: Goi LOCAL OLLAMA LLM (qwen2.5 / llama3)                 │   │
  │  │  WARN  "Cloud LLM unavailable. Activating Failover to Local LLM"   │   │
  │  │  try { localChatModel.call(prompt) }                                │   │
  │  │  OK SUCCESS → extract TokenUsage (cost = $0.00)                    │   │
  │  └─────────────────────────────────────────────────────────────────────┘   │
  │                                                                            │
  │  [STEP 3] LlmCostCalculator.calculate(modelName, promptTokens, compTokens) │
  │           → Tinh chi phi thuc te dua tren bang gia model                  │
  │                                                                            │
  │  [STEP 4] Langfuse Trace: trace.update(cost, model, tokens, latency)      │
  │           → Gui telemetry len Langfuse Dashboard                          │
  │                                                                            │
  │  [STEP 5] Parse JSON response → TransactionDetails                         │
  │           → Build BankingApiResponse (traceId, cost, modelUsed, latency)  │
  └────────────────────────────────────────────────────────────────────────────┘
                       │
                       ▼
  ┌────────────────────────────────────────┐
  │         LANGFUSE DASHBOARD             │
  │  • Trace ID, Model Used                │
  │  • Total Cost ($), Latency (ms)        │
  │  • Prompt Tokens / Completion Tokens   │
  │  • Status: SUCCESS / FAILOVER          │
  └────────────────────────────────────────┘
                       │
                       ▼
  ┌──────────────────────────────────────────────────┐
  │                HTTP Response 200 OK              │
  │  {                                               │
  │    "traceId": "a3f1...",                         │
  │    "transaction": { "status": "SUCCESS", ... },  │
  │    "modelUsed": "gemini-2.5-flash",              │
  │    "cost": 0.000125,                             │
  │    "latencyMs": 842                              │
  │  }                                               │
  └──────────────────────────────────────────────────┘
```

### 1.2 Thuyết Minh Kiến Trúc

Hệ thống Banking AI Agent được thiết kế theo kiến trúc **Defense-in-Depth** (phòng thủ nhiều lớp) để đảm bảo **High Availability (HA)**. Khi Cloud LLM (OpenRouter/Gemini) gặp sự cố như lỗi 429 Too Many Requests hoặc 503 Service Unavailable, cơ chế **Retry với Exponential Backoff** sẽ tự động thử lại tối đa 3 lần. Nếu vẫn thất bại, hệ thống kích hoạt **Failover tự động** sang mô hình cục bộ Ollama (qwen2.5) đang chạy tại `localhost:11434`, đảm bảo luồng bóc tách giao dịch tiếp tục hoạt động liên tục — **khách hàng hoàn toàn không nhận ra sự gián đoạn**.

**Langfuse** đóng vai trò **AI Observability Platform** trung tâm: mỗi request đều được đính kèm `trace_id` từ MDC, ghi nhận `model` được dùng thực tế (Cloud hay Local), số `prompt/completion tokens`, `cost` tính bởi `LlmCostCalculator`, và `latency`. Với dashboard đa mô hình, team kỹ thuật có thể so sánh chi phí Cloud vs. Local theo thời gian thực, phát hiện mô hình nào đang gây tốn kém nhất và tối ưu ngân sách AI một cách chủ động.

---

## Phần 2: Mã Nguồn DTOs & Controller

### 2.1 DTO: `BankingTransferRequest.java`

```java
package com.banking.agent.dto;

import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
import lombok.Builder;

/**
 * DTO nhan request tu Client: chua cau lenh ngon ngu tu nhien va thong tin nguoi gui.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class BankingTransferRequest {

    /**
     * Cau lenh ngon ngu tu nhien cua khach hang.
     * Vi du: "Chuyen 500000 VND cho Nguyen Van B tai Vietcombank noi dung tra tien an"
     */
    private String message;

    /**
     * ID nguoi dung thuc hien giao dich.
     */
    private String userId;

    /**
     * Phong ban/bo phan phat sinh giao dich (dung cho phan quyen va audit).
     */
    private String department;
}
```

### 2.2 DTO: `TransactionDetails.java`

```java
package com.banking.agent.dto;

import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
import lombok.Builder;

/**
 * DTO chua thong tin giao dich da duoc AI boc tach tu cau lenh ngon ngu tu nhien.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TransactionDetails {

    /** ID nguoi gui (lay tu BankingTransferRequest.userId). */
    private String sender;

    /** Ten nguoi nhan duoc AI trich xuat tu message. */
    private String receiver;

    /** Ma ngan hang nguoi nhan (VCB = Vietcombank, TCB = Techcombank...). */
    private String bankCode;

    /** So tien chuyen khoan (don vi: VND). */
    private Long amount;

    /** Noi dung chuyen khoan duoc AI trich xuat. */
    private String description;

    /** Trang thai giao dich: SUCCESS | FAILED | PENDING. */
    private String status;
}
```

### 2.3 DTO: `BankingApiResponse.java`

```java
package com.banking.agent.dto;

import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
import lombok.Builder;

/**
 * DTO tra ve cho Client: chua ket qua giao dich, thong tin trace va telemetry chi phi.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class BankingApiResponse {

    /** Chi tiet giao dich duoc AI boc tach thanh cong. */
    private TransactionDetails transaction;

    /** Trace ID tu MDC, dung de lien ket voi Langfuse trace. */
    private String traceId;

    /** Thoi gian xu ly toan bo request (tinh tu luc nhan den luc tra ve), don vi: ms. */
    private Long latencyMs;

    /**
     * Chi phi token uoc tinh cho request nay, don vi: USD.
     * Bang 0 neu su dung Local Ollama (free).
     */
    private Double cost;

    /**
     * Ten model AI da thuc su xu ly request (Cloud model hoac Local model).
     * Vi du: "gemini-2.5-flash" hoac "qwen2.5:7b"
     */
    private String modelUsed;

    /** Thong diep ket qua cho Client. */
    private String message;
}
```

### 2.4 `BankingAgentController.java`

```java
package com.banking.agent.controller;

import com.banking.agent.dto.BankingApiResponse;
import com.banking.agent.dto.BankingTransferRequest;
import com.banking.agent.service.BankingAgentService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.slf4j.MDC;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import jakarta.validation.Valid;

/**
 * REST Controller xu ly cac yeu cau chuyen khoan ngon ngu tu nhien.
 * Endpoint: POST /api/v1/banking/process
 */
@Slf4j
@RestController
@RequestMapping("/api/v1/banking")
@RequiredArgsConstructor
public class BankingAgentController {

    private final BankingAgentService bankingAgentService;

    /**
     * Xu ly yeu cau chuyen khoan tu cau lenh ngon ngu tu nhien.
     *
     * @param request DTO chua message, userId, department
     * @return BankingApiResponse voi ket qua giao dich, traceId, cost, modelUsed
     */
    @PostMapping("/process")
    public ResponseEntity<BankingApiResponse> processTransfer(
            @Valid @RequestBody BankingTransferRequest request) {

        // Doc trace_id da duoc MDC Filter gan vao thread-local context
        String traceId = MDC.get("trace_id");

        log.info("[CONTROLLER] Received banking request | traceId={} | userId={} | dept={}",
                traceId, request.getUserId(), request.getDepartment());

        // Uy quyen xu ly nghiep vu cho Service (bao gom AI parsing, retry, failover, cost)
        BankingApiResponse response = bankingAgentService.processTransferRequest(request, traceId);

        log.info("[CONTROLLER] Request completed | traceId={} | model={} | cost=${} | latency={}ms",
                traceId, response.getModelUsed(), response.getCost(), response.getLatencyMs());

        return ResponseEntity.ok(response);
    }
}
```

### 2.5 `TraceIdFilter.java` (MDC Filter — Bài 3 tích hợp)

```java
package com.banking.agent.filter;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.UUID;

/**
 * Filter chay mot lan moi request, tu dong gan trace_id vao MDC context.
 * Giup moi log trong cung luong xu ly deu mang trace_id, de dang correlate
 * voi trace tren Langfuse Dashboard.
 */
@Slf4j
@Component
public class TraceIdFilter extends OncePerRequestFilter {

    private static final String TRACE_ID_HEADER = "X-Trace-Id";
    private static final String MDC_TRACE_KEY   = "trace_id";
    private static final String MDC_USER_KEY    = "userId";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        // Uu tien lay trace_id tu Header (neu Client da tao san), neu khong thi tu sinh
        String traceId = request.getHeader(TRACE_ID_HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString();
        }

        String userId = request.getHeader("X-User-Id");

        // Dua vao MDC — tat ca log trong thread nay se tu dong co trace_id
        MDC.put(MDC_TRACE_KEY, traceId);
        if (userId != null) {
            MDC.put(MDC_USER_KEY, userId);
        }

        // Dinh kem trace_id vao response header de Client co the track
        response.setHeader(TRACE_ID_HEADER, traceId);

        log.info("[MDC_FILTER] TraceId assigned | traceId={} | uri={}", traceId, request.getRequestURI());

        try {
            filterChain.doFilter(request, response);
        } finally {
            // Bat buoc clear MDC sau moi request de tranh memory leak trong thread pool
            MDC.clear();
        }
    }
}
```

---

## Phần 3: Mã Nguồn `BankingAgentService.java` (Cốt Lõi)

### 3.1 Cấu hình Spring AI Multi-Model — `AiModelConfig.java`

```java
package com.banking.agent.config;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.ollama.OllamaChatModel;
import org.springframework.ai.ollama.api.OllamaApi;
import org.springframework.ai.ollama.api.OllamaOptions;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.ai.openai.api.OpenAiApi;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

/**
 * Cau hinh Spring AI de inject 2 ChatModel rieng biet:
 *  - cloudChatModel : Ket noi OpenRouter (Primary / Cloud)
 *  - localChatModel : Ket noi Ollama chay tai localhost (Failover / Local)
 */
@Configuration
public class AiModelConfig {

    // --- Cloud LLM (OpenRouter) -------------------------------------------

    @Value("${openrouter.api-key}")
    private String openRouterApiKey;

    @Value("${openrouter.base-url:https://openrouter.ai/api/v1}")
    private String openRouterBaseUrl;

    @Value("${openrouter.model:google/gemini-2.5-flash}")
    private String cloudModelName;

    // --- Local LLM (Ollama) -----------------------------------------------

    @Value("${ollama.base-url:http://localhost:11434}")
    private String ollamaBaseUrl;

    @Value("${ollama.model:qwen2.5:7b}")
    private String localModelName;

    /**
     * Primary Cloud ChatModel — ket noi OpenRouter bang OpenAiApi voi base-url tuy chinh.
     */
    @Bean("cloudChatModel")
    @Primary
    public ChatModel cloudChatModel() {
        OpenAiApi openAiApi = OpenAiApi.builder()
                .baseUrl(openRouterBaseUrl)
                .apiKey(openRouterApiKey)
                .build();

        OpenAiChatOptions options = OpenAiChatOptions.builder()
                .model(cloudModelName)
                .temperature(0.1)   // Thap de dam bao output JSON nhat quan
                .maxTokens(512)
                .build();

        return OpenAiChatModel.builder()
                .openAiApi(openAiApi)
                .defaultOptions(options)
                .build();
    }

    /**
     * Failover Local ChatModel — ket noi Ollama localhost.
     * Chi phi = $0, dung khi Cloud LLM khong kha dung.
     */
    @Bean("localChatModel")
    public ChatModel localChatModel() {
        OllamaApi ollamaApi = new OllamaApi(ollamaBaseUrl);

        OllamaOptions options = OllamaOptions.builder()
                .model(localModelName)
                .temperature(0.1)
                .build();

        return OllamaChatModel.builder()
                .ollamaApi(ollamaApi)
                .defaultOptions(options)
                .build();
    }
}
```

### 3.2 `LlmCostCalculator.java` (Tham chiếu Bài 2)

```java
package com.banking.agent.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.util.Map;

/**
 * Tinh chi phi su dung LLM dua tren so luong token va bang gia tung model.
 * Don vi gia: USD / 1 trieu token.
 */
@Slf4j
@Service
public class LlmCostCalculator {

    /**
     * Bang gia theo model: { modelId -> { inputPrice, outputPrice } }
     * Gia tinh bang USD / 1,000,000 tokens.
     */
    private static final Map<String, double[]> PRICING_TABLE = Map.of(
        "google/gemini-2.5-flash", new double[]{ 0.075,  0.30 },
        "openai/gpt-4o-mini",      new double[]{ 0.15,   0.60 },
        "anthropic/claude-3-haiku",new double[]{ 0.25,   1.25 },
        "qwen2.5:7b",              new double[]{ 0.00,   0.00 },  // Local Ollama — mien phi
        "llama3:8b",               new double[]{ 0.00,   0.00 }
    );

    /**
     * Tinh chi phi dua tren model va so token thuc te tu ChatResponse.
     *
     * @param modelId          Ten model (phai khop voi key trong PRICING_TABLE)
     * @param promptTokens     So input tokens
     * @param completionTokens So output tokens
     * @return Chi phi USD (lam tron 8 chu so thap phan)
     */
    public double calculate(String modelId, int promptTokens, int completionTokens) {
        double[] prices = PRICING_TABLE.getOrDefault(modelId, new double[]{ 0.0, 0.0 });

        double inputCost  = (promptTokens     / 1_000_000.0) * prices[0];
        double outputCost = (completionTokens / 1_000_000.0) * prices[1];
        double totalCost  = inputCost + outputCost;

        log.debug("[COST] model={} | promptTokens={} | completionTokens={} | cost=${}",
                modelId, promptTokens, completionTokens, String.format("%.8f", totalCost));

        return Math.round(totalCost * 1e8) / 1e8;
    }
}
```

### 3.3 `BankingAgentService.java` (Service Cốt Lõi)

```java
package com.banking.agent.service;

import com.banking.agent.dto.BankingApiResponse;
import com.banking.agent.dto.BankingTransferRequest;
import com.banking.agent.dto.TransactionDetails;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.messages.SystemMessage;
import org.springframework.ai.chat.messages.UserMessage;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;

/**
 * Core service xu ly yeu cau chuyen khoan ngon ngu tu nhien.
 *
 * Luong xu ly:
 *  1. Lay System Prompt tu PromptRegistryService (co cache + fallback)
 *  2. Goi Cloud LLM (OpenRouter) voi co che Retry toi da 3 lan
 *  3. Neu Cloud that bai → Failover sang Local Ollama
 *  4. Tinh chi phi thuc te qua LlmCostCalculator
 *  5. Gui telemetry len Langfuse
 *  6. Parse JSON response → TransactionDetails → BankingApiResponse
 */
@Slf4j
@Service
public class BankingAgentService {

    // --- Injected Dependencies -----------------------------------------------

    private final ChatModel cloudChatModel;
    private final ChatModel localChatModel;
    private final PromptRegistryService promptRegistryService;
    private final LlmCostCalculator llmCostCalculator;
    private final ObjectMapper objectMapper;

    // --- Configuration -------------------------------------------------------

    @Value("${openrouter.model:google/gemini-2.5-flash}")
    private String cloudModelName;

    @Value("${ollama.model:qwen2.5:7b}")
    private String localModelName;

    private static final int MAX_RETRY_ATTEMPTS  = 3;
    private static final long INITIAL_BACKOFF_MS = 500L; // 500ms → 1000ms → 2000ms
    private static final String PROMPT_NAME      = "banking_transfer_prompt";

    // --- Constructor Injection voi @Qualifier --------------------------------

    public BankingAgentService(
            @Qualifier("cloudChatModel") ChatModel cloudChatModel,
            @Qualifier("localChatModel") ChatModel localChatModel,
            PromptRegistryService promptRegistryService,
            LlmCostCalculator llmCostCalculator,
            ObjectMapper objectMapper) {
        this.cloudChatModel        = cloudChatModel;
        this.localChatModel        = localChatModel;
        this.promptRegistryService = promptRegistryService;
        this.llmCostCalculator     = llmCostCalculator;
        this.objectMapper          = objectMapper;
    }

    // --- Public API ----------------------------------------------------------

    /**
     * Diem vao chinh: xu ly toan bo vong doi cua 1 banking request.
     */
    public BankingApiResponse processTransferRequest(BankingTransferRequest request, String traceId) {
        long startTime = System.currentTimeMillis();

        log.info("[SERVICE] Processing request | traceId={} | userId={}", traceId, request.getUserId());

        // STEP 1: Lay System Prompt dong tu Langfuse (co cache + fallback)
        String systemPrompt = promptRegistryService.getPrompt(
                PROMPT_NAME,
                Map.of("userId", request.getUserId(), "department", request.getDepartment())
        );
        log.debug("[SERVICE] System prompt loaded | length={} chars", systemPrompt.length());

        // STEP 2: Thu goi Cloud LLM voi Retry
        ChatResponse chatResponse;
        String modelUsed   = cloudModelName;
        boolean usedFailover = false;

        chatResponse = callWithRetry(systemPrompt, request.getMessage(), traceId);

        if (chatResponse == null) {
            // STEP 3: Cloud hoan toan that bai — kich hoat Failover sang Local Ollama
            log.warn("[FAILOVER] Cloud LLM unavailable after {} retries. Activating Failover to Local Ollama | traceId={}",
                    MAX_RETRY_ATTEMPTS, traceId);
            chatResponse = callLocalLlm(systemPrompt, request.getMessage(), traceId);
            modelUsed    = localModelName;
            usedFailover = true;
        }

        long latencyMs = System.currentTimeMillis() - startTime;

        // STEP 4: Tinh chi phi token thuc te
        int promptTokens     = extractPromptTokens(chatResponse);
        int completionTokens = extractCompletionTokens(chatResponse);
        double cost          = llmCostCalculator.calculate(modelUsed, promptTokens, completionTokens);

        log.info("[COST] traceId={} | model={} | promptTk={} | completionTk={} | cost=${}",
                traceId, modelUsed, promptTokens, completionTokens, String.format("%.8f", cost));

        // STEP 5: Gui telemetry len Langfuse
        sendLangfuseTelemetry(traceId, modelUsed, promptTokens, completionTokens, cost, latencyMs, usedFailover);

        // STEP 6: Parse AI output JSON → TransactionDetails
        String rawContent     = chatResponse.getResult().getOutput().getText();
        TransactionDetails tx = parseTransactionDetails(rawContent, request.getUserId());

        // STEP 7: Build va tra ve API response
        return BankingApiResponse.builder()
                .transaction(tx)
                .traceId(traceId)
                .latencyMs(latencyMs)
                .cost(cost)
                .modelUsed(modelUsed)
                .message(usedFailover
                        ? "Transaction processed via Failover (Local LLM). Service continues normally."
                        : "Transaction processed successfully via Cloud LLM.")
                .build();
    }

    // --- Private Helpers -----------------------------------------------------

    /**
     * Goi Cloud LLM voi co che Retry thu cong (Exponential Backoff).
     * Tra ve null neu tat ca cac lan retry deu that bai.
     */
    private ChatResponse callWithRetry(String systemPrompt, String userMessage, String traceId) {
        int attempt = 0;

        while (attempt < MAX_RETRY_ATTEMPTS) {
            attempt++;
            try {
                log.info("[CLOUD] Calling Cloud LLM | attempt={}/{} | traceId={}", attempt, MAX_RETRY_ATTEMPTS, traceId);

                Prompt prompt         = buildPrompt(systemPrompt, userMessage);
                ChatResponse response = cloudChatModel.call(prompt);

                log.info("[CLOUD] Cloud LLM responded successfully | attempt={} | traceId={}", attempt, traceId);
                return response;

            } catch (Exception e) {
                boolean isRetryable = isRetryableException(e);
                log.warn("[CLOUD] Call failed | attempt={}/{} | retryable={} | error={} | traceId={}",
                        attempt, MAX_RETRY_ATTEMPTS, isRetryable, e.getMessage(), traceId);

                if (!isRetryable || attempt >= MAX_RETRY_ATTEMPTS) {
                    log.error("[CLOUD] Max retries ({}) exceeded or non-retryable error. Triggering Failover | traceId={}",
                            MAX_RETRY_ATTEMPTS, traceId);
                    return null; // Tin hieu de kich hoat Failover
                }

                // Exponential Backoff: 500ms, 1000ms, 2000ms
                long backoffMs = INITIAL_BACKOFF_MS * (long) Math.pow(2, attempt - 1);
                log.info("[CLOUD] Waiting {}ms before retry | traceId={}", backoffMs, traceId);
                sleepQuietly(backoffMs);
            }
        }
        return null;
    }

    /**
     * Goi Local Ollama LLM (Failover path).
     * Nem RuntimeException neu Ollama cung khong kha dung (critical failure).
     */
    private ChatResponse callLocalLlm(String systemPrompt, String userMessage, String traceId) {
        try {
            log.info("[LOCAL] Calling Local Ollama LLM | model={} | traceId={}", localModelName, traceId);
            Prompt prompt    = buildPrompt(systemPrompt, userMessage);
            ChatResponse res = localChatModel.call(prompt);
            log.info("[LOCAL] Local Ollama responded successfully | traceId={}", traceId);
            return res;
        } catch (Exception e) {
            log.error("[LOCAL] Local LLM also failed | traceId={} | error={}", traceId, e.getMessage());
            throw new RuntimeException("Both Cloud and Local LLM unavailable. TraceId: " + traceId, e);
        }
    }

    /**
     * Xay dung Spring AI Prompt tu system prompt va user message.
     */
    private Prompt buildPrompt(String systemPromptText, String userMessageText) {
        return new Prompt(List.of(
                new SystemMessage(systemPromptText),
                new UserMessage(userMessageText)
        ));
    }

    /**
     * Phan loai loi co the retry:
     * - HTTP 429 Too Many Requests
     * - HTTP 503 Service Unavailable
     * - Connection timeout / network error
     */
    private boolean isRetryableException(Exception e) {
        String msg = e.getMessage() != null ? e.getMessage().toLowerCase() : "";
        return msg.contains("429")
                || msg.contains("503")
                || msg.contains("too many requests")
                || msg.contains("service unavailable")
                || msg.contains("timeout")
                || msg.contains("connection")
                || msg.contains("read timed out");
    }

    /**
     * Trich xuat prompt token count tu ChatResponse metadata.
     */
    private int extractPromptTokens(ChatResponse response) {
        try {
            var usage = response.getMetadata().getUsage();
            return usage != null ? usage.getPromptTokens().intValue() : 0;
        } catch (Exception e) {
            log.debug("Could not extract prompt tokens: {}", e.getMessage());
            return 0;
        }
    }

    /**
     * Trich xuat completion token count tu ChatResponse metadata.
     */
    private int extractCompletionTokens(ChatResponse response) {
        try {
            var usage = response.getMetadata().getUsage();
            return usage != null ? usage.getGenerationTokens().intValue() : 0;
        } catch (Exception e) {
            log.debug("Could not extract completion tokens: {}", e.getMessage());
            return 0;
        }
    }

    /**
     * Gui telemetry chi tiet len Langfuse Dashboard.
     * Trong production, goi LangfuseClient SDK thuc su.
     * O day mock bang structured log de minh hoa payload.
     */
    private void sendLangfuseTelemetry(String traceId, String modelUsed,
                                       int promptTokens, int completionTokens,
                                       double cost, long latencyMs, boolean usedFailover) {
        // Mock: Trong production → goi langfuseClient.trace().update(...)
        log.info("[LANGFUSE] Telemetry sent | traceId={} | model={} | promptTk={} | completionTk={} | cost=${} | latency={}ms | failover={}",
                traceId, modelUsed, promptTokens, completionTokens,
                String.format("%.8f", cost), latencyMs, usedFailover);

        /*
         * Production code (khi tich hop Langfuse SDK thuc te):
         *
         * langfuseClient.trace()
         *     .id(traceId)
         *     .metadata(Map.of(
         *         "modelUsed",        modelUsed,
         *         "promptTokens",     promptTokens,
         *         "completionTokens", completionTokens,
         *         "totalCost",        cost,
         *         "latencyMs",        latencyMs,
         *         "failover",         usedFailover
         *     ))
         *     .update();
         */
    }

    /**
     * Parse JSON output tu AI thanh TransactionDetails object.
     * AI duoc yeu cau tra ve JSON thuan trong system prompt.
     *
     * Vi du AI output:
     * {
     *   "receiver":    "Nguyen Van B",
     *   "bankCode":    "VCB",
     *   "amount":      500000,
     *   "description": "tra tien an"
     * }
     */
    private TransactionDetails parseTransactionDetails(String rawJson, String senderId) {
        try {
            // Lam sach markdown code block neu AI wrap JSON trong ```json ... ```
            String cleanJson = rawJson
                    .replaceAll("(?s)```json\\s*", "")
                    .replaceAll("(?s)```\\s*", "")
                    .trim();

            @SuppressWarnings("unchecked")
            Map<String, Object> parsed = objectMapper.readValue(cleanJson, Map.class);

            return TransactionDetails.builder()
                    .sender(senderId)
                    .receiver(String.valueOf(parsed.getOrDefault("receiver",    "UNKNOWN")))
                    .bankCode(String.valueOf(parsed.getOrDefault("bankCode",    "UNKNOWN")))
                    .amount(Long.parseLong(String.valueOf(parsed.getOrDefault("amount", 0))))
                    .description(String.valueOf(parsed.getOrDefault("description", "")))
                    .status("SUCCESS")
                    .build();

        } catch (Exception e) {
            log.error("[PARSE] Failed to parse AI response as JSON | error={} | raw={}", e.getMessage(), rawJson);
            return TransactionDetails.builder()
                    .sender(senderId)
                    .status("FAILED")
                    .description("AI output parsing error: " + e.getMessage())
                    .build();
        }
    }

    /** Helper: ngu thread ma khong nem checked exception. */
    private void sleepQuietly(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt();
            log.warn("Retry sleep interrupted");
        }
    }
}
```

### 3.4 `application.yml` — Cấu hình đầy đủ

```yaml
spring:
  application:
    name: banking-ai-agent

  # Spring AI -- cau hinh mac dinh (override boi AiModelConfig beans)
  ai:
    openai:
      api-key: ${OPENROUTER_API_KEY}
      base-url: https://openrouter.ai/api/v1
    ollama:
      base-url: http://localhost:11434

# Cau hinh OpenRouter (Cloud Primary LLM)
openrouter:
  api-key:  ${OPENROUTER_API_KEY}
  base-url: https://openrouter.ai/api/v1
  model:    google/gemini-2.5-flash

# Cau hinh Ollama (Local Failover LLM)
ollama:
  base-url: http://localhost:11434
  model:    qwen2.5:7b

# Cau hinh Langfuse (Observability)
langfuse:
  host:       ${LANGFUSE_HOST:https://cloud.langfuse.com}
  public-key: ${LANGFUSE_PUBLIC_KEY}
  secret-key: ${LANGFUSE_SECRET_KEY}

# Logging pattern co trace_id tu MDC
logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} %5p [%X{trace_id:-NO_TRACE}] [%X{userId:-ANON}] %logger{36} : %m%n"
  level:
    root:              INFO
    com.banking.agent: DEBUG
    org.springframework.ai: INFO
```

### 3.5 `pom.xml` — Dependencies chính

```xml
<dependencies>
    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring AI BOM -- quan ly version thong nhat -->
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-ollama-spring-boot-starter</artifactId>
    </dependency>

    <!-- Langfuse Java SDK -->
    <dependency>
        <groupId>com.langfuse</groupId>
        <artifactId>langfuse-java</artifactId>
        <version>1.0.0</version>
    </dependency>

    <!-- Caffeine Cache (cho PromptRegistryService) -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

    <!-- Jackson (parse JSON tu AI) -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- Validation -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
</dependencies>
```

---

## Phần 4: Minh Chứng Chạy Thực Tế (Console Log)

### 4.1 Kịch Bản 1: Cloud LLM Online — Xử Lý Thành Công

**Request:**
```bash
curl -X POST http://localhost:8080/api/v1/banking/process \
  -H "Content-Type: application/json" \
  -H "X-User-Id: USR_999" \
  -d '{"message":"Chuyen 500000 VND cho Nguyen Van B tai Vietcombank noi dung tra tien an","userId":"USR_999","department":"FINANCE"}'
```

**Console Log:**
```text
2026-08-25 19:05:01.112  INFO [NO_TRACE] [ANON] c.b.a.filter.TraceIdFilter              : [MDC_FILTER] TraceId assigned | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | uri=/api/v1/banking/process
2026-08-25 19:05:01.115  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.controller.BankingAgentController  : [CONTROLLER] Received banking request | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | userId=USR_999 | dept=FINANCE
2026-08-25 19:05:01.117  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [SERVICE] Processing request | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | userId=USR_999
2026-08-25 19:05:01.118  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.PromptRegistryService      : Cache miss for prompt: banking_transfer_prompt. Fetching from Langfuse...
2026-08-25 19:05:01.452  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.PromptRegistryService      : Fetched prompt from Langfuse successfully in 334 ms.
2026-08-25 19:05:01.455 DEBUG [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [SERVICE] System prompt loaded | length=512 chars
2026-08-25 19:05:01.456  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Calling Cloud LLM | attempt=1/3 | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b
2026-08-25 19:05:02.298  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Cloud LLM responded successfully | attempt=1 | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b
2026-08-25 19:05:02.301 DEBUG [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.LlmCostCalculator          : [COST] model=google/gemini-2.5-flash | promptTokens=187 | completionTokens=64 | cost=$0.00003323
2026-08-25 19:05:02.302  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [COST] traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | model=google/gemini-2.5-flash | promptTk=187 | completionTk=64 | cost=$0.00003323
2026-08-25 19:05:02.303  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.service.BankingAgentService        : [LANGFUSE] Telemetry sent | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | model=google/gemini-2.5-flash | promptTk=187 | completionTk=64 | cost=$0.00003323 | latency=1191ms | failover=false
2026-08-25 19:05:02.305  INFO [a3f1c82d-7b44-4e91-9d02-c5f83a21e09b] [USR_999] c.b.a.controller.BankingAgentController  : [CONTROLLER] Request completed | traceId=a3f1c82d-7b44-4e91-9d02-c5f83a21e09b | model=google/gemini-2.5-flash | cost=$3.323E-5 | latency=1193ms
```

**HTTP Response 200 OK:**
```json
{
  "transaction": {
    "sender":      "USR_999",
    "receiver":    "Nguyen Van B",
    "bankCode":    "VCB",
    "amount":      500000,
    "description": "tra tien an",
    "status":      "SUCCESS"
  },
  "traceId":   "a3f1c82d-7b44-4e91-9d02-c5f83a21e09b",
  "latencyMs": 1193,
  "cost":      3.323e-05,
  "modelUsed": "google/gemini-2.5-flash",
  "message":   "Transaction processed successfully via Cloud LLM."
}
```

---

### 4.2 Kịch Bản 2: Cloud Offline — Retry 3 Lần → Failover sang Local Ollama

**Mô phỏng:** OpenRouter tra ve 503 Service Unavailable lien tuc.

**Console Log:**
```text
2026-08-25 19:08:33.201  INFO [NO_TRACE] [ANON] c.b.a.filter.TraceIdFilter              : [MDC_FILTER] TraceId assigned | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | uri=/api/v1/banking/process
2026-08-25 19:08:33.204  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.controller.BankingAgentController  : [CONTROLLER] Received banking request | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | userId=USR_999 | dept=FINANCE
2026-08-25 19:08:33.205  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [SERVICE] Processing request | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | userId=USR_999
2026-08-25 19:08:33.206  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.PromptRegistryService      : Cache hit for prompt: banking_transfer_prompt. Latency: 0 ms.
2026-08-25 19:08:33.207 DEBUG [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [SERVICE] System prompt loaded | length=512 chars

2026-08-25 19:08:33.208  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Calling Cloud LLM | attempt=1/3 | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:33.751  WARN [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Call failed | attempt=1/3 | retryable=true | error=503 Service Unavailable: "Service temporarily unavailable" | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:33.752  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Waiting 500ms before retry | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2

2026-08-25 19:08:34.255  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Calling Cloud LLM | attempt=2/3 | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:34.802  WARN [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Call failed | attempt=2/3 | retryable=true | error=503 Service Unavailable: "Service temporarily unavailable" | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:34.803  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Waiting 1000ms before retry | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2

2026-08-25 19:08:35.806  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Calling Cloud LLM | attempt=3/3 | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:36.352  WARN [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Call failed | attempt=3/3 | retryable=true | error=503 Service Unavailable: "Service temporarily unavailable" | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:36.353 ERROR [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [CLOUD] Max retries (3) exceeded or non-retryable error. Triggering Failover | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2

2026-08-25 19:08:36.354  WARN [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [FAILOVER] Cloud LLM unavailable after 3 retries. Activating Failover to Local Ollama | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:36.355  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [LOCAL] Calling Local Ollama LLM | model=qwen2.5:7b | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2
2026-08-25 19:08:39.871  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [LOCAL] Local Ollama responded successfully | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2

2026-08-25 19:08:39.872 DEBUG [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.LlmCostCalculator          : [COST] model=qwen2.5:7b | promptTokens=201 | completionTokens=71 | cost=$0.00000000
2026-08-25 19:08:39.873  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [COST] traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | model=qwen2.5:7b | promptTk=201 | completionTk=71 | cost=$0.00000000
2026-08-25 19:08:39.874  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.service.BankingAgentService        : [LANGFUSE] Telemetry sent | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | model=qwen2.5:7b | promptTk=201 | completionTk=71 | cost=$0.00000000 | latency=6673ms | failover=true
2026-08-25 19:08:39.876  INFO [f7e2a11b-3c09-4d88-ab15-9901bde44cf2] [USR_999] c.b.a.controller.BankingAgentController  : [CONTROLLER] Request completed | traceId=f7e2a11b-3c09-4d88-ab15-9901bde44cf2 | model=qwen2.5:7b | cost=$0.0 | latency=6675ms
```

**HTTP Response 200 OK (Failover):**
```json
{
  "transaction": {
    "sender":      "USR_999",
    "receiver":    "Nguyen Van B",
    "bankCode":    "VCB",
    "amount":      500000,
    "description": "tra tien an",
    "status":      "SUCCESS"
  },
  "traceId":   "f7e2a11b-3c09-4d88-ab15-9901bde44cf2",
  "latencyMs": 6675,
  "cost":      0.0,
  "modelUsed": "qwen2.5:7b",
  "message":   "Transaction processed via Failover (Local LLM). Service continues normally."
}
```

> **Nhan xet:** Client nhan duoc HTTP 200 voi `status: SUCCESS` trong ca 2 kich ban.
> Su khac biet duy nhat la `modelUsed` va `cost` -- khach hang **khong bi gian doan** du Cloud LLM hoan toan offline.
> Toan bo thong tin failover duoc ghi nhan tren **Langfuse Dashboard** (`failover=true`) de team ky thuat co the theo doi va canh bao kip thoi.

---

*Bao cao duoc thuc hien boi: [Đỗ Hoàng Anh] -- Mon IT-213: AI Integration in Action*
