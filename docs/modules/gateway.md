# Gateway & Proxy Module

## Module Overview

Core proxy functionality that routes API requests to upstream AI service providers, handling authentication, load balancing, and response streaming.

---

## API Compatibility

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GW-001 | Claude API compatibility (`/v1/messages`, `/v1/models`) | P0 |
| GW-002 | OpenAI API compatibility (chat, completions) | P0 |
| GW-003 | Gemini native API support | P0 |
| GW-004 | Antigravity dedicated routes | P1 |
| GW-005 | Streaming responses (SSE) | P0 |

### Supported APIs

#### Claude API
- `POST /v1/messages` - Create message
- `GET /v1/models` - List models
- Streaming via Server-Sent Events (SSE)
- Tool use support
- Image analysis support

#### OpenAI API
- `POST /v1/chat/completions` - Chat completion
- `POST /v1/completions` - Text completion
- `GET /v1/models` - List models
- Function calling support
- Streaming support

#### Gemini API
- `POST /v1beta/models/*:generateContent` - Generate content
- `POST /v1beta/models/*:streamGenerateContent` - Stream generation
- Native Gemini response format
- Multi-turn conversations

#### Antigravity API
- `POST /antigravity/v1/messages` - Claude-compatible endpoint
- `POST /antigravity/v1beta/models/*:generateContent` - Gemini-compatible
- Image generation support

---

## Request Routing & Scheduling

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GW-101 | Intelligent account selection algorithm | P0 |
| GW-102 | Sticky session support for conversation continuity | P0 |
| GW-103 | Account failover on failure | P0 |
| GW-104 | Load-based scheduling | P0 |
| GW-105 | Warmup request detection and handling | P2 |

### Scheduling Algorithm

#### Account Selection Flow
1. **Filter by Group**: Select accounts assigned to user's group
2. **Filter by Status**: Only active and schedulable accounts
3. **Filter by Platform**: Match requested AI platform
4. **Check Concurrency**: Respect per-account concurrency limits
5. **Apply Priority**: Sort by priority (lower value = higher priority)
6. **Check Sticky Session**: Prefer account with existing conversation
7. **Load Balancing**: Distribute load across available accounts

#### Sticky Session Strategy
- Hash-based session mapping: `hash(user_id, conversation_id)`
- Session affinity TTL: 30 minutes of inactivity
- Automatic fallback if preferred account unavailable
- Session aware failover

### Failover Handling
- Immediate retry on next available account
- Error classification (transient vs permanent)
- Account cooldown after repeated failures
- Circuit breaker pattern for failing accounts

---

## Connection Management

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GW-201 | HTTP/2 connection pooling | P0 |
| GW-202 | Configurable connection pool isolation (proxy/account/account_proxy) | P0 |
| GW-203 | Keep-alive connection management | P0 |
| GW-204 | Connection timeout configuration | P0 |
| GW-205 | Max idle connections per host | P0 |

### Connection Pool Configuration

| Setting | Description | Default |
|---------|-------------|---------|
| Max Idle Conns | Maximum idle connections per host | 100 |
| Max Idle Conns Per Host | Max idle connections per host | 10 |
| Idle Conn Timeout | Idle connection timeout | 90s |
| Connect Timeout | Connection establishment timeout | 30s |
| Response Header Timeout | First response timeout | 60s |

### Pool Isolation Levels
- **Global**: Single pool for all requests
- **Per Proxy**: Separate pool per proxy configuration
- **Per Account**: Separate pool per service account
- **Per Account+Proxy**: Most granular isolation

---

## Request/Response Processing

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GW-301 | Request header forwarding and filtering | P0 |
| GW-302 | Response header filtering (security) | P0 |
| GW-303 | Request body size limits (configurable, default 100MB) | P0 |
| GW-304 | SSE streaming with configurable line size limits | P0 |
| GW-305 | Upstream error body logging (truncated) | P1 |

### Request Processing

#### Header Handling
**Forwarded Headers:**
- `Content-Type`
- `User-Agent` (with gateway suffix)
- Platform-specific headers (e.g., `Anthropic-Version`)

**Filtered Headers:**
- `Authorization` (replaced with upstream credentials)
- `Host` (set to upstream host)
- Sensitive headers (security)

#### Request Validation
- Body size limit: 100MB (configurable)
- Content-Type validation
- Model name validation
- Request schema validation

### Response Processing

#### Header Filtering
**Removed Headers:**
- `Server` (upstream identity)
- `X-Request-ID` (upstream tracking)
- Rate limit headers (upstream limits)

**Added Headers:**
- `X-Request-ID` (gateway tracking)
- `X-Model` (model used)
- `X-Account-ID` (account used, admin only)

#### Streaming Support
- Server-Sent Events (SSE) streaming
- Line-by-line forwarding
- Max line size: 1MB (configurable)
- Chunked transfer encoding

### Error Handling
- Upstream error logging (truncated to 1KB)
- Error classification (4xx vs 5xx)
- Graceful degradation
- Account health updates

---

## Token Counting & Billing

### Token Counting Strategy
- **Input tokens**: Counted from request payload
- **Output tokens**: Counted from streaming response
- **Cache tokens**: Claude cache read/write tokens
- **Image tokens**: Calculated based on resolution

### Cost Calculation
1. Count tokens (input, output, cache)
2. Apply per-model pricing
3. Apply group rate multiplier
4. Record actual cost
5. Deduct from user balance or subscription quota

---

## API Endpoints

See [Gateway API Documentation](../api/gateway.md) for endpoint details.

---

## See Also

- [Account Management Module](./account-management.md) - Upstream account configuration
- [Billing Module](./billing.md) - Cost calculation and charging
- [Rate Limiting Module](./rate-limiting.md) - Concurrency control
