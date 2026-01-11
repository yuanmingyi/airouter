# API Keys Management API

Base path: `/api/v1/keys`

API key CRUD operations for accessing gateway endpoints.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/keys` | List API keys | JWT |
| GET | `/api/v1/keys/:id` | Get API key by ID | JWT |
| POST | `/api/v1/keys` | Create API key | JWT |
| PUT | `/api/v1/keys/:id` | Update API key | JWT |
| DELETE | `/api/v1/keys/:id` | Delete API key | JWT |
| GET | `/api/v1/keys/available-groups` | Get available groups | JWT |

---

## Table of Contents

- [List API Keys](#1-list-api-keys)
- [Get API Key by ID](#2-get-api-key-by-id)
- [Create API Key](#3-create-api-key)
- [Update API Key](#4-update-api-key)
- [Delete API Key](#5-delete-api-key)
- [Get Available Groups](#6-get-available-groups)

---

## 1. List API Keys

List all API keys belonging to the current user.

**Endpoint:** `GET /api/v1/keys`

**Authentication:** JWT

**Query Parameters:**
| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| page | int | 1 | - | Page number |
| page_size | int | 20 | 100 | Items per page |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "user_id": 1,
        "key": "sk-abc123...",
        "name": "Production Key",
        "group_id": 2,
        "status": "active",
        "ip_whitelist": ["192.168.1.1"],
        "ip_blacklist": [],
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-01T00:00:00Z"
      },
      {
        "id": 2,
        "user_id": 1,
        "key": "sk-def456...",
        "name": "Development Key",
        "group_id": null,
        "status": "active",
        "ip_whitelist": [],
        "ip_blacklist": [],
        "created_at": "2024-01-05T00:00:00Z",
        "updated_at": "2024-01-05T00:00:00Z"
      }
    ],
    "total": 2,
    "page": 1,
    "page_size": 20
  }
}
```

---

## 2. Get API Key by ID

Get details of a specific API key.

**Endpoint:** `GET /api/v1/keys/:id`

**Authentication:** JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | API key ID |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "user_id": 1,
    "key": "sk-abc123...",
    "name": "Production Key",
    "group_id": 2,
    "status": "active",
    "ip_whitelist": ["192.168.1.1"],
    "ip_blacklist": [],
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

---

## 3. Create API Key

Create a new API key for gateway access.

**Endpoint:** `POST /api/v1/keys`

**Authentication:** JWT

**Request Body:**
```json
{
  "name": "My API Key",
  "group_id": 2,
  "custom_key": "sk-custom-prefix",
  "ip_whitelist": ["192.168.1.1", "10.0.0.1"],
  "ip_blacklist": ["192.168.1.100"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Display name for the API key |
| group_id | int | No | Assign to a specific group |
| custom_key | string | No | Custom key value (must be unique) |
| ip_whitelist | array | No | Allowed IP addresses |
| ip_blacklist | array | No | Blocked IP addresses |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 3,
    "user_id": 1,
    "key": "sk-custom-prefix...",
    "name": "My API Key",
    "group_id": 2,
    "status": "active",
    "ip_whitelist": ["192.168.1.1", "10.0.0.1"],
    "ip_blacklist": ["192.168.1.100"],
    "created_at": "2024-01-15T00:00:00Z",
    "updated_at": "2024-01-15T00:00:00Z"
  }
}
```

---

## 4. Update API Key

Update an existing API key.

**Endpoint:** `PUT /api/v1/keys/:id`

**Authentication:** JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | API key ID |

**Request Body:**
```json
{
  "name": "Updated Key Name",
  "group_id": 1,
  "status": "active",
  "ip_whitelist": ["10.0.0.1"],
  "ip_blacklist": []
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | No | New display name |
| group_id | int | No | New group assignment |
| status | string | No | Status (active/inactive) |
| ip_whitelist | array | No | Updated IP whitelist |
| ip_blacklist | array | No | Updated IP blacklist |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "API key updated successfully"
}
```

---

## 5. Delete API Key

Delete an API key.

**Endpoint:** `DELETE /api/v1/keys/:id`

**Authentication:** JWT

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| id | int | API key ID |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "API key deleted successfully"
}
```

---

## 6. Get Available Groups

Get groups that the current user can assign API keys to.

**Endpoint:** `GET /api/v1/groups/available`

**Authentication:** JWT

**Response (200 OK):**
```json
[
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
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  },
  {
    "id": 2,
    "name": "Claude Premium",
    "description": "Premium Claude API access",
    "platform": "claude",
    "rate_multiplier": 1.2,
    "is_exclusive": false,
    "status": "active",
    "subscription_type": "premium",
    "daily_limit_usd": 50.0,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
]
```

---

## Examples

### cURL Examples

```bash
# List API keys
curl -X GET "http://localhost:8080/api/v1/keys?page=1&page_size=20" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Create API key
curl -X POST http://localhost:8080/api/v1/keys \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production Key",
    "group_id": 2
  }'

# Update API key
curl -X PUT http://localhost:8080/api/v1/keys/1 \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Name",
    "status": "active"
  }'

# Delete API key
curl -X DELETE http://localhost:8080/api/v1/keys/1 \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get available groups
curl -X GET http://localhost:8080/api/v1/groups/available \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### JavaScript Examples

```javascript
// List API keys
const listApiKeys = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/keys', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Create API key
const createApiKey = async (name, groupId) => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/keys', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ name, group_id: groupId })
  });
  return await response.json();
};

// Update API key
const updateApiKey = async (id, updates) => {
  const token = localStorage.getItem('token');
  const response = await fetch(`http://localhost:8080/api/v1/keys/${id}`, {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(updates)
  });
  return await response.json();
};

// Delete API key
const deleteApiKey = async (id) => {
  const token = localStorage.getItem('token');
  const response = await fetch(`http://localhost:8080/api/v1/keys/${id}`, {
    method: 'DELETE',
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};
```

### Using API Key for Gateway Requests

```bash
# Make a gateway request using the API key
curl -X POST http://localhost:8080/v1/messages \
  -H "Authorization: Bearer sk-abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-3-sonnet-20240229",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## See Also

- [Gateway API](./gateway.md) - Using API keys for gateway access
- [Groups API](./groups.md) - Group management
- [Authentication API](./authentication.md) - Getting JWT tokens
