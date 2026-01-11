# Admin Panel API

Base path: `/api/v1/admin`

Administrative endpoints for managing the Sub2API platform. All endpoints require **admin JWT authentication**.

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Modules](#modules)

---

## Overview

The Admin API provides comprehensive management capabilities for:

- **Dashboard** - Statistics and analytics
- **Users** - User management and operations
- **Groups** - Group configuration
- **Accounts** - AI service account management
- **OAuth** - OAuth flow management
- **Proxies** - Proxy configuration
- **Redeem Codes** - Promotional code generation
- **Promo Codes** - Registration promo management
- **Settings** - System configuration
- **System** - Updates and maintenance
- **Subscriptions** - Subscription administration
- **Usage** - Usage analytics
- **User Attributes** - Custom user fields

---

## Authentication

All admin endpoints require JWT authentication with admin role.

**Header:**
```
Authorization: Bearer <admin_jwt_token>
```

**Acquired via:** Admin login through `/api/v1/auth/login` with admin credentials

---

## Modules

### Dashboard
[Dashboard API](./dashboard.md) - Statistics, metrics, trends, and analytics

| Endpoint | Description |
|----------|-------------|
| `GET /dashboard/stats` | Get dashboard statistics |
| `GET /dashboard/realtime` | Get real-time metrics |
| `GET /dashboard/trend` | Get usage trends |
| `GET /dashboard/models` | Get model statistics |
| `GET /dashboard/api-keys-trend` | API key usage trends |
| `GET /dashboard/users-trend` | User usage trends |
| `POST /dashboard/users-usage` | Batch user usage |
| `POST /dashboard/api-keys-usage` | Batch API key usage |

---

### User Management
[User Management API](./users.md) - User CRUD operations and management

| Endpoint | Description |
|----------|-------------|
| `GET /users` | List users |
| `GET /users/:id` | Get user details |
| `POST /users` | Create user |
| `PUT /users/:id` | Update user |
| `DELETE /users/:id` | Delete user |
| `POST /users/:id/balance` | Update user balance |
| `GET /users/:id/api-keys` | Get user API keys |
| `GET /users/:id/usage` | Get user usage |
| `GET /users/:id/attributes` | Get user attributes |
| `PUT /users/:id/attributes` | Update user attributes |

---

### Group Management
[Group Management API](./groups.md) - Group configuration and management

| Endpoint | Description |
|----------|-------------|
| `GET /groups` | List groups |
| `GET /groups/all` | Get all groups (no pagination) |
| `GET /groups/:id` | Get group details |
| `POST /groups` | Create group |
| `PUT /groups/:id` | Update group |
| `DELETE /groups/:id` | Delete group |
| `GET /groups/:id/stats` | Get group statistics |
| `GET /groups/:id/api-keys` | Get group API keys |

---

### Account Management
[Account Management API](./accounts.md) - AI service account management

| Endpoint | Description |
|----------|-------------|
| `GET /accounts` | List accounts |
| `GET /accounts/:id` | Get account details |
| `POST /accounts` | Create account |
| `POST /accounts/sync/crs` | Sync from CRS |
| `PUT /accounts/:id` | Update account |
| `DELETE /accounts/:id` | Delete account |
| `POST /accounts/:id/test` | Test account |
| `POST /accounts/:id/refresh` | Refresh account credentials |
| `POST /accounts/:id/refresh-tier` | Refresh account tier |
| `GET /accounts/:id/stats` | Get account statistics |
| `POST /accounts/:id/clear-error` | Clear account error |
| `GET /accounts/:id/usage` | Get account usage |
| `GET /accounts/:id/today-stats` | Get today's statistics |
| `POST /accounts/:id/clear-rate-limit` | Clear rate limit |
| `POST /accounts/:id/schedulable` | Set schedulable status |
| `GET /accounts/:id/models` | Get available models |
| `POST /accounts/batch` | Batch create accounts |
| `POST /accounts/batch-update-credentials` | Batch update credentials |
| `POST /accounts/batch-refresh-tier` | Batch refresh tier |

---

### OAuth Management
[OAuth Management API](./oauth.md) - OAuth operations for all platforms

#### Claude OAuth
| Endpoint | Description |
|----------|-------------|
| `POST /accounts/generate-auth-url` | Generate OAuth URL |
| `POST /accounts/exchange-code` | Exchange OAuth code |
| `POST /accounts/cookie-auth` | Cookie authentication |

#### OpenAI OAuth
| Endpoint | Description |
|----------|-------------|
| `POST /openai/generate-auth-url` | Generate OAuth URL |
| `POST /openai/exchange-code` | Exchange OAuth code |
| `POST /openai/refresh-token` | Refresh OAuth token |
| `POST /openai/accounts/:id/refresh` | Refresh account token |
| `POST /openai/create-from-oauth` | Create account from OAuth |

#### Gemini OAuth
| Endpoint | Description |
|----------|-------------|
| `POST /gemini/oauth/auth-url` | Generate OAuth URL |
| `POST /gemini/oauth/exchange-code` | Exchange OAuth code |
| `GET /gemini/oauth/capabilities` | Get OAuth capabilities |

#### Antigravity OAuth
| Endpoint | Description |
|----------|-------------|
| `POST /antigravity/oauth/auth-url` | Generate OAuth URL |
| `POST /antigravity/oauth/exchange-code` | Exchange OAuth code |

---

### Proxy Management
[Proxy Management API](./proxies.md) - Proxy configuration and management

| Endpoint | Description |
|----------|-------------|
| `GET /proxies` | List proxies |
| `GET /proxies/all` | Get all proxies |
| `GET /proxies/:id` | Get proxy details |
| `POST /proxies` | Create proxy |
| `PUT /proxies/:id` | Update proxy |
| `DELETE /proxies/:id` | Delete proxy |
| `POST /proxies/:id/test` | Test proxy |
| `GET /proxies/:id/stats` | Get proxy statistics |
| `GET /proxies/:id/accounts` | Get proxy accounts |
| `POST /proxies/batch` | Batch create proxies |

---

### Redeem Codes
[Redeem Codes API](./redeem-codes.md) - Promotional code management

| Endpoint | Description |
|----------|-------------|
| `GET /redeem-codes` | List redeem codes |
| `GET /redeem-codes/stats` | Get redeem code statistics |
| `GET /redeem-codes/export` | Export redeem codes |
| `GET /redeem-codes/:id` | Get redeem code details |
| `POST /redeem-codes/generate` | Generate redeem codes |
| `DELETE /redeem-codes/:id` | Delete redeem code |
| `POST /redeem-codes/batch-delete` | Batch delete codes |
| `POST /redeem-codes/:id/expire` | Expire code |

---

### Promo Codes
[Promo Codes API](./promo-codes.md) - Registration promotional code management

| Endpoint | Description |
|----------|-------------|
| `GET /promo-codes` | List promo codes |
| `GET /promo-codes/:id` | Get promo code details |
| `POST /promo-codes` | Create promo code |
| `PUT /promo-codes/:id` | Update promo code |
| `DELETE /promo-codes/:id` | Delete promo code |
| `GET /promo-codes/:id/usages` | Get promo code usages |

---

### System Settings
[Settings API](./settings.md) - System configuration

| Endpoint | Description |
|----------|-------------|
| `GET /settings` | Get system settings |
| `PUT /settings` | Update system settings |
| `POST /settings/test-smtp` | Test SMTP configuration |
| `POST /settings/send-test-email` | Send test email |
| `GET /settings/admin-api-key` | Get admin API key |
| `POST /settings/admin-api-key/regenerate` | Regenerate admin API key |
| `DELETE /settings/admin-api-key` | Delete admin API key |

---

### System Management
[System API](./system.md) - System updates and maintenance

| Endpoint | Description |
|----------|-------------|
| `GET /system/version` | Get system version |
| `GET /system/check-updates` | Check for updates |
| `POST /system/update` | Perform system update |
| `POST /system/rollback` | Rollback update |
| `POST /system/restart` | Restart service |

---

### Subscription Management
[Subscriptions API](./subscriptions.md) - Subscription administration

| Endpoint | Description |
|----------|-------------|
| `GET /subscriptions` | List all subscriptions |
| `GET /subscriptions/:id` | Get subscription details |
| `GET /subscriptions/:id/progress` | Get subscription progress |
| `POST /subscriptions/assign` | Assign subscription |
| `POST /subscriptions/bulk-assign` | Bulk assign subscriptions |
| `POST /subscriptions/:id/extend` | Extend subscription |
| `DELETE /subscriptions/:id` | Revoke subscription |
| `GET /groups/:id/subscriptions` | List group subscriptions |
| `GET /users/:id/subscriptions` | List user subscriptions |

---

### Usage Management
[Usage API](./usage.md) - Usage analytics and reporting

| Endpoint | Description |
|----------|-------------|
| `GET /usage` | List usage records |
| `GET /usage/stats` | Get usage statistics |
| `GET /usage/search-users` | Search users |
| `GET /usage/search-api-keys` | Search API keys |

---

### User Attributes
[User Attributes API](./user-attributes.md) - Custom user field management

| Endpoint | Description |
|----------|-------------|
| `GET /user-attributes` | List attribute definitions |
| `POST /user-attributes` | Create attribute definition |
| `POST /user-attributes/batch` | Get batch user attributes |
| `PUT /user-attributes/reorder` | Reorder definitions |
| `PUT /user-attributes/:id` | Update definition |
| `DELETE /user-attributes/:id` | Delete definition |

---

## Quick Examples

### Get Dashboard Statistics
```bash
curl -X GET http://localhost:8080/api/v1/admin/dashboard/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

### Create User
```bash
curl -X POST http://localhost:8080/api/v1/admin/users \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "newuser@example.com",
    "password": "password123",
    "username": "newuser",
    "role": "user",
    "balance": 10.0
  }'
```

### Create Account
```bash
curl -X POST http://localhost:8080/api/v1/admin/accounts \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Claude Account 1",
    "platform": "claude",
    "type": "api_key",
    "credentials": {"api_key": "sk-ant-api03-..."},
    "concurrency": 5
  }'
```

### Generate Redeem Codes
```bash
curl -X POST http://localhost:8080/api/v1/admin/redeem-codes/generate \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "bonus",
    "value": 10.0,
    "count": 100,
    "validity_days": 30
  }'
```

---

## See Also

- [Common Reference](../common.md) - Authentication and response formats
- [User APIs](../index.md) - User-facing API documentation
- [Gateway API](../gateway.md) - AI service proxy endpoints
