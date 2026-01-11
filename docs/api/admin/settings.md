# Admin Settings API

Base path: `/api/v1/admin/settings`

System configuration and settings management.

## Table of Contents

- [Get Settings](#1-get-settings)
- [Update Settings](#2-update-settings)
- [Test SMTP](#3-test-smtp)
- [Send Test Email](#4-send-test-email)
- [Admin API Key Management](#5-admin-api-key-management)

---

## 1. Get Settings

Get all system settings.

**Endpoint:** `GET /api/v1/admin/settings`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "server": {
      "host": "0.0.0.0",
      "port": 8080,
      "mode": "release"
    },
    "smtp": {
      "enabled": true,
      "host": "smtp.example.com",
      "port": 587,
      "username": "user@example.com",
      "from": "noreply@example.com",
      "from_name": "Sub2API"
    },
    "turnstile": {
      "enabled": true,
      "site_key": "site_key_here",
      "required_in_release": false
    },
    "linuxdo_connect": {
      "enabled": false
    },
    "default": {
      "user_concurrency": 5,
      "user_balance": 0,
      "api_key_prefix": "sk-",
      "rate_multiplier": 1.0
    }
  }
}
```

---

## 2. Update Settings

Update system settings.

**Endpoint:** `PUT /api/v1/admin/settings`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "smtp": {
    "enabled": true,
    "host": "smtp.example.com",
    "port": 587,
    "username": "user@example.com",
    "password": "new_password",
    "from": "noreply@example.com"
  },
  "turnstile": {
    "enabled": true,
    "site_key": "new_site_key",
    "secret": "new_secret"
  },
  "default": {
    "user_concurrency": 10,
    "user_balance": 5.0
  }
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Settings updated successfully"
}
```

---

## 3. Test SMTP

Test SMTP configuration.

**Endpoint:** `POST /api/v1/admin/settings/test-smtp`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "host": "smtp.example.com",
  "port": 587,
  "username": "user@example.com",
  "password": "password"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "success": true,
    "message": "SMTP connection successful",
    "latency_ms": 150
  }
}
```

---

## 4. Send Test Email

Send a test email.

**Endpoint:** `POST /api/v1/admin/settings/send-test-email`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "to": "test@example.com",
  "subject": "Test Email",
  "body": "This is a test email from Sub2API"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Test email sent successfully"
}
```

---

## 5. Admin API Key Management

### Get Admin API Key

**Endpoint:** `GET /api/v1/admin/settings/admin-api-key`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "key": "sk-admin-abc123...",
    "created_at": "2024-01-01T00:00:00Z",
    "last_used_at": "2024-01-15T10:30:00Z"
  }
}
```

---

### Regenerate Admin API Key

**Endpoint:** `POST /api/v1/admin/settings/admin-api-key/regenerate`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Admin API key regenerated",
  "data": {
    "key": "sk-admin-new456..."
  }
}
```

---

### Delete Admin API Key

**Endpoint:** `DELETE /api/v1/admin/settings/admin-api-key`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Admin API key deleted"
}
```

---

## Examples

### cURL Examples

```bash
# Get settings
curl -X GET http://localhost:8080/api/v1/admin/settings \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Update SMTP settings
curl -X PUT http://localhost:8080/api/v1/admin/settings \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "smtp": {
      "enabled": true,
      "host": "smtp.example.com",
      "port": 587,
      "username": "user@example.com",
      "password": "password",
      "from": "noreply@example.com"
    }
  }'

# Test SMTP
curl -X POST http://localhost:8080/api/v1/admin/settings/test-smtp \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "smtp.example.com",
    "port": 587,
    "username": "user@example.com",
    "password": "password"
  }'

# Send test email
curl -X POST http://localhost:8080/api/v1/admin/settings/send-test-email \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "test@example.com",
    "subject": "Test Email"
  }'

# Regenerate admin API key
curl -X POST http://localhost:8080/api/v1/admin/settings/admin-api-key/regenerate \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [System API](./system.md) - System updates and maintenance
