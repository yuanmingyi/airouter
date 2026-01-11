# Admin Usage API

Base path: `/api/v1/admin/usage`

Usage analytics and reporting for administrators.

## Table of Contents

- [List Usage](#1-list-usage)
- [Get Usage Stats](#2-get-usage-stats)
- [Search Users](#3-search-users)
- [Search API Keys](#4-search-api-keys)

---

## 1. List Usage

List usage records with filtering.

**Endpoint:** `GET /api/v1/admin/usage`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
| user_id | int | - | Filter by user ID |
| api_key_id | int | - | Filter by API key ID |
| account_id | int | - | Filter by account ID |
| group_id | int | - | Filter by group ID |
| model | string | - | Filter by model |
| start_date | string | - | Start date (ISO 8601) |
| end_date | string | - | End date (ISO 8601) |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "user_id": 1,
        "user_email": "user@example.com",
        "api_key_id": 1,
        "api_key_name": "Production Key",
        "account_id": 5,
        "account_name": "Claude Account 1",
        "request_id": "req_abc123",
        "model": "claude-3-sonnet-20240229",
        "group_id": 2,
        "group_name": "Claude Premium",
        "input_tokens": 100,
        "output_tokens": 200,
        "total_cost": 0.0045,
        "actual_cost": 0.0045,
        "stream": false,
        "duration_ms": 1500,
        "status": "success",
        "created_at": "2024-01-15T10:30:00Z"
      }
    ],
    "total": 10000,
    "page": 1,
    "page_size": 20,
    "summary": {
      "total_requests": 10000,
      "total_cost": 1000.0,
      "total_tokens": 1500000
    }
  }
}
```

---

## 2. Get Usage Stats

Get overall usage statistics.

**Endpoint:** `GET /api/v1/admin/usage/stats`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| start_date | string | - | Start date (ISO 8601) |
| end_date | string | - | End date (ISO 8601) |
| group_id | int | - | Filter by group |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "total_requests": 10000,
    "successful_requests": 9850,
    "failed_requests": 150,
    "total_input_tokens": 500000,
    "total_output_tokens": 1000000,
    "total_cost": 1000.0,
    "total_actual_cost": 950.0,
    "average_duration_ms": 1500,
    "model_breakdown": [
      {
        "model": "claude-3-sonnet-20240229",
        "requests": 6000,
        "tokens": 900000,
        "cost": 600.0,
        "percentage": 60.0
      },
      {
        "model": "claude-3-opus-20240229",
        "requests": 4000,
        "tokens": 600000,
        "cost": 400.0,
        "percentage": 40.0
      }
    ],
    "group_breakdown": [...],
    "user_breakdown": [...]
  }
}
```

---

## 3. Search Users

Search for users by email or username.

**Endpoint:** `GET /api/v1/admin/usage/search-users`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| q | string | Yes | Search query |
| limit | int | 10 | Max results |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "email": "user@example.com",
      "username": "johndoe",
      "status": "active",
      "total_requests": 500,
      "total_cost": 25.0
    },
    {
      "id": 2,
      "email": "john@example.com",
      "username": "johnsmith",
      "status": "active",
      "total_requests": 300,
      "total_cost": 15.0
    }
  ]
}
```

---

## 4. Search API Keys

Search for API keys by name or key prefix.

**Endpoint:** `GET /api/v1/admin/usage/search-api-keys`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| q | string | Yes | Search query |
| limit | int | 10 | Max results |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "key": "sk-prod-abc...",
      "name": "Production Key",
      "user_id": 1,
      "user_email": "user@example.com",
      "status": "active",
      "total_requests": 500,
      "total_cost": 25.0
    }
  ]
}
```

---

## Examples

### cURL Examples

```bash
# List usage with filters
curl -X GET "http://localhost:8080/api/v1/admin/usage?user_id=1&start_date=2024-01-01T00:00:00Z" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get usage stats
curl -X GET "http://localhost:8080/api/v1/admin/usage/stats?start_date=2024-01-01T00:00:00Z&end_date=2024-01-31T23:59:59Z" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Search users
curl -X GET "http://localhost:8080/api/v1/admin/usage/search-users?q=john&limit=10" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Search API keys
curl -X GET "http://localhost:8080/api/v1/admin/usage/search-api-keys?q=prod&limit=10" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Dashboard](./dashboard.md) - Dashboard statistics
- [User Management](./users.md) - User operations
