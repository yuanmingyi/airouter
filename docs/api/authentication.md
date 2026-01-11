# Authentication API

Base path: `/api/v1/auth`

User authentication and authorization endpoints.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | User registration | None |
| POST | `/api/v1/auth/login` | User login | None |
| POST | `/api/v1/auth/send-verify-code` | Send email verification code | None |
| POST | `/api/v1/auth/validate-promo-code` | Validate promo code | None |
| GET | `/api/v1/auth/me` | Get current user | JWT |
| GET | `/api/v1/auth/oauth/linuxdo/start` | Start LinuxDo OAuth | None |
| GET | `/api/v1/auth/oauth/linuxdo/callback` | OAuth callback | None |

---

## Table of Contents

- [Register](#1-register)
- [Login](#2-login)
- [Send Verification Code](#3-send-verification-code)
- [Validate Promo Code](#4-validate-promo-code)
- [Get Current User](#5-get-current-user)
- [LinuxDo OAuth](#6-linuxdo-oauth)

---

## 1. Register

Register a new user account.

**Endpoint:** `POST /api/v1/auth/register`

**Authentication:** None

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "verify_code": "123456",
  "turnstile_token": "turnstile_captcha_token",
  "promo_code": "PROMO2024"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User email address (must be unique) |
| password | string | Yes | User password (min 6 characters) |
| verify_code | string | No* | Email verification code |
| turnstile_token | string | No* | Turnstile CAPTCHA token |
| promo_code | string | No | Registration promo code |

*Either `verify_code` or `turnstile_token` is required (depending on configuration).

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "username",
    "role": "user",
    "balance": 0.0,
    "concurrency": 5,
    "status": "active",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

**Error Responses:**
- `400` - Invalid input, email already exists
- `422` - Validation failed

---

## 2. Login

User login with email/password.

**Endpoint:** `POST /api/v1/auth/login`

**Authentication:** None

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "turnstile_token": "turnstile_captcha_token"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User email address |
| password | string | Yes | User password |
| turnstile_token | string | No | Turnstile CAPTCHA token |

**Response (200 OK):**
Same as register response

**Error Responses:**
- `400` - Invalid credentials
- `401` - Account disabled
- `422` - Validation failed

---

## 3. Send Verification Code

Send email verification code for registration.

**Endpoint:** `POST /api/v1/auth/send-verify-code`

**Authentication:** None

**Request Body:**
```json
{
  "email": "user@example.com",
  "turnstile_token": "turnstile_captcha_token"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | Email address to send code to |
| turnstile_token | string | Yes | Turnstile CAPTCHA token |

**Response (200 OK):**
```json
{
  "message": "Verification code sent successfully",
  "countdown": 60
}
```

---

## 4. Validate Promo Code

Validate a registration promo code before using it.

**Endpoint:** `POST /api/v1/auth/validate-promo-code`

**Authentication:** None

**Request Body:**
```json
{
  "code": "PROMO2024"
}
```

**Response (200 OK):**
```json
{
  "valid": true,
  "bonus_amount": 10.0,
  "description": "Welcome bonus - $10 credit"
}
```

---

## 5. Get Current User

Get current authenticated user information.

**Endpoint:** `GET /api/v1/auth/me`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "username": "username",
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

## 6. LinuxDo OAuth

### 6.1 Start OAuth Flow

Initiate LinuxDo Connect OAuth authentication.

**Endpoint:** `GET /api/v1/auth/oauth/linuxdo/start`

**Authentication:** None

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| redirect | string | No | Redirect URL after successful OAuth |

**Response:** Redirect to LinuxDo OAuth authorization page

---

### 6.2 OAuth Callback

Handle OAuth callback from LinuxDo.

**Endpoint:** `GET /api/v1/auth/oauth/linuxdo/callback`

**Authentication:** None

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| code | string | Yes | OAuth authorization code |
| state | string | Yes | OAuth state parameter |

**Response:** Fragment redirect with access token

---

## Examples

### cURL Examples

```bash
# Register
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "turnstile_token": "token_here"
  }'

# Login
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'

# Get current user
curl -X GET http://localhost:8080/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### JavaScript Examples

```javascript
// Register
const register = async (email, password) => {
  const response = await fetch('http://localhost:8080/api/v1/auth/register', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password })
  });
  return await response.json();
};

// Login
const login = async (email, password) => {
  const response = await fetch('http://localhost:8080/api/v1/auth/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password })
  });
  const data = await response.json();
  // Store token for future requests
  localStorage.setItem('token', data.access_token);
  return data;
};

// Get current user
const getCurrentUser = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/auth/me', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};
```

---

## See Also

- [User Management API](./user.md) - User profile management
- [API Keys API](./api-keys.md) - API key management
- [Common Reference](./common.md) - Authentication methods overview
