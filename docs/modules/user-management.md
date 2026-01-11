# User Management Module

## Module Overview

Handles user CRUD operations, profile management, balance administration, and user-group associations.

---

## User CRUD Operations

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| USER-001 | User registration with email verification | P0 |
| USER-002 | User profile management (email, username, notes) | P0 |
| USER-003 | User status management (active/disabled) | P0 |
| USER-004 | User deletion (soft delete) | P0 |
| USER-005 | Bulk user operations | P2 |

### Registration Flow

1. **Email Verification**
   - Send verification code to email
   - Code expiration: 10 minutes
   - CAPTCHA verification (Turnstile)
   - Optional promo code support

2. **Account Creation**
   - Generate unique user ID
   - Set default balance (configurable)
   - Assign default group
   - Create initial API key (optional)

3. **Post-Registration**
   - Send welcome email
   - Apply promo code bonus
   - Set initial concurrency limit
   - Create subscription (if applicable)

### User Profile

| Field | Type | Description |
|-------|------|-------------|
| id | Long | Primary key |
| email | String | Email address (unique) |
| username | String | Display name |
| role | Enum | admin, user |
| balance | Decimal | Current balance (USD) |
| concurrency | Integer | Max concurrent requests |
| status | Enum | active, disabled |
| notes | Text | Admin notes |
| created_at | Timestamp | Creation time |
| updated_at | Timestamp | Last update |
| deleted_at | Timestamp | Soft delete timestamp |

### User Status

| Status | Description | API Access |
|--------|-------------|------------|
| active | Normal operation | Enabled |
| disabled | Disabled by admin | Disabled |

---

## User Configuration

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| USER-101 | Per-user concurrency limits | P0 |
| USER-102 | Initial balance configuration | P0 |
| USER-103 | User group assignment | P0 |
| USER-104 | Balance management (top-up/deduct) | P0 |

### Concurrency Limits

**Default:** 5 concurrent requests

**Per-User Configuration:**
- Minimum: 1
- Maximum: 100 (configurable)
- Affects all user's API keys
- Real-time enforcement

### Balance Management

**Balance Operations:**
- **Top-up:** Add funds by admin
- **Deduct:** Subtract funds (auto/manual)
- **Transfer:** Move between users (admin only)
- **History:** Track balance changes

**Balance Precision:**
- DECIMAL(20,8)
- Supports micro-cent precision
- Prevents floating-point errors

### Group Assignment

**Assignment Methods:**
1. **Allowed Groups:** List of accessible groups
2. **Subscription:** Automatic group access
3. **Admin Assignment:** Manual override

**Group Priority:**
1. Subscription group (highest)
2. Allowed groups (user-configured)
3. Default group (fallback)

---

## User Attributes

### Custom Attributes

**Purpose:** Store additional user metadata

**Attribute Types:**
- text, textarea, number, email, url, date
- select, multi_select

**Examples:**
- Company name
- Department
- Cost center
- Billing contact

### Attribute Management

**Admin Operations:**
- Define attribute schemas
- Set required/optional
- Configure validation rules
- Set display order

**User Operations:**
- View assigned attributes
- Update attribute values
- Validation on save

---

## API Endpoints

### User Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/user/profile` | Get current user |
| PUT | `/api/v1/user/profile` | Update profile |
| POST | `/api/v1/user/change-password` | Change password |

### Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/users` | List users |
| GET | `/api/v1/admin/users/:id` | Get user details |
| POST | `/api/v1/admin/users` | Create user |
| PUT | `/api/v1/admin/users/:id` | Update user |
| DELETE | `/api/v1/admin/users/:id` | Delete user |
| PUT | `/api/v1/admin/users/:id/balance` | Update balance |
| PUT | `/api/v1/admin/users/:id/status` | Update status |

See [User Management API](../api/user.md) and [Admin User Management API](../api/admin/users.md) for details.

---

## See Also

- [Authentication Module](./authentication.md) - User authentication
- [Group Management Module](./group-management.md) - Group configuration
- [Billing Module](./billing.md) - Balance operations
