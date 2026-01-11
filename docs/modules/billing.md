# Billing & Usage Tracking Module

## Module Overview

Handles token counting, cost calculation, balance management, and subscription-based quota tracking for API usage.

---

## Billing Models

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| BILL-001 | Wallet-based prepaid system | P0 |
| BILL-002 | Subscription model with daily/weekly/monthly limits | P0 |
| BILL-003 | Hybrid model (wallet + subscription) | P1 |

### Wallet-Based Billing

**Features:**
- Prepaid wallet with USD balance
- Per-request cost deduction
- Real-time balance checking
- Automatic insufficient funds handling
- Balance top-up by admin

**Balance Calculation:**
```
New Balance = Current Balance - (Token Cost × Rate Multiplier)
```

### Subscription-Based Billing

**Features:**
- Daily/weekly/monthly spending limits
- Usage quota tracking
- Subscription expiration
- Group-specific limits
- Rollover configuration (optional)

**Usage Tracking:**
- Daily usage window: configurable start time
- Weekly usage window: configurable start day
- Monthly usage window: calendar day or anniversary

### Hybrid Model

**Features:**
- Subscription quota with wallet fallback
- Wallet charged after quota exhausted
- Configurable quota priority
- Separate billing per model type

---

## Usage Tracking

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| BILL-101 | Real-time token counting (input/output) | P0 |
| BILL-102 | Per-request cost calculation | P0 |
| BILL-103 | Usage cache for performance | P0 |
| BILL-104 | Billing circuit breaker pattern | P0 |
| BILL-105 | Image generation pricing (1K, 2K, 4K tokens) | P1 |

### Token Counting

#### Claude Token Counting
- Input tokens: Prompt tokens + cache creation tokens
- Output tokens: Completion tokens
- Cache read tokens: Prompt cache reads
- Cache write tokens: Cache creation (5min, 1hour)

#### OpenAI Token Counting
- Prompt tokens
- Completion tokens
- Cached tokens (supported models)

#### Gemini Token Counting
- Prompt tokens
- Candidate tokens (output)
- Cached content tokens

### Image Generation Pricing

| Resolution | Token Equivalent |
|------------|------------------|
| 1K (512×512) | 1,000 tokens |
| 2K (1024×1024) | 2,000 tokens |
| 4K (2048×2048) | 4,000 tokens |

**Pricing:** Based on token equivalent at group rate

### Cost Calculation

**Formula:**
```
Base Cost = (Input Tokens × Input Price) + (Output Tokens × Output Price)
           + (Cache Tokens × Cache Price)
Actual Cost = Base Cost × Group Rate Multiplier
```

**Rate Multiplier:**
- Applied per group
- Default: 1.0 (no markup)
- Range: 0.1 - 10.0

### Billing Circuit Breaker

**Purpose:** Prevent negative balances and usage of exhausted quotas

**Triggers:**
- Wallet balance below estimated cost
- Subscription quota exceeded
- Concurrent request limit reached

**Behavior:**
- Reject request before upstream call
- Return 402 Payment Required or 429 Too Many Requests
- Include reason and current balance/quota

---

## Pricing Management

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| BILL-201 | Remote price fetching with hash verification | P0 |
| BILL-202 | Local price caching with fallback | P0 |
| BILL-203 | Group-specific rate multipliers | P0 |
| BILL-204 | Automatic price updates (configurable interval) | P0 |
| BILL-205 | Model context window support | P1 |

### Price Data Source

**Remote Fetching:**
- URL: Configurable pricing endpoint
- Format: JSON with model prices
- Verification: SHA256 hash validation
- Interval: Every 1 hour (configurable)

**Fallback:**
- Embedded pricing data
- Loaded on startup
- Used if remote fetch fails

### Local Price Cache

**Cache Structure:**
```
pricing:models:{platform} -> JSON model prices
pricing:models:hash -> SHA256 hash
pricing:last_update -> Timestamp
```

**Cache Invalidation:**
- TTL: 1 hour (configurable)
- Manual refresh via admin API
- Auto-refresh on schedule

---

## Model Context Window

### Context Window Limits

| Model | Context Window |
|-------|----------------|
| Claude 3 Opus | 200K tokens |
| Claude 3 Sonnet | 200K tokens |
| Claude 3 Haiku | 200K tokens |
| GPT-4 Turbo | 128K tokens |
| GPT-4 | 8K/32K tokens |
| Gemini 1.5 Pro | 1M tokens |

**Validation:**
- Check token count against context window
- Reject requests exceeding limit
- Return 400 Bad Request with details

---

## Usage Log

### Log Entry Structure

Every request generates a usage log entry with:

| Field | Description |
|-------|-------------|
| request_id | Unique request identifier |
| user_id | User who made the request |
| api_key_id | API key used |
| account_id | Upstream account used |
| model | AI model requested |
| group_id | User's group |
| subscription_id | Active subscription (if applicable) |
| input_tokens | Input token count |
| output_tokens | Output token count |
| cache_creation_tokens | Cache creation tokens |
| cache_read_tokens | Cache read tokens |
| total_cost | Original cost before multiplier |
| actual_cost | Final cost after multiplier |
| rate_multiplier | Applied multiplier |
| duration_ms | Request duration |
| status | success/failed |

---

## API Endpoints

See [Usage Tracking API](../api/usage.md) for endpoint details.

---

## See Also

- [Gateway Module](./gateway.md) - Token counting integration
- [User Management Module](./user-management.md) - Balance management
- [Subscription Management](../api/admin/subscriptions.md) - Subscription administration
