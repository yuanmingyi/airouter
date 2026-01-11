# Admin Account Management API

Base path: `/api/v1/admin/accounts`

AI service account management for administrators.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/admin/accounts` | List accounts | Admin JWT |
| GET | `/api/v1/admin/accounts/:id` | Get account by ID | Admin JWT |
| POST | `/api/v1/admin/accounts` | Create account | Admin JWT |
| POST | `/api/v1/admin/accounts/sync-from-crs` | Sync from CRS | Admin JWT |
| PUT | `/api/v1/admin/accounts/:id` | Update account | Admin JWT |
| DELETE | `/api/v1/admin/accounts/:id` | Delete account | Admin JWT |
| POST | `/api/v1/admin/accounts/:id/test` | Test account | Admin JWT |
| POST | `/api/v1/admin/accounts/:id/refresh` | Refresh account | Admin JWT |
| POST | `/api/v1/admin/accounts/:id/refresh-tier` | Refresh account tier | Admin JWT |
| GET | `/api/v1/admin/accounts/:id/stats` | Get account stats | Admin JWT |
| DELETE | `/api/v1/admin/accounts/:id/error` | Clear account error | Admin JWT |
| GET | `/api/v1/admin/accounts/:id/usage` | Get account usage | Admin JWT |

---

## Table of Contents

- [List Accounts](#1-list-accounts)
- [Get Account by ID](#2-get-account-by-id)
- [Create Account](#3-create-account)
- [Sync from CRS](#4-sync-from-crs)
- [Update Account](#5-update-account)
- [Delete Account](#6-delete-account)
- [Test Account](#7-test-account)
- [Refresh Account](#8-refresh-account)
- [Refresh Account Tier](#9-refresh-account-tier)
- [Get Account Stats](#10-get-account-stats)
- [Clear Account Error](#11-clear-account-error)
- [Get Account Usage](#12-get-account-usage)
- [Get Today's Stats](#13-get-todays-stats)
- [Clear Rate Limit](#14-clear-rate-limit)
- [Set Schedulable](#15-set-schedulable)
- [Get Available Models](#16-get-available-models)
- [Batch Operations](#17-batch-operations)

---

## 1. List Accounts

List accounts with filtering.

**Endpoint:** `GET /api/v1/admin/accounts`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
| platform | string | - | Filter by platform |
| status | string | - | Filter by status |
| group_id | int | - | Filter by group |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "name": "Claude Account 1",
        "platform": "claude",
        "type": "api_key",
        "status": "active",
        "priority": 1,
        "concurrency": 5,
        "group_id": 1,
        "group_name": "Claude Standard",
        "proxy_id": null,
        "proxy_name": null,
        "enabled": true,
        "schedulable": true,
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get Account by ID

Get detailed account information.

**Endpoint:** `GET /api/v1/admin/accounts/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "name": "Claude Account 1",
    "platform": "claude",
    "type": "api_key",
    "status": "active",
    "priority": 1,
    "concurrency": 5,
    "group_id": 1,
    "group_name": "Claude Standard",
    "proxy_id": null,
    "enabled": true,
    "schedulable": true,
    "extra": {
      "base_url": "https://api.anthropic.com"
    },
    "tier": "premium",
    "quota": {
      "type": "unlimited"
    },
    "last_used_at": "2024-01-15T10:30:00Z",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

---

## 3. Create Account

Create a new AI service account.

**Endpoint:** `POST /api/v1/admin/accounts`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "name": "Claude Account 1",
  "platform": "claude",
  "type": "api_key",
  "credentials": {
    "api_key": "sk-ant-api03-..."
  },
  "extra": {
    "base_url": "https://api.anthropic.com"
  },
  "proxy_id": null,
  "concurrency": 5,
  "priority": 1,
  "group_id": 1
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Account name |
| platform | string | Yes | Platform (claude/openai/gemini/etc) |
| type | string | Yes | Auth type (api_key/oauth/cookie) |
| credentials | object | Yes | Account credentials |
| extra | object | No | Extra configuration |
| proxy_id | int | No | Proxy ID |
| concurrency | int | No | Max concurrent requests |
| priority | int | No | Scheduling priority |
| group_id | int | No | Group assignment |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Account created successfully",
  "data": {
    "id": 1,
    "name": "Claude Account 1"
  }
}
```

---

## 4. Sync from CRS

Sync accounts from Claude Rapid Service.

**Endpoint:** `POST /api/v1/admin/accounts/sync/crs`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "crs_url": "https://crs.example.com",
  "crs_api_key": "crs_key_here"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Sync completed successfully",
  "data": {
    "synced": 10,
    "failed": 0,
    "skipped": 5
  }
}
```

---

## 5. Update Account

Update account information.

**Endpoint:** `PUT /api/v1/admin/accounts/:id`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "name": "Updated Name",
  "priority": 2,
  "concurrency": 10,
  "enabled": true,
  "schedulable": true,
  "group_id": 2
}
```

---

## 6. Delete Account

Delete an account.

**Endpoint:** `DELETE /api/v1/admin/accounts/:id`

**Authentication:** Admin JWT

---

## 7. Test Account

Test account connectivity.

**Endpoint:** `POST /api/v1/admin/accounts/:id/test`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "success": true,
    "message": "Account is working",
    "latency_ms": 150,
    "models": ["claude-3-sonnet-20240229"]
  }
}
```

---

## 8. Refresh Account

Refresh account credentials (OAuth token refresh).

**Endpoint:** `POST /api/v1/admin/accounts/:id/refresh`

**Authentication:** Admin JWT

---

## 9. Refresh Account Tier

Refresh account tier information.

**Endpoint:** `POST /api/v1/admin/accounts/:id/refresh-tier`

**Authentication:** Admin JWT

---

## 10. Get Account Stats

Get account usage statistics.

**Endpoint:** `GET /api/v1/admin/accounts/:id/stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "account_id": 1,
    "total_requests": 5000,
    "total_cost": 250.0,
    "total_tokens": 125000,
    "success_rate": 98.5,
    "average_latency_ms": 1500,
    "last_used_at": "2024-01-15T10:30:00Z"
  }
}
```

---

## 11. Clear Account Error

Clear account error state.

**Endpoint:** `POST /api/v1/admin/accounts/:id/clear-error`

**Authentication:** Admin JWT

---

## 12. Get Account Usage

Get account usage history.

**Endpoint:** `GET /api/v1/admin/accounts/:id/usage`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
| start_date | string | - | Start date |
| end_date | string | - | End date |

---

## 13. Get Today's Stats

Get today's statistics for an account.

**Endpoint:** `GET /api/v1/admin/accounts/:id/today-stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "requests": 100,
    "tokens": 25000,
    "cost": 12.5,
    "success_rate": 99.0
  }
}
```

---

## 14. Clear Rate Limit

Clear rate limit status.

**Endpoint:** `POST /api/v1/admin/accounts/:id/clear-rate-limit`

**Authentication:** Admin JWT

---

## 15. Set Schedulable

Set account schedulable status.

**Endpoint:** `POST /api/v1/admin/accounts/:id/schedulable`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "schedulable": true
}
```

---

## 16. Get Available Models

Get models available for an account.

**Endpoint:** `GET /api/v1/admin/accounts/:id/models`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    "claude-3-sonnet-20240229",
    "claude-3-opus-20240229",
    "claude-3-haiku-20240307"
  ]
}
```

---

## 17. Batch Operations

### Batch Create Accounts

**Endpoint:** `POST /api/v1/admin/accounts/batch`

**Request Body:**
```json
{
  "accounts": [
    {
      "name": "Account 1",
      "platform": "claude",
      "type": "api_key",
      "credentials": {"api_key": "..."}
    },
    {
      "name": "Account 2",
      "platform": "claude",
      "type": "api_key",
      "credentials": {"api_key": "..."}
    }
  ]
}
```

### Batch Update Credentials

**Endpoint:** `POST /api/v1/admin/accounts/batch-update-credentials`

### Batch Refresh Tier

**Endpoint:** `POST /api/v1/admin/accounts/batch-refresh-tier`

**Request Body:**
```json
{
  "account_ids": [1, 2, 3]
}
```

---

## Examples

### cURL Examples

```bash
# Create account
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

# Test account
curl -X POST http://localhost:8080/api/v1/admin/accounts/1/test \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get account stats
curl -X GET http://localhost:8080/api/v1/admin/accounts/1/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [OAuth Management](./oauth.md) - OAuth operations
- [Proxy Management](./proxies.md) - Proxy configuration
