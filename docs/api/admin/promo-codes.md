# Admin Promo Codes API

Base path: `/api/v1/admin/promo-codes`

Registration promotional code management.

## Table of Contents

- [List Promo Codes](#1-list-promo-codes)
- [Get Promo Code by ID](#2-get-promo-code-by-id)
- [Create Promo Code](#3-create-promo-code)
- [Update Promo Code](#4-update-promo-code)
- [Delete Promo Code](#5-delete-promo-code)
- [Get Promo Code Usages](#6-get-promo-code-usages)

---

## 1. List Promo Codes

List all promo codes.

**Endpoint:** `GET /api/v1/admin/promo-codes`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
| status | string | - | Filter by status |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "code": "WELCOME2024",
        "bonus_amount": 5.0,
        "max_uses": 1000,
        "used_count": 250,
        "status": "active",
        "expires_at": "2024-12-31T23:59:59Z",
        "notes": "New user welcome bonus",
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

## 2. Get Promo Code by ID

Get detailed promo code information.

**Endpoint:** `GET /api/v1/admin/promo-codes/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "code": "WELCOME2024",
    "bonus_amount": 5.0,
    "max_uses": 1000,
    "used_count": 250,
    "status": "active",
    "expires_at": "2024-12-31T23:59:59Z",
    "notes": "New user welcome bonus",
    "created_at": "2024-01-01T00:00:00Z",
    "usages": [
      {
        "user_id": 1,
        "user_email": "user@example.com",
        "used_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

---

## 3. Create Promo Code

Create a new promo code.

**Endpoint:** `POST /api/v1/admin/promo-codes`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "code": "WELCOME2024",
  "bonus_amount": 5.0,
  "max_uses": 1000,
  "expires_at": "2024-12-31T23:59:59Z",
  "notes": "New user welcome bonus"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| code | string | Yes | Promo code (unique) |
| bonus_amount | float | Yes | Bonus amount |
| max_uses | int | No | Maximum uses (null = unlimited) |
| expires_at | string | No | Expiration date (ISO 8601) |
| notes | string | No | Admin notes |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Promo code created successfully",
  "data": {
    "id": 1,
    "code": "WELCOME2024"
  }
}
```

---

## 4. Update Promo Code

Update a promo code.

**Endpoint:** `PUT /api/v1/admin/promo-codes/:id`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "bonus_amount": 10.0,
  "max_uses": 2000,
  "status": "active",
  "expires_at": "2025-12-31T23:59:59Z",
  "notes": "Updated welcome bonus"
}
```

---

## 5. Delete Promo Code

Delete a promo code.

**Endpoint:** `DELETE /api/v1/admin/promo-codes/:id`

**Authentication:** Admin JWT

---

## 6. Get Promo Code Usages

Get usage history for a promo code.

**Endpoint:** `GET /api/v1/admin/promo-codes/:id/usages`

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
        "user_id": 1,
        "user_email": "user@example.com",
        "bonus_amount": 5.0,
        "used_at": "2024-01-15T10:30:00Z"
      }
    ],
    "total": 250,
    "page": 1,
    "page_size": 20
  }
}
```

---

## Examples

### cURL Examples

```bash
# Create promo code
curl -X POST http://localhost:8080/api/v1/admin/promo-codes \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "WELCOME2024",
    "bonus_amount": 5.0,
    "max_uses": 1000,
    "expires_at": "2024-12-31T23:59:59Z"
  }'

# List promo codes
curl -X GET "http://localhost:8080/api/v1/admin/promo-codes?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get promo code usages
curl -X GET "http://localhost:8080/api/v1/admin/promo-codes/1/usages?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Redeem Codes](./redeem-codes.md) - Redeem code management
