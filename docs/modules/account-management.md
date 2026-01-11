# Account Management Module

## Module Overview

Manages AI service provider accounts (Claude, OpenAI, Gemini, Kimi, MiniMax, Antigravity) used by the gateway to route API requests.

---

## AI Service Account CRUD

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| ACCT-001 | Create accounts with multiple auth types (API Key, OAuth, Cookie) | P0 |
| ACCT-002 | Update account credentials and configuration | P0 |
| ACCT-003 | Delete accounts with soft delete support | P0 |
| ACCT-004 | List/filter accounts by platform, status, group | P0 |
| ACCT-005 | Account health monitoring and status display | P0 |

### Supported Platforms

- **Anthropic Claude**: API Key, OAuth
- **OpenAI**: API Key, OAuth
- **Google Gemini**: OAuth (Code Assist + AI Studio)
- **Kimi**: API Key, OAuth
- **MiniMax**: API Key, OAuth
- **Antigravity**: OAuth

---

## Account Configuration

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| ACCT-101 | Per-account proxy configuration | P0 |
| ACCT-102 | Account priority assignment for scheduling | P0 |
| ACCT-103 | Account group assignment | P0 |
| ACCT-104 | Account expiration with auto-pause | P1 |
| ACCT-105 | Session window management (Claude Pro) | P2 |

### Account Properties

| Property | Type | Description |
|----------|------|-------------|
| name | string | Display name |
| platform | enum | AI service platform |
| type | enum | Auth type (oauth, setup-token, apikey) |
| credentials | JSON | Encrypted credentials |
| proxy_id | FK | Associated proxy |
| concurrency | int | Max concurrent requests |
| priority | int | Scheduling priority (lower = higher) |
| status | enum | active, disabled, error |
| schedulable | boolean | Available for scheduling |

---

## OAuth Account Management

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| ACCT-201 | OpenAI OAuth integration with token refresh | P0 |
| ACCT-202 | Gemini OAuth (Code Assist + AI Studio modes) | P0 |
| ACCT-203 | Antigravity OAuth integration | P1 |
| ACCT-204 | Automatic token refresh service | P0 |
| ACCT-205 | OAuth token rotation and caching | P0 |
| ACCT-206 | PKCE support for public OAuth clients | P1 |

### OAuth Features

#### Token Management
- Access token storage (encrypted)
- Refresh token handling
- Automatic token refresh before expiration
- Token rotation on refresh

#### OAuth Modes
- **Authorization Code Flow**: Standard server-side OAuth
- **PKCE**: For public/SPA clients
- **Device Code Flow**: For headless environments

---

## Account Health Monitoring

### Health Indicators

| Indicator | Description |
|-----------|-------------|
| Status | active, disabled, error |
| Last Used | Timestamp of last successful request |
| Error Message | Latest error details |
| Rate Limited | Rate limiting status |
| Overload Until | Recovery timestamp |

### Account States

| State | Description | Schedulable |
|-------|-------------|-------------|
| active | Healthy and available | Yes |
| disabled | Manually disabled | No |
| error | Error occurred | No |
| rate_limited | Rate limit exceeded | No |
| overloaded | Temporary overload | No |

---

## Account Scheduling

### Priority System
- Lower priority value = higher scheduling priority
- Range: 0-100, default 50
- Accounts sorted by priority within group

### Scheduling Constraints
- Concurrency limit per account
- Rate limiting respect
- Session window compliance
- Sticky session affinity

---

## Proxy Integration

### Proxy Types
- HTTP/HTTPS proxies
- SOCKS5 proxies
- Per-account proxy assignment
- Proxy health checking

### Proxy Configuration
| Property | Type | Description |
|----------|------|-------------|
| protocol | enum | http, https, socks5 |
| host | string | Proxy hostname |
| port | int | Proxy port |
| username | string | Auth username (optional) |
| password | string | Auth password (optional) |

---

## API Endpoints

See [Admin Account Management API](../api/admin/accounts.md) for endpoint details.

---

## See Also

- [Gateway Module](./gateway.md) - Request routing and scheduling
- [Group Management Module](./group-management.md) - Account group configuration
- [Proxy Management](../api/admin/proxies.md) - Proxy configuration API
