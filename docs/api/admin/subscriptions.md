# Admin Subscription Management API

Base path: `/api/v1/admin/subscriptions`

Subscription administration for administrators.

## Table of Contents

- [List Subscriptions](#1-list-subscriptions)
- [Get Subscription by ID](#2-get-subscription-by-id)
- [Get Subscription Progress](#3-get-subscription-progress)
- [Assign Subscription](#4-assign-subscription)
- [Bulk Assign](#5-bulk-assign)
- [Extend Subscription](#6-extend-subscription)
- [Revoke Subscription](#7-revoke-subscription)
- [List by Group](#8-list-by-group)
- [List by User](#9-list-by-user)

---

## 1. List Subscriptions

List all subscriptions.

**Endpoint:** `GET /api/v1/admin/subscriptions`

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
        "user_id": 1,
        "user_email": "user@example.com",
        "group_id": 2,
        "group_name": "Claude Premium",
        "starts_at": "2024-01-01T00:00:00Z",
        "expires_at": "2024-12-31T23:59:59Z",
        "status": "active",
        "daily_usage": 15.50,
        "daily_limit": 50.0,
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get Subscription by ID

Get detailed subscription information.

**Endpoint:** `GET /api/v1/admin/subscriptions/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "user_id": 1,
    "user_email": "user@example.com",
    "group_id": 2,
    "group_name": "Claude Premium",
    "starts_at": "2024-01-01T00:00:00Z",
    "expires_at": "2024-12-31T23:59:59Z",
    "status": "active",
    "daily_limit_usd": 50.0,
    "weekly_limit_usd": 250.0,
    "monthly_limit_usd": 1000.0,
    "progress": {
      "daily_usage": 15.50,
      "weekly_usage": 80.25,
      "monthly_usage": 320.75
    },
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

---

## 3. Get Subscription Progress

Get usage progress for a subscription.

**Endpoint:** `GET /api/v1/admin/subscriptions/:id/progress`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "subscription_id": 1,
    "daily_usage": 15.50,
    "daily_limit": 50.0,
    "daily_remaining": 34.50,
    "daily_percentage": 31.0,
    "weekly_usage": 80.25,
    "weekly_limit": 250.0,
    "weekly_remaining": 169.75,
    "weekly_percentage": 32.1,
    "monthly_usage": 320.75,
    "monthly_limit": 1000.0,
    "monthly_remaining": 679.25,
    "monthly_percentage": 32.1
  }
}
```

---

## 4. Assign Subscription

Assign a subscription to a user.

**Endpoint:** `POST /api/v1/admin/subscriptions/assign`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "user_id": 1,
  "group_id": 2,
  "starts_at": "2024-01-01T00:00:00Z",
  "expires_at": "2024-12-31T23:59:59Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_id | int | Yes | User ID |
| group_id | int | Yes | Group ID |
| starts_at | string | Yes | Start date (ISO 8601) |
| expires_at | string | Yes | Expiration date (ISO 8601) |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Subscription assigned successfully",
  "data": {
    "id": 1,
    "user_id": 1,
    "group_id": 2
  }
}
```

---

## 5. Bulk Assign

Assign subscriptions to multiple users.

**Endpoint:** `POST /api/v1/admin/subscriptions/bulk-assign`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "user_ids": [1, 2, 3, 4, 5],
  "group_id": 2,
  "starts_at": "2024-01-01T00:00:00Z",
  "expires_at": "2024-12-31T23:59:59Z"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Assigned 5 subscriptions successfully",
  "data": {
    "assigned": 5,
    "failed": 0
  }
}
```

---

## 6. Extend Subscription

Extend a subscription.

**Endpoint:** `POST /api/v1/admin/subscriptions/:id/extend`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "days": 30,
  "notes": "Extension for loyalty reward"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| days | int | Yes | Days to extend |
| notes | string | No | Extension notes |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Subscription extended successfully",
  "data": {
    "previous_expires_at": "2024-12-31T23:59:59Z",
    "new_expires_at": "2025-01-30T23:59:59Z"
  }
}
```

---

## 7. Revoke Subscription

Revoke (delete) a subscription.

**Endpoint:** `DELETE /api/v1/admin/subscriptions/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Subscription revoked successfully"
}
```

---

## 8. List by Group

List subscriptions for a specific group.

**Endpoint:** `GET /api/v1/admin/groups/:id/subscriptions`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "user_email": "user@example.com",
      "status": "active",
      "expires_at": "2024-12-31T23:59:59Z"
    }
  ]
}
```

---

## 9. List by User

List subscriptions for a specific user.

**Endpoint:** `GET /api/v1/admin/users/:id/subscriptions`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "group_id": 2,
      "group_name": "Claude Premium",
      "status": "active",
      "starts_at": "2024-01-01T00:00:00Z",
      "expires_at": "2024-12-31T23:59:59Z"
    }
  ]
}
```

---

## Examples

### cURL Examples

```bash
# Assign subscription
curl -X POST http://localhost:8080/api/v1/admin/subscriptions/assign \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "group_id": 2,
    "starts_at": "2024-01-01T00:00:00Z",
    "expires_at": "2024-12-31T23:59:59Z"
  }'

# Extend subscription
curl -X POST http://localhost:8080/api/v1/admin/subscriptions/1/extend \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"days": 30}'

# Bulk assign
curl -X POST http://localhost:8080/api/v1/admin/subscriptions/bulk-assign \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "user_ids": [1, 2, 3],
    "group_id": 2,
    "starts_at": "2024-01-01T00:00:00Z",
    "expires_at": "2024-12-31T23:59:59Z"
  }'
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [User Management](./users.md) - User operations
- [Group Management](./groups.md) - Group configuration
