# Admin OAuth Management API

OAuth operations for all supported platforms.

## Table of Contents

- [Claude OAuth](#claude-oauth)
- [OpenAI OAuth](#openai-oauth)
- [Gemini OAuth](#gemini-oauth)
- [Antigravity OAuth](#antigravity-oauth)

---

## Claude OAuth

### Generate Auth URL

**Endpoint:** `POST /api/v1/admin/accounts/generate-auth-url`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "platform": "claude",
  "frontend_redirect": "/callback"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "auth_url": "https://claude.ai/oauth/authorize?...",
    "state": "random_state_value"
  }
}
```

---

### Exchange Code

**Endpoint:** `POST /api/v1/admin/accounts/exchange-code`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "code": "oauth_authorization_code",
  "platform": "claude"
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "access_token": "access_token_here",
    "refresh_token": "refresh_token_here",
    "expires_at": "2024-01-15T10:30:00Z"
  }
}
```

---

### Cookie Auth

**Endpoint:** `POST /api/v1/admin/accounts/cookie-auth`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "cookies": "session=abc123;",
  "platform": "claude"
}
```

---

## OpenAI OAuth

### Generate Auth URL

**Endpoint:** `POST /api/v1/admin/openai/generate-auth-url`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "frontend_redirect": "/callback"
}
```

---

### Exchange Code

**Endpoint:** `POST /api/v1/admin/openai/exchange-code`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "code": "oauth_code",
  "redirect_uri": "http://localhost:8080/callback"
}
```

---

### Refresh Token

**Endpoint:** `POST /api/v1/admin/openai/refresh-token`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "refresh_token": "refresh_token_here"
}
```

---

### Refresh Account Token

**Endpoint:** `POST /api/v1/admin/openai/accounts/:id/refresh`

**Authentication:** Admin JWT

---

### Create from OAuth

**Endpoint:** `POST /api/v1/admin/openai/create-from-oauth`

**Authentication:** Admin JWT

---

## Gemini OAuth

### Generate Auth URL

**Endpoint:** `POST /api/v1/admin/gemini/oauth/auth-url`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "oauth_type": "code_assist",
  "frontend_redirect": "/callback"
}
```

| Field | Type | Description |
|-------|------|-------------|
| oauth_type | string | OAuth type (code_assist/ai_studio) |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "auth_url": "https://accounts.google.com/o/oauth2/...",
    "state": "random_state_value"
  }
}
```

---

### Exchange Code

**Endpoint:** `POST /api/v1/admin/gemini/oauth/exchange-code`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "code": "oauth_code",
  "oauth_type": "code_assist",
  "redirect_uri": "http://localhost:8080/callback"
}
```

---

### Get Capabilities

**Endpoint:** `GET /api/v1/admin/gemini/oauth/capabilities`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "code_assist": {
      "supported": true,
      "models": ["gemini-1.5-pro"],
      "features": ["chat", "streaming"]
    },
    "ai_studio": {
      "supported": true,
      "models": ["gemini-1.5-pro", "gemini-1.5-flash"],
      "features": ["chat", "streaming", "images"]
    }
  }
}
```

---

## Antigravity OAuth

### Generate Auth URL

**Endpoint:** `POST /api/v1/admin/antigravity/oauth/auth-url`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "frontend_redirect": "/callback"
}
```

---

### Exchange Code

**Endpoint:** `POST /api/v1/admin/antigravity/oauth/exchange-code`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "code": "oauth_code",
  "redirect_uri": "http://localhost:8080/callback"
}
```

---

## Examples

### cURL Examples

```bash
# Generate Claude OAuth URL
curl -X POST http://localhost:8080/api/v1/admin/accounts/generate-auth-url \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"platform": "claude", "frontend_redirect": "/callback"}'

# Exchange Claude OAuth code
curl -X POST http://localhost:8080/api/v1/admin/accounts/exchange-code \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "oauth_code_here", "platform": "claude"}'

# Generate Gemini OAuth URL (Code Assist)
curl -X POST http://localhost:8080/api/v1/admin/gemini/oauth/auth-url \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"oauth_type": "code_assist"}'
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Account Management](./accounts.md) - Account CRUD operations
