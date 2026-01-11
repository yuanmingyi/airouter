# Security Module

## Module Overview

Comprehensive security features including authentication, network security, data protection, and access control for the Sub2API platform.

---

## Authentication Security

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| SEC-001 | Bcrypt password hashing (cost factor 10+) | P0 |
| SEC-002 | Secure random API key generation | P0 |
| SEC-003 | JWT signature validation | P0 |
| SEC-004 | Brute force protection (rate limiting) | P0 |

### Password Security

**Hashing Algorithm:** BCrypt
- Cost factor: 10+ (default 10)
- Auto-upgrade on login (optional)
- No password storage in plain text

**Password Requirements:**
- Minimum 6 characters
- No complexity requirements (configurable)
- Common password blacklist (optional)

**Password Reset Flow:**
1. User requests reset
2. Send reset token to email
3. Token expiration: 1 hour
4. Single-use token
5. Invalidate old sessions

### API Key Security

**Key Generation:**
- Cryptographically secure random
- Minimum 256 bits of entropy
- Configurable prefix (e.g., `sk-`, `sk-prod-`)
- Hashed storage (SHA-256)

**Key Format:**
```
sk-{environment}_{random}_{checksum}
```

**Examples:**
- `sk-prod_a1b2c3d4e5f6g7h8i9j0`
- `sk-test_x9y8z7w6v5u4t3s2r1q0`

### JWT Security

**Token Format:**
```
Header: {"alg": "HS256", "typ": "JWT"}
Payload: {"user_id": 1, "exp": 1640995200, "iat": 1640991600}
Signature: HMAC-SHA256(secret, payload)
```

**Security Measures:**
- Secret key: Minimum 32 bytes
- Token expiration: Maximum 24 hours
- Refresh token rotation
- Immediate revocation support

---

## Network Security

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| SEC-101 | CORS configuration with allowlist | P0 |
| SEC-102 | Content Security Policy (CSP) headers | P0 |
| SEC-103 | URL allowlist/SSRF protection | P0 |
| SEC-104 | Response header filtering | P0 |
| SEC-105 | Trusted proxy configuration (X-Forwarded-For) | P1 |

### CORS Configuration

**Allowlist Mode:**
- Default: Deny all origins
- Configured: Specific origins only
- Wildcard: Not recommended (security risk)

**CORS Headers:**
```
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 86400
```

### Content Security Policy

**Default Policy:**
```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  connect-src 'self' https://api.anthropic.com;
```

### SSRF Protection

**URL Allowlist:**
- Only allow requests to approved domains
- Block private IP ranges (RFC 1918)
- Block localhost and loopback
- Validate and sanitize URLs

**Blocked Patterns:**
- `http://localhost:*`
- `http://127.*`
- `http://10.*`
- `http://172.16.*`
- `http://192.168.*`
- `file:///*`

### Response Header Filtering

**Removed Headers:**
- `Server` (server identity)
- `X-Powered-By` (tech stack info)
- Upstream-specific headers
- Internal routing headers

**Added Headers:**
- `X-Request-ID` (request tracking)
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`

---

## Data Security

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| SEC-201 | Encrypted credential storage | P0 |
| SEC-202 | Secure token handling | P0 |
| SEC-203 | Input validation and sanitization | P0 |
| SEC-204 | SQL injection protection (parameterized queries) | P0 |
| SEC-205 | XSS protection | P0 |

### Credential Encryption

**Storage Encryption:**
- Algorithm: AES-256-GCM
- Key rotation support
- Per-account encryption keys
- Never log plain credentials

**Encryption Flow:**
```
Plain Credentials -> AES-256-GCM -> Encrypted Storage
```

**Key Management:**
- Master key from environment variable
- Key derivation: PBKDF2 or HKDF
- Secure key storage (KMS recommended for production)

### Input Validation

**Validation Rules:**
- Type checking (string, int, etc.)
- Length limits (prevent DoS)
- Format validation (email, URL, etc.)
- Sanitization (strip dangerous characters)

**Parameterized Queries:**
- All database queries use placeholders
- No string concatenation for SQL
- ORM-level validation (MyBatis-Plus)

### XSS Protection

**Output Encoding:**
- HTML entity encoding
- JavaScript escaping
- JSON encoding
- Context-aware encoding

**Content-Type:**
- Always specify Content-Type
- `text/html` for HTML responses
- `application/json` for JSON responses
- `text/plain` for plain text

---

## Additional Security

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| SEC-301 | Turnstile CAPTCHA integration | P1 |
| SEC-302 | IP-based restrictions | P2 |
| SEC-303 | Audit logging for compliance | P0 |

### CAPTCHA Integration

**Cloudflare Turnstile:**
- Invisible CAPTCHA
- User-friendly (no puzzles)
- Bot detection
- Score-based verification

**Use Cases:**
- User registration
- Login attempts
- Password reset
- Sensitive operations

### IP-Based Restrictions

**IP Whitelist:**
- Per-API key IP whitelist
- CIDR notation supported
- IPv4 and IPv6

**IP Blacklist:**
- Block malicious IPs
- Block known bot networks
- Geographic blocking (optional)

### Security Auditing

**Audit Events:**
- Authentication attempts
- Authorization failures
- Admin actions
- Configuration changes
- Security violations

**Audit Log Retention:**
- Minimum: 90 days
- Recommended: 1 year
- Immutable logs (append-only)

---

## API Endpoints

Security is enforced on all endpoints. Admin endpoints for security management:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/settings` | Get security settings |
| PUT | `/api/v1/admin/settings` | Update security settings |

---

## Best Practices

### Development
- Use environment variables for secrets
- Never commit credentials to repository
- Enable security headers in development
- Regular security audits
- Dependency vulnerability scanning

### Production
- Enable HTTPS only
- Use strong TLS configuration (TLS 1.3+)
- Regular security updates
- Security monitoring and alerting
- Incident response plan

---

## See Also

- [Authentication Module](./authentication.md) - Auth implementation
- [Configuration Module](./configuration.md) - Security settings
- [Monitoring Module](./monitoring.md) - Security event logging
