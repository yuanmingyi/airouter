# Group Management Module

## Module Overview

Manages user groups that define which AI service accounts and pricing rules apply to users.

---

## Group Configuration

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GRP-001 | Create and manage user groups | P0 |
| GRP-002 | Group-specific rate multipliers | P0 |
| GRP-003 | Platform assignment per group | P0 |
| GRP-004 | Subscription limits per group | P0 |
| GRP-005 | Image generation pricing per group | P1 |

### Group Properties

| Property | Type | Description |
|----------|------|-------------|
| id | Long | Primary key |
| name | String | Group name (unique) |
| description | Text | Group description |
| rate_multiplier | Decimal | Billing rate multiplier |
| platform | Enum | AI platform assignment |
| subscription_type | Enum | Billing type |
| daily_limit_usd | Decimal | Daily spending limit |
| weekly_limit_usd | Decimal | Weekly spending limit |
| monthly_limit_usd | Decimal | Monthly spending limit |
| is_exclusive | Boolean | Exclusive group flag |
| claude_code_only | Boolean | Restrict to Claude Code |
| fallback_group_id | Long | Fallback group reference |

### Platform Assignment

Each group is assigned to a single AI platform:
- **anthropic** - Claude models
- **openai** - GPT models
- **gemini** - Gemini models
- **antigravity** - Antigravity platform
- **kimi** - Kimi models
- **minimax** - MiniMax models

### Subscription Types

| Type | Description |
|------|-------------|
| standard | Balance-based billing (wallet) |
| subscription | Quota-based billing (limits) |

---

## Group Features

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| GRP-101 | Claude Code client restriction | P1 |
| GRP-102 | Fallback group for non-compliant clients | P2 |
| GRP-103 | Exclusive group flags | P2 |
| GRP-104 | Hybrid scheduling mode (Antigravity) | P2 |

### Client Restrictions

**Claude Code Only:**
- Restricts group to Claude Code client
- Validates User-Agent header
- Returns 403 for other clients
- Useful for compliance

### Fallback Groups

**Purpose:** Provide alternative routing for specific scenarios

**Use Cases:**
- Non-compliant clients
- Unsupported model versions
- Geographic restrictions
- A/B testing

**Configuration:**
- Primary group → Fallback group
- Automatic fallback on error
- Manual selection by admin

### Exclusive Groups

**Behavior:**
- Users can only access one exclusive group
- Takes priority over non-exclusive groups
- Useful for dedicated accounts
- Requires explicit assignment

---

## Subscription Limits

### Limit Configuration

| Limit | Type | Description |
|-------|------|-------------|
| daily_limit_usd | Decimal | Maximum daily spend |
| weekly_limit_usd | Decimal | Maximum weekly spend |
| monthly_limit_usd | Decimal | Maximum monthly spend |

### Usage Tracking

**Window Types:**
- **Daily:** 24-hour rolling window
- **Weekly:** 7-day rolling window
- **Monthly:** Calendar month or anniversary

**Reset Behavior:**
- Automatic reset at window end
- Carried over to next window
- Configurable reset time/day

---

## Image Generation Pricing

### Resolution Pricing

| Resolution | Token Equivalent | Custom Pricing |
|------------|------------------|----------------|
| 1K (512×512) | 1,000 tokens | Optional |
| 2K (1024×1024) | 2,000 tokens | Optional |
| 4K (2048×2048) | 4,000 tokens | Optional |

**Pricing Strategy:**
- Default: Use token equivalent pricing
- Custom: Set per-resolution price
- Per-group configuration
- Applied to all image generation requests

---

## Rate Multipliers

### Multiplier Effect

**Formula:**
```
Final Cost = Base Cost × Rate Multiplier
```

**Use Cases:**
- Free tier: 1.0 (no markup)
- Standard tier: 1.2 (20% markup)
- Premium tier: 1.5 (50% markup)
- Enterprise: Custom pricing

**Multipliers:**
- Applied per group
- Affects all requests in group
- Visible in usage logs
- Can be changed in real-time

---

## API Endpoints

### Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/groups` | List groups |
| GET | `/api/v1/admin/groups/:id` | Get group details |
| POST | `/api/v1/admin/groups` | Create group |
| PUT | `/api/v1/admin/groups/:id` | Update group |
| DELETE | `/api/v1/admin/groups/:id` | Delete group |
| GET | `/api/v1/admin/groups/:id/stats` | Get group statistics |
| GET | `/api/v1/admin/groups/:id/api-keys` | Get group API keys |

See [Admin Group Management API](../api/admin/groups.md) for details.

---

## See Also

- [User Management Module](./user-management.md) - User-group associations
- [Account Management Module](./account-management.md) - Account-group mapping
- [Billing Module](./billing.md) - Rate multiplier application
