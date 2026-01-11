# Authentication & Authorization Module

## Module Overview

Handles user authentication, API key management, and authorization for the Sub2API platform.

---

## User Authentication

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| AUTH-001 | Email/password authentication with bcrypt hashing | P0 |
| AUTH-002 | JWT token-based session management | P0 |
| AUTH-003 | LinuxDo Connect OAuth SSO integration | P1 |
| AUTH-004 | Configurable token expiration (max 24 hours) | P0 |
| AUTH-005 | Password reset functionality | P1 |
| AUTH-006 | Session refresh mechanism | P0 |

### Implementation Details

#### Password Authentication
- BCrypt hashing with cost factor 10+
- Email validation and uniqueness check
- Session management using JWT tokens
- Token expiration: configurable, maximum 24 hours

#### OAuth Integration
- LinuxDo Connect SSO support
- OAuth callback handling
- User profile synchronization
- Token refresh mechanism

---

## API Key Authentication

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| AUTH-101 | Generate secure API keys with configurable prefix | P0 |
| AUTH-102 | API key validation middleware | P0 |
| AUTH-103 | Multiple API keys per user | P0 |
| AUTH-104 | API key status management (active/inactive) | P0 |
| AUTH-105 | API key usage tracking | P0 |

### Implementation Details

#### API Key Generation
- Secure random generation (minimum 256 bits)
- Configurable key prefix (e.g., `sk-prod-`, `sk-test-`)
- Key hashing for storage
- IP whitelist/blacklist support

#### API Key Validation
- Middleware-based validation
- Rate limiting per key
- Usage tracking and logging
- Status management (active/inactive)

---

## Authorization

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| AUTH-201 | Role-based access control (Admin/User) | P0 |
| AUTH-202 | Group-based permissions | P0 |
| AUTH-203 | Resource ownership validation | P0 |

### Implementation Details

#### Role-Based Access Control
- User roles: `admin`, `user`
- Permission matrix per role
- Admin-only endpoints protection

#### Group-Based Permissions
- User-group associations
- API key group assignment
- Resource access validation

#### Resource Ownership
- User can only access their own resources
- Admins can access all resources
- API key scoped to user's resources

---

## Security Considerations

### Password Security
- Minimum 6 characters
- BCrypt hashing with cost factor 10+
- Secure password reset flow

### Token Security
- JWT signature validation
- Token expiration enforcement
- Secure token storage

### Brute Force Protection
- Rate limiting on login attempts
- Account lockout after failed attempts
- CAPTCHA integration (Turnstile)

---

## API Endpoints

See [API Documentation](../api/authentication.md) for endpoint details.

---

## See Also

- [User Management Module](./user-management.md) - User profile operations
- [Security Module](./security.md) - Security features
- [API Documentation](../api/authentication.md) - Authentication endpoints
