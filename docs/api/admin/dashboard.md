# Admin Dashboard API

Base path: `/api/v1/admin/dashboard`

Dashboard statistics, metrics, and analytics endpoints.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/admin/dashboard/stats` | Get dashboard stats | Admin JWT |
| GET | `/api/v1/admin/dashboard/realtime` | Get realtime metrics | Admin JWT |
| GET | `/api/v1/admin/dashboard/usage-trend` | Get usage trend | Admin JWT |
| GET | `/api/v1/admin/dashboard/model-stats` | Get model stats | Admin JWT |
| GET | `/api/v1/admin/dashboard/api-key-trend` | Get API key trend | Admin JWT |
| GET | `/api/v1/admin/dashboard/user-trend` | Get user trend | Admin JWT |
| POST | `/api/v1/admin/dashboard/batch-users-usage` | Batch users usage | Admin JWT |
| POST | `/api/v1/admin/dashboard/batch-api-keys-usage` | Batch API keys usage | Admin JWT |

---

## Table of Contents

- [Get Dashboard Stats](#1-get-dashboard-stats)
- [Get Realtime Metrics](#2-get-realtime-metrics)
- [Get Usage Trend](#3-get-usage-trend)
- [Get Model Stats](#4-get-model-stats)
- [Get API Key Trend](#5-get-api-key-trend)
- [Get User Trend](#6-get-user-trend)
- [Batch Users Usage](#7-batch-users-usage)
- [Batch API Keys Usage](#8-batch-api-keys-usage)

---

## 1. Get Dashboard Stats

Get comprehensive dashboard statistics.

**Endpoint:** `GET /api/v1/admin/dashboard/stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "total_users": 100,
    "today_new_users": 5,
    "active_users": 50,
    "total_api_keys": 200,
    "active_api_keys": 150,
    "total_accounts": 1000,
    "normal_accounts": 800,
    "error_accounts": 100,
    "ratelimit_accounts": 50,
    "overload_accounts": 50,
    "total_requests": 10000,
    "total_input_tokens": 1000000,
    "total_output_tokens": 2000000,
    "total_cost": 1000.0,
    "total_actual_cost": 950.0,
    "today_requests": 1000,
    "today_input_tokens": 100000,
    "today_output_tokens": 200000,
    "today_cost": 100.0,
    "today_actual_cost": 95.0,
    "average_duration_ms": 1500,
    "uptime": 86400,
    "rpm": 10,
    "tpm": 2000
  }
}
```

---

## 2. Get Realtime Metrics

Get current system metrics in real-time.

**Endpoint:** `GET /api/v1/admin/dashboard/realtime`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "active_requests": 15,
    "queue_length": 3,
    "active_accounts": 45,
    "cpu_usage": 25.5,
    "memory_usage": 512.0,
    "database_connections": 20,
    "redis_connections": 10
  }
}
```

---

## 3. Get Usage Trend

Get usage trend data over time.

**Endpoint:** `GET /api/v1/admin/dashboard/trend`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| start_date | string | - | Start date (ISO 8601) |
| end_date | string | - | End date (ISO 8601) |
| granularity | string | day | Time granularity (day/hour) |
| user_id | int | - | Filter by user ID |
| api_key_id | int | - | Filter by API key ID |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "labels": ["2024-01-01", "2024-01-02", "2024-01-03"],
    "requests": [1000, 1200, 1500],
    "tokens": [50000, 60000, 75000],
    "costs": [250.0, 300.0, 375.0],
    "users": [80, 85, 90],
    "api_keys": [150, 160, 170]
  }
}
```

---

## 4. Get Model Stats

Get usage statistics by model.

**Endpoint:** `GET /api/v1/admin/dashboard/models`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "model": "claude-3-sonnet-20240229",
      "requests": 5000,
      "input_tokens": 250000,
      "output_tokens": 500000,
      "cost": 500.0,
      "percentage": 50.0
    },
    {
      "model": "claude-3-opus-20240229",
      "requests": 3000,
      "input_tokens": 150000,
      "output_tokens": 300000,
      "cost": 300.0,
      "percentage": 30.0
    }
  ]
}
```

---

## 5. Get API Key Trend

Get usage trends for API keys.

**Endpoint:** `GET /api/v1/admin/dashboard/api-keys-trend`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "api_key_id": 1,
      "api_key_name": "Production Key",
      "requests": 500,
      "tokens": 25000,
      "cost": 125.0
    }
  ]
}
```

---

## 6. Get User Trend

Get usage trends for users.

**Endpoint:** `GET /api/v1/admin/dashboard/users-trend`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "user_id": 1,
      "user_email": "user@example.com",
      "requests": 100,
      "tokens": 5000,
      "cost": 25.0
    }
  ]
}
```

---

## 7. Batch Users Usage

Get usage statistics for multiple users.

**Endpoint:** `POST /api/v1/admin/dashboard/users-usage`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "user_ids": [1, 2, 3, 4, 5]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_ids | array | Yes | List of user IDs |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "user_id": 1,
      "user_email": "user1@example.com",
      "requests": 100,
      "tokens": 5000,
      "cost": 25.0
    },
    {
      "user_id": 2,
      "user_email": "user2@example.com",
      "requests": 200,
      "tokens": 10000,
      "cost": 50.0
    }
  ]
}
```

---

## 8. Batch API Keys Usage

Get usage statistics for multiple API keys.

**Endpoint:** `POST /api/v1/admin/dashboard/api-keys-usage`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "api_key_ids": [1, 2, 3]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| api_key_ids | array | Yes | List of API key IDs |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "api_key_id": 1,
      "api_key_name": "Production Key",
      "user_id": 1,
      "user_email": "user@example.com",
      "requests": 500,
      "tokens": 25000,
      "cost": 125.0
    }
  ]
}
```

---

## Examples

### cURL Examples

```bash
# Get dashboard stats
curl -X GET http://localhost:8080/api/v1/admin/dashboard/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get usage trend
curl -X GET "http://localhost:8080/api/v1/admin/dashboard/trend?start_date=2024-01-01T00:00:00Z&end_date=2024-01-31T23:59:59Z&granularity=day" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get model stats
curl -X GET http://localhost:8080/api/v1/admin/dashboard/models \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get batch users usage
curl -X POST http://localhost:8080/api/v1/admin/dashboard/users-usage \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_ids": [1, 2, 3]}'
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [User Management](./users.md) - User operations
- [Usage Management](./usage.md) - Detailed usage analytics
