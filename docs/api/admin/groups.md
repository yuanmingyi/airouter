# Admin Group Management API

Base path: `/api/v1/admin/groups`

Group configuration and management for administrators.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/admin/groups` | List groups | Admin JWT |
| GET | `/api/v1/admin/groups/all` | Get all groups | Admin JWT |
| GET | `/api/v1/admin/groups/:id` | Get group by ID | Admin JWT |
| POST | `/api/v1/admin/groups` | Create group | Admin JWT |
| PUT | `/api/v1/admin/groups/:id` | Update group | Admin JWT |
| DELETE | `/api/v1/admin/groups/:id` | Delete group | Admin JWT |
| GET | `/api/v1/admin/groups/:id/stats` | Get group stats | Admin JWT |
| GET | `/api/v1/admin/groups/:id/api-keys` | Get group API keys | Admin JWT |

---

## Table of Contents

- [List Groups](#1-list-groups)
- [Get All Groups](#2-get-all-groups)
- [Get Group by ID](#3-get-group-by-id)
- [Create Group](#4-create-group)
- [Update Group](#5-update-group)
- [Delete Group](#6-delete-group)
- [Get Group Stats](#7-get-group-stats)
- [Get Group API Keys](#8-get-group-api-keys)

---

## 1. List Groups

List groups with pagination.

**Endpoint:** `GET /api/v1/admin/groups`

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
        "name": "Claude Standard",
        "description": "Standard Claude API access",
        "platform": "claude",
        "rate_multiplier": 1.0,
        "is_exclusive": false,
        "status": "active",
        "subscription_type": "standard",
        "daily_limit_usd": 10.0,
        "weekly_limit_usd": 50.0,
        "monthly_limit_usd": 200.0,
        "image_price_1k": 0.02,
        "image_price_2k": 0.04,
        "image_price_4k": 0.08,
        "claude_code_only": false,
        "account_count": 50,
        "api_key_count": 150,
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 5,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get All Groups

Get all groups without pagination.

**Endpoint:** `GET /api/v1/admin/groups/all`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "name": "Claude Standard",
      "platform": "claude",
      "status": "active"
    },
    {
      "id": 2,
      "name": "Claude Premium",
      "platform": "claude",
      "status": "active"
    }
  ]
}
```

---

## 3. Get Group by ID

Get detailed group information.

**Endpoint:** `GET /api/v1/admin/groups/:id`

**Authentication:** Admin JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | Group ID |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "name": "Claude Standard",
    "description": "Standard Claude API access",
    "platform": "claude",
    "rate_multiplier": 1.0,
    "is_exclusive": false,
    "status": "active",
    "subscription_type": "standard",
    "daily_limit_usd": 10.0,
    "weekly_limit_usd": 50.0,
    "monthly_limit_usd": 200.0,
    "image_price_1k": 0.02,
    "image_price_2k": 0.04,
    "image_price_4k": 0.08,
    "claude_code_only": false,
    "account_count": 50,
    "api_key_count": 150,
    "user_count": 100,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

---

## 4. Create Group

Create a new group.

**Endpoint:** `POST /api/v1/admin/groups`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "name": "Claude Premium",
  "description": "Premium Claude API access with higher limits",
  "platform": "claude",
  "rate_multiplier": 1.2,
  "is_exclusive": false,
  "subscription_type": "premium",
  "daily_limit_usd": 50.0,
  "weekly_limit_usd": 250.0,
  "monthly_limit_usd": 1000.0,
  "image_price_1k": 0.02,
  "image_price_2k": 0.04,
  "image_price_4k": 0.08,
  "claude_code_only": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Group name |
| description | string | No | Group description |
| platform | string | Yes | Platform (claude/openai/gemini/etc) |
| rate_multiplier | float | No | Billing rate multiplier |
| is_exclusive | boolean | No | Exclusive group flag |
| subscription_type | string | No | Subscription type |
| daily_limit_usd | float | No | Daily limit in USD |
| weekly_limit_usd | float | No | Weekly limit in USD |
| monthly_limit_usd | float | No | Monthly limit in USD |
| image_price_1k | float | No | 1K image generation price |
| image_price_2k | float | No | 2K image generation price |
| image_price_4k | float | No | 4K image generation price |
| claude_code_only | boolean | No | Restrict to Claude Code client |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Group created successfully",
  "data": {
    "id": 3,
    "name": "Claude Premium",
    "platform": "claude"
  }
}
```

---

## 5. Update Group

Update group information.

**Endpoint:** `PUT /api/v1/admin/groups/:id`

**Authentication:** Admin JWT

**Request Body:** Same as create group

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Group updated successfully"
}
```

---

## 6. Delete Group

Delete a group.

**Endpoint:** `DELETE /api/v1/admin/groups/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Group deleted successfully"
}
```

---

## 7. Get Group Stats

Get usage statistics for a group.

**Endpoint:** `GET /api/v1/admin/groups/:id/stats`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "group_id": 1,
    "group_name": "Claude Standard",
    "total_requests": 5000,
    "total_cost": 250.0,
    "total_tokens": 125000,
    "account_count": 50,
    "api_key_count": 150,
    "user_count": 100,
    "active_users": 75,
    "model_breakdown": [...]
  }
}
```

---

## 8. Get Group API Keys

Get all API keys assigned to a group.

**Endpoint:** `GET /api/v1/admin/groups/:id/api-keys`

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
        "user_id": 1,
        "user_email": "user@example.com",
        "key": "sk-abc123...",
        "name": "Production Key",
        "status": "active",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 150,
    "page": 1,
    "page_size": 20
  }
}
```

---

## Examples

### cURL Examples

```bash
# List groups
curl -X GET "http://localhost:8080/api/v1/admin/groups?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Create group
curl -X POST http://localhost:8080/api/v1/admin/groups \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Claude Premium",
    "platform": "claude",
    "rate_multiplier": 1.2,
    "daily_limit_usd": 50.0
  }'

# Get group stats
curl -X GET http://localhost:8080/api/v1/admin/groups/1/stats \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get group API keys
curl -X GET "http://localhost:8080/api/v1/admin/groups/1/api-keys?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Account Management](./accounts.md) - Account management
- [Subscription Management](./subscriptions.md) - Subscription administration
