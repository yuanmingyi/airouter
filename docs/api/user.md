# User Management API

Base path: `/api/v1/user`

User profile and settings management endpoints.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/user/profile` | Get user profile | JWT |
| POST | `/api/v1/user/change-password` | Change password | JWT |
| PUT | `/api/v1/user/profile` | Update profile | JWT |

---

## Table of Contents

- [Get User Profile](#1-get-user-profile)
- [Change Password](#2-change-password)
- [Update Profile](#3-update-profile)

---

## 1. Get User Profile

Get current user profile information.

**Endpoint:** `GET /api/v1/user/profile`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "username": "johndoe",
  "notes": "",
  "role": "user",
  "balance": 10.50,
  "concurrency": 5,
  "status": "active",
  "allowed_groups": [1, 2],
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "run_mode": "standard"
}
```

---

## 2. Change Password

Change user password.

**Endpoint:** `PUT /api/v1/user/password`

**Authentication:** JWT

**Request Body:**
```json
{
  "old_password": "current_password",
  "new_password": "new_password123"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| old_password | string | Yes | Current password |
| new_password | string | Yes | New password (min 6 characters) |

**Response (200 OK):**
```json
{
  "message": "Password changed successfully"
}
```

**Error Responses:**
- `400` - Invalid old password
- `422` - Validation failed

---

## 3. Update Profile

Update user profile information.

**Endpoint:** `PUT /api/v1/user`

**Authentication:** JWT

**Request Body:**
```json
{
  "username": "new_username"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| username | string | Yes | New display name |

**Response (200 OK):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "username": "new_username",
  "notes": "",
  "role": "user",
  "balance": 10.50,
  "concurrency": 5,
  "status": "active",
  "allowed_groups": [1, 2],
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-15T12:00:00Z"
}
```

---

## Examples

### cURL Examples

```bash
# Get profile
curl -X GET http://localhost:8080/api/v1/user/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Change password
curl -X PUT http://localhost:8080/api/v1/user/password \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "old_password": "current_pass",
    "new_password": "new_pass123"
  }'

# Update profile
curl -X PUT http://localhost:8080/api/v1/user \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username": "new_name"}'
```

### JavaScript Examples

```javascript
// Get profile
const getProfile = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/user/profile', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Change password
const changePassword = async (oldPassword, newPassword) => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/user/password', {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      old_password: oldPassword,
      new_password: newPassword
    })
  });
  return await response.json();
};

// Update profile
const updateProfile = async (username) => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/user', {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ username })
  });
  return await response.json();
};
```

---

## See Also

- [Authentication API](./authentication.md) - Login and registration
- [API Keys API](./api-keys.md) - Manage your API keys
- [Usage API](./usage.md) - View usage statistics
