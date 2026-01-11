# Admin Proxy Management API

Base path: `/api/v1/admin/proxies`

Proxy configuration and management for administrators.

## Table of Contents

- [List Proxies](#1-list-proxies)
- [Get All Proxies](#2-get-all-proxies)
- [Get Proxy by ID](#3-get-proxy-by-id)
- [Create Proxy](#4-create-proxy)
- [Update Proxy](#5-update-proxy)
- [Delete Proxy](#6-delete-proxy)
- [Test Proxy](#7-test-proxy)
- [Get Proxy Stats](#8-get-proxy-stats)
- [Get Proxy Accounts](#9-get-proxy-accounts)
- [Batch Create](#10-batch-create)

---

## 1. List Proxies

List proxies with pagination.

**Endpoint:** `GET /api/v1/admin/proxies`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "name": "Main Proxy",
        "protocol": "http",
        "host": "proxy.example.com",
        "port": 8080,
        "username": "user",
        "status": "active",
        "account_count": 50,
        "last_tested_at": "2024-01-15T10:30:00Z",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 10,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get All Proxies

Get all proxies without pagination.

**Endpoint:** `GET /api/v1/admin/proxies/all`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "name": "Main Proxy",
      "host": "proxy.example.com",
      "port": 8080
    }
  ]
}
```

---

## 3. Get Proxy by ID

Get detailed proxy information.

**Endpoint:** `GET /api/v1/admin/proxies/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "name": "Main Proxy",
    "protocol": "http",
    "host": "proxy.example.com",
    "port": 8080,
    "username": "user",
    "status": "active",
    "account_count": 50,
    "last_test_at": "2024-01-15T10:30:00Z",
    "test_latency_ms": 150,
    "test_success": true,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

---

## 4. Create Proxy

Create a new proxy.

**Endpoint:** `POST /api/v1/admin/proxies`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "name": "Main Proxy",
  "protocol": "http",
  "host": "proxy.example.com",
  "port": 8080,
  "username": "user",
  "password": "pass"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Proxy name |
| protocol | string | No | Protocol (http/https/socks5) |
| host | string | Yes | Proxy host |
| port | int | Yes | Proxy port |
| username | string | No | Proxy username |
| password | string | No | Proxy password |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Proxy created successfully",
  "data": {
    "id": 1,
    "name": "Main Proxy"
  }
}
```

---

## 5. Update Proxy

Update proxy information.

**Endpoint:** `PUT /api/v1/admin/proxies/:id`

**Authentication:** Admin JWT

**Request Body:** Same as create proxy

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Proxy updated successfully"
}
```

---

## 6. Delete Proxy

Delete a proxy.

**Endpoint:** `DELETE /api/v1/admin/proxies/:id`

**Authentication:** Admin JWT

---

## 7. Test Proxy

Test proxy connectivity.

**Endpoint:** `POST /api/v1/admin/proxies/:id/test`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "success": true,
    "latency_ms": 150,
    "message": "Proxy is working"
  }
}
```

---

## 8. Get Proxy Stats

Get proxy usage statistics.

**Endpoint:** `GET /api/v1/admin/proxies/:id/stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "proxy_id": 1,
    "account_count": 50,
    "total_requests": 50000,
    "total_bytes": 1073741824,
    "average_latency_ms": 150,
    "success_rate": 99.5
  }
}
```

---

## 9. Get Proxy Accounts

Get accounts using this proxy.

**Endpoint:** `GET /api/v1/admin/proxies/:id/accounts`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "name": "Claude Account 1",
      "platform": "claude"
    }
  ]
}
```

---

## 10. Batch Create

Create multiple proxies at once.

**Endpoint:** `POST /api/v1/admin/proxies/batch`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "proxies": [
    {
      "name": "Proxy 1",
      "host": "proxy1.example.com",
      "port": 8080
    },
    {
      "name": "Proxy 2",
      "host": "proxy2.example.com",
      "port": 8080
    }
  ]
}
```

---

## Examples

### cURL Examples

```bash
# Create proxy
curl -X POST http://localhost:8080/api/v1/admin/proxies \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Main Proxy",
    "protocol": "http",
    "host": "proxy.example.com",
    "port": 8080,
    "username": "user",
    "password": "pass"
  }'

# Test proxy
curl -X POST http://localhost:8080/api/v1/admin/proxies/1/test \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get proxy stats
curl -X GET http://localhost:8080/api/v1/admin/proxies/1/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Account Management](./accounts.md) - Account management
