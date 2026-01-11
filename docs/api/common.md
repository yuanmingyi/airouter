# Common API Reference

This document contains common information applicable to all API endpoints.

## Table of Contents

- [Authentication Methods](#authentication-methods)
- [Response Formats](#response-formats)
- [Error Handling](#error-handling)
- [Pagination](#pagination)
- [Rate Limiting](#rate-limiting)
- [Common Parameters](#common-parameters)

---

## Authentication Methods

### JWT Authentication

Used for user and admin endpoints.

**Header:**
```
Authorization: Bearer <jwt_token>
```

**Example:**
```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  http://localhost:8080/api/v1/auth/me
```

**Acquired via:** Login, Registration, or OAuth

---

### API Key Authentication

Used for gateway/proxy endpoints.

**Header:**
```
Authorization: Bearer <api_key>
```

**Example:**
```bash
curl -H "Authorization: Bearer sk-abc123def456..." \
  http://localhost:8080/v1/messages
```

---

### Google OAuth Authentication

Required for Gemini API endpoints (`/v1beta`).

**Header:**
```
Authorization: Bearer <google_oauth_token>
```

---

## Response Formats

### Success Response

**Single Object:**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "name": "Example"
  },
  "message": "Success"
}
```

**Array:**
```json
{
  "code": 0,
  "data": [
    { "id": 1, "name": "Item 1" },
    { "id": 2, "name": "Item 2" }
  ]
}
```

---

### Paginated Response

```json
{
  "code": 0,
  "data": {
    "items": [
      { "id": 1, "name": "Item 1" },
      { "id": 2, "name": "Item 2" }
    ],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| items | array | Array of items |
| total | int | Total number of items |
| page | int | Current page number |
| page_size | int | Items per page |

---

## Error Handling

### Error Response Format

```json
{
  "code": 400,
  "message": "Bad Request",
  "details": "Error details here"
}
```

| Field | Type | Description |
|-------|------|-------------|
| code | int | HTTP status code |
| message | string | Error message |
| details | string | Optional error details |

---

### Common HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | OK |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Missing or invalid authentication |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource does not exist |
| 409 | Conflict - Resource already exists |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error - Server error |
| 503 | Service Unavailable - Service temporarily unavailable |

---

### Common Error Codes

| Error | Description |
|-------|-------------|
| `invalid_credentials` | Invalid email or password |
| `invalid_token` | Invalid or expired JWT token |
| `invalid_api_key` | Invalid or inactive API key |
| `insufficient_balance` | Not enough balance to complete request |
| `rate_limit_exceeded` | Rate limit has been exceeded |
| `account_unavailable` | No accounts available for request |
| `concurrency_limit_exceeded` | Too many concurrent requests |

---

## Pagination

All list endpoints support pagination.

### Query Parameters

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| page | int | 1 | - | Page number (1-indexed) |
| page_size | int | 20 | 100 | Items per page |

### Example

```bash
curl "http://localhost:8080/api/v1/usage?page=2&page_size=50"
```

**Response:**
```json
{
  "code": 0,
  "data": {
    "items": [...],
    "total": 250,
    "page": 2,
    "page_size": 50
  }
}
```

---

## Rate Limiting

| Endpoint Type | Limit |
|---------------|-------|
| Authentication endpoints | 10 requests per minute per IP |
| API Gateway | Limited by user subscription/account |
| Admin Panel | No specific limit (subject to system performance) |

### Rate Limit Headers

Rate-limited responses include the following headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

---

## Common Parameters

### Date/Time Format

All date/time values use ISO 8601 format (UTC).

**Example:**
```
2024-01-01T00:00:00Z
```

### ID Parameters

Path parameters using `:id` refer to integer IDs.

**Example:**
```
GET /api/v1/keys/:id
GET /api/v1/admin/users/:id
```

### Boolean Values

Boolean values should be passed as JSON boolean types.

**Example:**
```json
{
  "enabled": true,
  "is_exclusive": false
}
```

---

## Common Request Headers

| Header | Description | Example |
|--------|-------------|---------|
| Authorization | Authentication token | `Bearer sk-abc123` |
| Content-Type | Request content type | `application/json` |
| Accept | Response content type | `application/json` |
| User-Agent | Client identifier | `MyApp/1.0` |

---

## Common Response Headers

| Header | Description |
|--------|-------------|
| Content-Type | Response content type (usually `application/json`) |
| X-Request-ID | Unique request identifier for debugging |
| X-Response-Time | Request processing time in milliseconds |

---

## Streaming Responses

Some endpoints support streaming via Server-Sent Events (SSE).

### Enabling Streaming

Set `stream: true` in the request body where supported.

**Example:**
```json
{
  "model": "claude-3-sonnet-20240229",
  "messages": [...],
  "stream": true
}
```

### Streaming Response Format

```
data: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": "Hello"}}

data: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": " world"}}

data: {"type": "message_stop"}
```

---

## SDK Examples

### cURL

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

### JavaScript (fetch)

```javascript
const response = await fetch('http://localhost:8080/api/v1/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'password123'
  })
});
const data = await response.json();
```

### Python (requests)

```python
import requests

response = requests.post('http://localhost:8080/api/v1/auth/login', json={
    'email': 'user@example.com',
    'password': 'password123'
})
data = response.json()
```

---

## System Endpoints

### Health Check

Check system health status.

**Endpoint:** `GET /health`

**Authentication:** None

**Response:**
```json
{
  "status": "ok"
}
```

---

### Setup Status

Check if system needs initial setup.

**Endpoint:** `GET /setup/status`

**Authentication:** None

**Response:**
```json
{
  "code": 0,
  "data": {
    "needs_setup": false,
    "step": "completed"
  }
}
```

---

## See Also

- [Authentication API](./authentication.md) - Complete authentication documentation
- [Gateway API](./gateway.md) - AI service proxy endpoints
- [Admin API](./admin/index.md) - Admin panel documentation
