# Usage Tracking API

Base path: `/api/v1/usage`

Usage statistics and history for user's API requests.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/usage` | List usage records | JWT |
| GET | `/api/v1/usage/:id` | Get usage by ID | JWT |
| GET | `/api/v1/usage/stats` | Get usage statistics | JWT |
| GET | `/api/v1/usage/dashboard` | Dashboard statistics | JWT |
| GET | `/api/v1/usage/dashboard/trend` | Dashboard trend | JWT |
| GET | `/api/v1/usage/dashboard/models` | Dashboard models | JWT |
| GET | `/api/v1/usage/api-keys` | API keys usage | JWT |

---

## Table of Contents

- [List Usage Records](#1-list-usage-records)
- [Get Usage by ID](#2-get-usage-by-id)
- [Get Usage Statistics](#3-get-usage-statistics)
- [Dashboard Statistics](#4-dashboard-statistics)
- [Dashboard Trend](#5-dashboard-trend)
- [Dashboard Models](#6-dashboard-models)
- [API Keys Usage](#7-api-keys-usage)

---

## 1. List Usage Records

List usage records with filtering and pagination.

**Endpoint:** `GET /api/v1/usage`

**Authentication:** JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page (max 100) |
| start_date | string | - | Filter by start date (ISO 8601) |
| end_date | string | - | Filter by end date (ISO 8601) |
| model | string | - | Filter by model name |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "user_id": 1,
        "api_key_id": 1,
        "account_id": 5,
        "request_id": "req_abc123",
        "model": "claude-3-sonnet-20240229",
        "group_id": 2,
        "subscription_id": null,
        "input_tokens": 100,
        "output_tokens": 200,
        "cache_creation_tokens": 0,
        "cache_read_tokens": 0,
        "input_cost": 0.0015,
        "output_cost": 0.003,
        "total_cost": 0.0045,
        "actual_cost": 0.0045,
        "rate_multiplier": 1.0,
        "billing_type": 1,
        "stream": false,
        "duration_ms": 1500,
        "created_at": "2024-01-15T10:30:00Z",
        "user": {
          "id": 1,
          "email": "user@example.com"
        },
        "api_key": {
          "id": 1,
          "name": "Production Key"
        },
        "account": {
          "id": 5,
          "name": "Claude Account 1"
        },
        "group": {
          "id": 2,
          "name": "Claude Premium"
        }
      }
    ],
    "total": 150,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get Usage by ID

Get details of a specific usage record.

**Endpoint:** `GET /api/v1/usage/:id`

**Authentication:** JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | Usage record ID |

**Response (200 OK):**
Same format as single item in list response

---

## 3. Get Usage Statistics

Get aggregated usage statistics for a date range.

**Endpoint:** `GET /api/v1/usage/stats`

**Authentication:** JWT

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_date | string | No | Start date (ISO 8601) |
| end_date | string | No | End date (ISO 8601) |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "total_requests": 500,
    "total_input_tokens": 50000,
    "total_output_tokens": 100000,
    "total_cost": 250.0,
    "model_breakdown": {
      "claude-3-sonnet-20240229": {
        "requests": 300,
        "input_tokens": 30000,
        "output_tokens": 60000,
        "cost": 150.0
      },
      "claude-3-opus-20240229": {
        "requests": 200,
        "input_tokens": 20000,
        "output_tokens": 40000,
        "cost": 100.0
      }
    }
  }
}
```

---

## 4. Dashboard Statistics

Get current user's dashboard statistics.

**Endpoint:** `GET /api/v1/usage/dashboard/stats`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "total_requests_today": 25,
    "total_tokens_today": 12500,
    "total_cost_today": 6.25,
    "models_usage": {
      "claude-3-sonnet-20240229": 7500,
      "claude-3-opus-20240229": 5000
    }
  }
}
```

---

## 5. Dashboard Trend

Get usage trend data over time.

**Endpoint:** `GET /api/v1/usage/dashboard/trend`

**Authentication:** JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| granularity | string | day | Time granularity (day/hour) |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "labels": ["2024-01-01", "2024-01-02", "2024-01-03"],
    "requests": [10, 15, 20],
    "tokens": [5000, 7500, 10000],
    "costs": [2.5, 3.75, 5.0]
  }
}
```

---

## 6. Dashboard Models

Get model usage breakdown for dashboard.

**Endpoint:** `GET /api/v1/usage/dashboard/models`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "model": "claude-3-sonnet-20240229",
      "requests": 300,
      "tokens": 75000,
      "cost": 150.0
    },
    {
      "model": "claude-3-opus-20240229",
      "requests": 200,
      "tokens": 50000,
      "cost": 100.0
    }
  ]
}
```

---

## 7. API Keys Usage

Get usage statistics for specific API keys.

**Endpoint:** `POST /api/v1/usage/dashboard/api-keys-usage`

**Authentication:** JWT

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
      "requests": 100,
      "tokens": 25000,
      "cost": 50.0
    },
    {
      "api_key_id": 2,
      "api_key_name": "Development Key",
      "requests": 50,
      "tokens": 12500,
      "cost": 25.0
    }
  ]
}
```

---

## Examples

### cURL Examples

```bash
# List usage records
curl -X GET "http://localhost:8080/api/v1/usage?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Filter by date range
curl -X GET "http://localhost:8080/api/v1/usage?start_date=2024-01-01T00:00:00Z&end_date=2024-01-31T23:59:59Z" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get usage statistics
curl -X GET "http://localhost:8080/api/v1/usage/stats?start_date=2024-01-01T00:00:00Z" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get dashboard stats
curl -X GET "http://localhost:8080/api/v1/usage/dashboard/stats" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get API key usage
curl -X POST http://localhost:8080/api/v1/usage/dashboard/api-keys-usage \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"api_key_ids": [1, 2, 3]}'
```

### JavaScript Examples

```javascript
// List usage records
const getUsageRecords = async (page = 1, filters = {}) => {
  const token = localStorage.getItem('token');
  const params = new URLSearchParams({ page, ...filters });
  const response = await fetch(`http://localhost:8080/api/v1/usage?${params}`, {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Get usage statistics
const getUsageStats = async (startDate, endDate) => {
  const token = localStorage.getItem('token');
  const params = new URLSearchParams();
  if (startDate) params.append('start_date', startDate);
  if (endDate) params.append('end_date', endDate);
  const response = await fetch(`http://localhost:8080/api/v1/usage/stats?${params}`, {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Get dashboard stats
const getDashboardStats = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/usage/dashboard/stats', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Get API key usage
const getApiKeyUsage = async (apiKeyIds) => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/usage/dashboard/api-keys-usage', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ api_key_ids: apiKeyIds })
  });
  return await response.json();
};
```

---

## See Also

- [API Keys API](./api-keys.md) - Manage API keys
- [Subscriptions API](./subscriptions.md) - Subscription progress
- [Gateway API](./gateway.md) - Making API requests
