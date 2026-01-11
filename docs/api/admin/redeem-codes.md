# Admin Redeem Codes API

Base path: `/api/v1/admin/redeem-codes`

Promotional code generation and management.

## Table of Contents

- [List Redeem Codes](#1-list-redeem-codes)
- [Get Redeem Code Stats](#2-get-redeem-code-stats)
- [Export Redeem Codes](#3-export-redeem-codes)
- [Get Redeem Code by ID](#4-get-redeem-code-by-id)
- [Generate Redeem Codes](#5-generate-redeem-codes)
- [Delete Redeem Code](#6-delete-redeem-code)
- [Batch Delete](#7-batch-delete)
- [Expire Code](#8-expire-code)

---

## 1. List Redeem Codes

List redeem codes with pagination.

**Endpoint:** `GET /api/v1/admin/redeem-codes`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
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
        "code": "WELCOME2024-ABC123",
        "type": "bonus",
        "value": 10.0,
        "status": "active",
        "group_id": 1,
        "group_name": "Claude Standard",
        "max_uses": 100,
        "used_count": 25,
        "valid_until": "2024-12-31T23:59:59Z",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 500,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get Redeem Code Stats

Get redeem code statistics.

**Endpoint:** `GET /api/v1/admin/redeem-codes/stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "total_codes": 500,
    "active_codes": 450,
    "expired_codes": 40,
    "fully_redeemed_codes": 10,
    "total_issued_value": 5000.0,
    "total_redeemed_value": 250.0
  }
}
```

---

## 3. Export Redeem Codes

Export redeem codes to file.

**Endpoint:** `GET /api/v1/admin/redeem-codes/export`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| format | string | csv | Export format (csv/json/xlsx) |
| status | string | - | Filter by status |

**Response:** File download

---

## 4. Get Redeem Code by ID

Get detailed redeem code information.

**Endpoint:** `GET /api/v1/admin/redeem-codes/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "code": "WELCOME2024-ABC123",
    "type": "bonus",
    "value": 10.0,
    "status": "active",
    "group_id": 1,
    "group_name": "Claude Standard",
    "max_uses": 100,
    "used_count": 25,
    "valid_until": "2024-12-31T23:59:59Z",
    "created_at": "2024-01-01T00:00:00Z",
    "redemptions": [
      {
        "user_id": 1,
        "user_email": "user@example.com",
        "redeemed_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

---

## 5. Generate Redeem Codes

Generate new redeem codes.

**Endpoint:** `POST /api/v1/admin/redeem-codes/generate`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "type": "bonus",
  "value": 10.0,
  "count": 100,
  "validity_days": 30,
  "max_uses": 1,
  "group_id": 1,
  "prefix": "WELCOME2024"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| type | string | Yes | Code type (bonus/trial/etc) |
| value | float | Yes | Bonus amount |
| count | int | Yes | Number of codes to generate |
| validity_days | int | No | Validity period in days |
| max_uses | int | No | Max uses per code |
| group_id | int | No | Assign to group |
| prefix | string | No | Code prefix |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Generated 100 codes successfully",
  "data": {
    "codes": [
      "WELCOME2024-ABC123",
      "WELCOME2024-DEF456"
    ],
    "count": 100
  }
}
```

---

## 6. Delete Redeem Code

Delete a redeem code.

**Endpoint:** `DELETE /api/v1/admin/redeem-codes/:id`

**Authentication:** Admin JWT

---

## 7. Batch Delete

Delete multiple redeem codes.

**Endpoint:** `POST /api/v1/admin/redeem-codes/batch-delete`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "ids": [1, 2, 3, 4, 5]
}
```

---

## 8. Expire Code

Manually expire a redeem code.

**Endpoint:** `POST /api/v1/admin/redeem-codes/:id/expire`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Code expired successfully"
}
```

---

## Examples

### cURL Examples

```bash
# Generate redeem codes
curl -X POST http://localhost:8080/api/v1/admin/redeem-codes/generate \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "bonus",
    "value": 10.0,
    "count": 100,
    "validity_days": 30,
    "prefix": "WELCOME2024"
  }'

# List redeem codes
curl -X GET "http://localhost:8080/api/v1/admin/redeem-codes?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Export redeem codes
curl -X GET "http://localhost:8080/api/v1/admin/redeem-codes/export?format=csv" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -o codes.csv

# Get stats
curl -X GET http://localhost:8080/api/v1/admin/redeem-codes/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Promo Codes](./promo-codes.md) - Registration promo codes
