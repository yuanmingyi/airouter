# Admin User Management API

Base path: `/api/v1/admin/users`

User CRUD operations and management for administrators.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/admin/users` | List users | Admin JWT |
| GET | `/api/v1/admin/users/:id` | Get user by ID | Admin JWT |
| POST | `/api/v1/admin/users` | Create user | Admin JWT |
| PUT | `/api/v1/admin/users/:id` | Update user | Admin JWT |
| DELETE | `/api/v1/admin/users/:id` | Delete user | Admin JWT |
| PUT | `/api/v1/admin/users/:id/balance` | Update user balance | Admin JWT |
| GET | `/api/v1/admin/users/:id/api-keys` | Get user API keys | Admin JWT |
| GET | `/api/v1/admin/users/:id/usage` | Get user usage | Admin JWT |
| GET | `/api/v1/admin/users/:id/attributes` | Get user attributes | Admin JWT |
| PUT | `/api/v1/admin/users/:id/attributes` | Update user attributes | Admin JWT |

---

## Table of Contents

- [List Users](#1-list-users)
- [Get User by ID](#2-get-user-by-id)
- [Create User](#3-create-user)
- [Update User](#4-update-user)
- [Delete User](#5-delete-user)
- [Update User Balance](#6-update-user-balance)
- [Get User API Keys](#7-get-user-api-keys)
- [Get User Usage](#8-get-user-usage)
- [Get User Attributes](#9-get-user-attributes)
- [Update User Attributes](#10-update-user-attributes)

---

## 1. List Users

List users with filtering and pagination.

**Endpoint:** `GET /api/v1/admin/users`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |
| search | string | - | Search query (email/username) |
| status | string | - | Filter by status (active/disabled) |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "email": "user@example.com",
        "username": "johndoe",
        "role": "user",
        "balance": 10.50,
        "concurrency": 5,
        "status": "active",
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

## 2. Get User by ID

Get detailed user information including API keys and usage.

**Endpoint:** `GET /api/v1/admin/users/:id`

**Authentication:** Admin JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | User ID |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "email": "user@example.com",
    "username": "johndoe",
    "notes": "VIP user",
    "role": "user",
    "balance": 10.50,
    "concurrency": 5,
    "status": "active",
    "allowed_groups": [1, 2],
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "api_keys": [...],
    "subscriptions": [...],
    "usage_summary": {
      "total_requests": 500,
      "total_cost": 25.0
    }
  }
}
```

---

## 3. Create User

Create a new user account.

**Endpoint:** `POST /api/v1/admin/users`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "password": "password123",
  "username": "newuser",
  "role": "user",
  "balance": 10.0,
  "concurrency": 5,
  "notes": "New user account"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User email |
| password | string | Yes | User password (min 6 characters) |
| username | string | Yes | Display name |
| role | string | No | User role (user/admin) |
| balance | float | No | Initial balance |
| concurrency | int | No | Max concurrent requests |
| notes | string | No | Admin notes |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "User created successfully",
  "data": {
    "id": 2,
    "email": "newuser@example.com",
    "username": "newuser",
    "role": "user",
    "balance": 10.0,
    "status": "active"
  }
}
```

---

## 4. Update User

Update user information.

**Endpoint:** `PUT /api/v1/admin/users/:id`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "email": "updated@example.com",
  "username": "updated_name",
  "role": "user",
  "balance": 20.0,
  "concurrency": 10,
  "notes": "Updated notes",
  "status": "active"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "User updated successfully"
}
```

---

## 5. Delete User

Delete a user account (soft delete).

**Endpoint:** `DELETE /api/v1/admin/users/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "User deleted successfully"
}
```

---

## 6. Update User Balance

Add or deduct from user balance.

**Endpoint:** `POST /api/v1/admin/users/:id/balance`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "amount": 10.0,
  "type": "add",
  "notes": "Bonus payment"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| amount | float | Yes | Amount to add/deduct |
| type | string | Yes | Operation type (add/deduct) |
| notes | string | No | Transaction notes |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Balance updated successfully",
  "data": {
    "previous_balance": 10.0,
    "new_balance": 20.0,
    "amount": 10.0,
    "type": "add"
  }
}
```

---

## 7. Get User API Keys

Get all API keys belonging to a user.

**Endpoint:** `GET /api/v1/admin/users/:id/api-keys`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "key": "sk-abc123...",
      "name": "Production Key",
      "status": "active",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

---

## 8. Get User Usage

Get usage statistics for a user.

**Endpoint:** `GET /api/v1/admin/users/:id/usage`

**Authentication:** Admin JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| start_date | string | - | Start date (ISO 8601) |
| end_date | string | - | End date (ISO 8601) |
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [...],
    "total": 500,
    "summary": {
      "total_requests": 500,
      "total_cost": 25.0,
      "total_tokens": 25000
    }
  }
}
```

---

## 9. Get User Attributes

Get custom attributes for a user.

**Endpoint:** `GET /api/v1/admin/users/:id/attributes`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "user_id": 1,
    "attributes": {
      "company": "Acme Corp",
      "tier": "enterprise",
      "account_manager": "john.doe"
    }
  }
}
```

---

## 10. Update User Attributes

Update custom attributes for a user.

**Endpoint:** `PUT /api/v1/admin/users/:id/attributes`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "attributes": {
    "company": "Updated Corp",
    "tier": "premium",
    "account_manager": "jane.smith"
  }
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Attributes updated successfully"
}
```

---

## Examples

### cURL Examples

```bash
# List users
curl -X GET "http://localhost:8080/api/v1/admin/users?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Create user
curl -X POST http://localhost:8080/api/v1/admin/users \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "newuser@example.com",
    "password": "password123",
    "username": "newuser",
    "balance": 10.0
  }'

# Update user balance
curl -X POST http://localhost:8080/api/v1/admin/users/1/balance \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount": 10.0, "type": "add", "notes": "Refund"}'

# Get user usage
curl -X GET "http://localhost:8080/api/v1/admin/users/1/usage?start_date=2024-01-01T00:00:00Z" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Dashboard](./dashboard.md) - Dashboard statistics
- [User Attributes](./user-attributes.md) - Custom attribute management
