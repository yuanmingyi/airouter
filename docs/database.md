# Sub2API Database Documentation

## Overview

Sub2API uses **MySQL 8+** as the primary database with the **MyBatis-Plus** framework for schema management and data access. The system manages AI API account distribution, user subscriptions, usage tracking, and billing for multiple AI service platforms (Claude, OpenAI, Gemini, Antigravity).

**Database Features:**
- Soft delete pattern for data retention
- Multi-platform AI service support
- Comprehensive audit trail with timestamps
- JSONB columns for flexible data storage
- Optimized indexing for common query patterns

---

## Table of Contents

- [Schema Overview](#schema-overview)
- [Core Tables](#core-tables)
- [Authentication & Authorization](#authentication--authorization)
- [Account Management](#account-management)
- [Usage & Billing](#usage--billing)
- [Promotional System](#promotional-system)
- [Configuration](#configuration)
- [Relationships](#relationships)
- [Indexes](#indexes)
- [Data Types](#data-types)
- [Migration Guide](#migration-guide)

---

## Schema Overview

### Entity Relationship Diagram

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│    User     │────▶│    APIKey    │────▶│  UsageLog   │
└─────────────┘     └──────────────┘     └─────────────┘
       │                   │                   ▲
       │                   │                   │
       ▼                   │              ┌────┴─────┐
┌──────────────────┐       │          │ Account   │
│ UserSubscription │       │          └───────────┘
└──────────────────┘       │
       │                   │
       │              ┌─────┴──────┐
       ▼              ▼            ▼
┌─────────────┐  ┌─────────┐  ┌─────────┐
│   Group     │◀─┴Account  │  │ Proxy   │
└─────────────┘  │  Group  │  └─────────┘
       ▲         └─────────┘
       │
┌──────┴───────┐
│ UserAllowed  │
│    Group     │
└──────────────┘
```

---

## Core Tables

### 1. users

User accounts and authentication data.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| email | VARCHAR(255) | - | NO | User email (unique when not deleted) |
| password_hash | VARCHAR(255) | - | NO | Bcrypt hashed password |
| role | VARCHAR(20) | 'user' | NO | User role (admin/user) |
| balance | DECIMAL(20,8) | 0 | NO | Account balance in USD |
| concurrency | INT | 5 | NO | Max concurrent requests |
| status | VARCHAR(20) | 'active' | NO | Account status |
| username | VARCHAR(100) | '' | NO | Display username |
| notes | TEXT | '' | NO | Admin notes |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Partial unique index on `email` WHERE `deleted_at IS NULL`
- Index on `status`
- Index on `deleted_at`

**Status Values:** `active`, `disabled`

---

### 2. groups

Account groups for organizing AI service accounts.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| name | VARCHAR(100) | - | NO | Group name (unique when not deleted) |
| description | TEXT | NULL | YES | Group description |
| rate_multiplier | DECIMAL(10,4) | 1.0 | NO | Billing rate multiplier |
| is_exclusive | BOOLEAN | false | NO | Exclusive group flag |
| status | VARCHAR(20) | 'active' | NO | Group status |
| platform | VARCHAR(50) | 'anthropic' | NO | AI platform |
| subscription_type | VARCHAR(20) | 'standard' | NO | Subscription type |
| daily_limit_usd | DECIMAL(20,8) | NULL | YES | Daily spending limit |
| weekly_limit_usd | DECIMAL(20,8) | NULL | YES | Weekly spending limit |
| monthly_limit_usd | DECIMAL(20,8) | NULL | YES | Monthly spending limit |
| default_validity_days | INT | 30 | NO | Default subscription duration |
| image_price_1k | DECIMAL(20,8) | NULL | YES | Image pricing (1k tokens) |
| image_price_2k | DECIMAL(20,8) | NULL | YES | Image pricing (2k tokens) |
| image_price_4k | DECIMAL(20,8) | NULL | YES | Image pricing (4k tokens) |
| claude_code_only | BOOLEAN | false | NO | Restrict to Claude Code client |
| fallback_group_id | BIGINT | NULL | YES | Fallback group reference |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Partial unique index on `name` WHERE `deleted_at IS NULL`
- Foreign key: `fallback_group_id` → `groups.id`
- Indexes on `status`, `platform`, `subscription_type`, `is_exclusive`, `deleted_at`

**Platform Values:** `anthropic`, `openai`, `gemini`, `antigravity`, `kimi`, `minimax`

**Subscription Type Values:** `standard` (balance-based), `subscription` (quota-based)

---

### 3. user_subscriptions

User subscriptions to groups with quota tracking.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| user_id | BIGINT | - | NO | Foreign key to users.id |
| group_id | BIGINT | - | NO | Foreign key to groups.id |
| starts_at | TIMESTAMP | - | NO | Subscription start time |
| expires_at | TIMESTAMP | - | NO | Subscription expiration time |
| status | VARCHAR(20) | 'active' | NO | Subscription status |
| daily_window_start | TIMESTAMP | NULL | YES | Daily usage window start |
| weekly_window_start | TIMESTAMP | NULL | YES | Weekly usage window start |
| monthly_window_start | TIMESTAMP | NULL | YES | Monthly usage window start |
| daily_usage_usd | DECIMAL(20,10) | 0 | NO | Daily usage tracking |
| weekly_usage_usd | DECIMAL(20,10) | 0 | NO | Weekly usage tracking |
| monthly_usage_usd | DECIMAL(20,10) | 0 | NO | Monthly usage tracking |
| assigned_by | BIGINT | NULL | YES | Admin user id (FK to users) |
| assigned_at | TIMESTAMP | NOW() | NO | Assignment timestamp |
| notes | TEXT | NULL | YES | Admin notes |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Partial unique index on `(user_id, group_id)` WHERE `deleted_at IS NULL`
- Foreign keys: `user_id` → `users.id`, `group_id` → `groups.id`, `assigned_by` → `users.id`
- Indexes on `user_id`, `group_id`, `status`, `expires_at`, `assigned_by`, `deleted_at`

**Status Values:** `active`, `expired`, `suspended`

---

### 4. user_allowed_groups

Junction table for user-group permissions (alternative to subscriptions).

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| user_id | BIGINT | - | NO | Foreign key to users.id |
| group_id | BIGINT | - | NO | Foreign key to groups.id |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |

**Constraints:**
- Composite primary key: `(user_id, group_id)`
- Foreign keys: `user_id` → `users.id`, `group_id` → `groups.id`

---

## Authentication & Authorization

### api_keys

User API keys for gateway authentication.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| user_id | BIGINT | - | NO | Foreign key to users.id |
| key | VARCHAR(128) | - | NO | API key value (unique) |
| name | VARCHAR(100) | - | NO | Display name |
| group_id | BIGINT | NULL | YES | Foreign key to groups.id |
| status | VARCHAR(20) | 'active' | NO | API key status |
| ip_whitelist | JSON | [] | NO | Allowed IP/CIDR list |
| ip_blacklist | JSON | [] | NO | Blocked IP/CIDR list |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Unique index on `key`
- Foreign keys: `user_id` → `users.id`, `group_id` → `groups.id`
- Indexes on `user_id`, `group_id`, `status`, `deleted_at`

**IP List Format:**
```json
["192.168.1.1", "10.0.0.0/8", "2001:db8::/32"]
```

---

## Account Management

### accounts

AI service provider accounts.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| name | VARCHAR(100) | - | NO | Display name |
| notes | TEXT | NULL | YES | Admin notes |
| platform | VARCHAR(50) | - | NO | AI platform |
| type | VARCHAR(20) | - | NO | Auth type |
| credentials | JSONB | '{}' | NO | Auth credentials (encrypted) |
| extra | JSONB | '{}' | NO | Platform-specific data |
| proxy_id | BIGINT | NULL | YES | Foreign key to proxies.id |
| concurrency | INT | 3 | NO | Max concurrent requests |
| priority | INT | 50 | NO | Scheduling priority (lower = higher) |
| status | VARCHAR(20) | 'active' | NO | Account status |
| error_message | TEXT | NULL | YES | Error details |
| last_used_at | TIMESTAMP | NULL | YES | Last usage timestamp |
| expires_at | TIMESTAMP | NULL | YES | Account expiration |
| auto_pause_on_expired | BOOLEAN | true | NO | Auto-pause on expiration |
| schedulable | BOOLEAN | true | NO | Available for scheduling |
| rate_limited_at | TIMESTAMP | NULL | YES | Rate limited timestamp |
| rate_limit_reset_at | TIMESTAMP | NULL | YES | Rate limit reset time |
| overload_until | TIMESTAMP | NULL | YES | Overload recovery time |
| session_window_start | TIMESTAMP | NULL | YES | Session window start |
| session_window_end | TIMESTAMP | NULL | YES | Session window end |
| session_window_status | VARCHAR(20) | NULL | YES | Session status |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Foreign key: `proxy_id` → `proxies.id`
- Indexes on `platform`, `type`, `status`, `proxy_id`, `priority`, `last_used_at`, `schedulable`, `rate_limited_at`, `rate_limit_reset_at`, `overload_until`, `deleted_at`

**Platform Values:** `anthropic`, `openai`, `gemini`, `antigravity`, `kimi`, `minimax`

**Type Values:** `oauth`, `setup-token`, `apikey`

**Status Values:** `active`, `disabled`, `error`

**Credentials Structure (by type):**
```json
// oauth
{
  "access_token": "token",
  "refresh_token": "token",
  "expires_at": "2024-01-01T00:00:00Z",
  "token_type": "Bearer"
}

// apikey
{
  "api_key": "sk-ant-..."
}

// setup-token
{
  "setup_token": "token..."
}
```

---

### account_groups

Junction table for account-group relationships.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| account_id | BIGINT | - | NO | Foreign key to accounts.id |
| group_id | BIGINT | - | NO | Foreign key to groups.id |
| priority | INT | 50 | NO | Priority within group |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |

**Constraints:**
- Composite primary key: `(account_id, group_id)`
- Foreign keys: `account_id` → `accounts.id`, `group_id` → `groups.id`

---

### proxies

Proxy configuration for routing requests.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| name | VARCHAR(100) | - | NO | Display name |
| protocol | VARCHAR(20) | - | NO | Proxy protocol |
| host | VARCHAR(255) | - | NO | Proxy hostname |
| port | INT | - | NO | Proxy port |
| username | VARCHAR(100) | NULL | YES | Auth username |
| password | VARCHAR(100) | NULL | YES | Auth password |
| status | VARCHAR(20) | 'active' | NO | Proxy status |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Indexes on `status`, `deleted_at`

**Protocol Values:** `http`, `https`, `socks5`

**Status Values:** `active`, `disabled`

---

## Usage & Billing

### usage_logs

Immutable log of all API requests for billing and analytics.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| user_id | BIGINT | - | NO | Foreign key to users.id |
| api_key_id | BIGINT | - | NO | Foreign key to api_keys.id |
| account_id | BIGINT | - | NO | Foreign key to accounts.id |
| request_id | VARCHAR(64) | - | NO | Unique request identifier |
| model | VARCHAR(100) | - | NO | Model used |
| group_id | BIGINT | NULL | YES | Foreign key to groups.id |
| subscription_id | BIGINT | NULL | YES | Foreign key to user_subscriptions.id |
| input_tokens | INT | 0 | NO | Input token count |
| output_tokens | INT | 0 | NO | Output token count |
| cache_creation_tokens | INT | 0 | NO | Cache creation tokens |
| cache_read_tokens | INT | 0 | NO | Cache read tokens |
| cache_creation_5m_tokens | INT | 0 | NO | 5-min cache creation |
| cache_creation_1h_tokens | INT | 0 | NO | 1-hour cache creation |
| input_cost | DECIMAL(20,10) | 0 | NO | Input token cost |
| output_cost | DECIMAL(20,10) | 0 | NO | Output token cost |
| cache_creation_cost | DECIMAL(20,10) | 0 | NO | Cache creation cost |
| cache_read_cost | DECIMAL(20,10) | 0 | NO | Cache read cost |
| total_cost | DECIMAL(20,10) | 0 | NO | Original total cost |
| actual_cost | DECIMAL(20,10) | 0 | NO | Cost after rate multiplier |
| rate_multiplier | DECIMAL(10,4) | 1 | NO | Applied rate multiplier |
| billing_type | INT8 | 0 | NO | Billing type identifier |
| stream | BOOLEAN | false | NO | Stream request flag |
| duration_ms | INT | NULL | YES | Request duration |
| first_token_ms | INT | NULL | YES | Time to first token |
| user_agent | VARCHAR(512) | NULL | YES | Client user agent |
| ip_address | VARCHAR(45) | NULL | YES | Client IP address |
| image_count | INT | 0 | NO | Number of images |
| image_size | VARCHAR(10) | NULL | YES | Image resolution |
| created_at | TIMESTAMP | NOW() | NO | Immutable timestamp |

**Constraints:**
- Foreign keys: `user_id` → `users.id`, `api_key_id` → `api_keys.id`, `account_id` → `accounts.id`, `group_id` → `groups.id`, `subscription_id` → `user_subscriptions.id`
- Unique index on `request_id`
- Indexes on `user_id`, `api_key_id`, `account_id`, `group_id`, `subscription_id`, `created_at`, `model`
- Composite indexes on `(user_id, created_at)`, `(api_key_id, created_at)`

**Image Size Values:** `1k`, `2k`, `4k`

---

## Promotional System

### redeem_codes

One-time redemption codes for bonuses.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| code | VARCHAR(32) | - | NO | Redeem code (unique) |
| type | VARCHAR(20) | 'balance' | NO | Redeem type |
| value | DECIMAL(20,8) | 0 | NO | Redeem value |
| status | VARCHAR(20) | 'unused' | NO | Code status |
| used_by | BIGINT | NULL | YES | Foreign key to users.id |
| used_at | TIMESTAMP | NULL | YES | Redemption timestamp |
| notes | TEXT | NULL | YES | Admin notes |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| group_id | BIGINT | NULL | YES | Foreign key to groups.id |
| validity_days | INT | 30 | NO | Validity period |

**Constraints:**
- Unique index on `code`
- Foreign key: `used_by` → `users.id`, `group_id` → `groups.id`
- Indexes on `status`, `used_by`, `group_id`

**Type Values:** `balance`, `concurrency`, `subscription`

**Status Values:** `unused`, `used`

---

### promo_codes

Reusable promotional codes for registration bonuses.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| code | VARCHAR(32) | - | NO | Promo code (unique) |
| bonus_amount | DECIMAL(20,8) | 0 | NO | Bonus amount in USD |
| max_uses | INT | 0 | NO | Max uses (0 = unlimited) |
| used_count | INT | 0 | NO | Current usage count |
| status | VARCHAR(20) | 'active' | NO | Code status |
| expires_at | TIMESTAMP | NULL | YES | Expiration timestamp |
| notes | TEXT | NULL | YES | Admin notes |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |

**Constraints:**
- Unique index on `code`
- Indexes on `status`, `expires_at`

**Status Values:** `active`, `disabled`

---

### promo_code_usages

Track promo code redemption per user.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| promo_code_id | BIGINT | - | NO | Foreign key to promo_codes.id |
| user_id | BIGINT | - | NO | Foreign key to users.id |
| bonus_amount | DECIMAL(20,8) | - | NO | Actual bonus amount |
| used_at | TIMESTAMP | NOW() | NO | Usage timestamp |

**Constraints:**
- Foreign keys: `promo_code_id` → `promo_codes.id`, `user_id` → `users.id`
- Unique index on `(promo_code_id, user_id)`
- Indexes on `promo_code_id`, `user_id`

---

## Configuration

### user_attribute_definitions

Custom user attribute definitions.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| key | VARCHAR(100) | - | NO | Attribute key (unique when not deleted) |
| name | VARCHAR(255) | - | NO | Display name |
| description | TEXT | '' | NO | Description |
| type | VARCHAR(20) | - | NO | Field type |
| options | JSONB | '[]' | NO | Select options |
| required | BOOLEAN | false | NO | Required flag |
| validation | JSONB | '{}' | NO | Validation rules |
| placeholder | VARCHAR(255) | '' | NO | Input placeholder |
| display_order | INT | 0 | NO | Display order |
| enabled | BOOLEAN | true | NO | Enabled flag |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | YES | Soft delete timestamp |

**Constraints:**
- Partial unique index on `key` WHERE `deleted_at IS NULL`
- Indexes on `enabled`, `display_order`, `deleted_at`

**Type Values:** `text`, `textarea`, `number`, `email`, `url`, `date`, `select`, `multi_select`

---

### user_attribute_values

Custom attribute values for users.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| user_id | BIGINT | - | NO | Foreign key to users.id |
| attribute_id | BIGINT | - | NO | Foreign key to user_attribute_definitions.id |
| value | TEXT | '' | NO | Attribute value |
| created_at | TIMESTAMP | NOW() | NO | Creation timestamp |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |

**Constraints:**
- Foreign keys: `user_id` → `users.id`, `attribute_id` → `user_attribute_definitions.id`
- Unique index on `(user_id, attribute_id)`
- Index on `attribute_id`

---

### settings

System configuration key-value pairs.

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| id | BIGINT AUTO_INCREMENT | - | NO | Primary key |
| key | VARCHAR(100) | - | NO | Setting key (unique) |
| value | TEXT | NULL | YES | Setting value |
| updated_at | TIMESTAMP | NOW() | NO | Last update timestamp |

**Constraints:**
- Unique index on `key`

---

## Relationships

### Entity Relationship Summary

```
users (1) ──────< (*) api_keys
  │                    │
  │                    └────────────(*) usage_logs
  │
  ├──(*) user_subscriptions ────< (*) usage_logs
  │        │
  │        └──(N) groups
  │                │
  │                ├──(*) account_groups ────< (N) accounts
  │                │                            │
  │                └──────────────────────────┘
  │
  ├──(*) user_allowed_groups ────< (N) groups
  │
  ├──(*) user_attribute_values
  │        └──(N) user_attribute_definitions
  │
  └──(*) promo_code_usages ────< (N) promo_codes

accounts (1) ──────< (*) usage_logs
  │
  └──(*) account_groups ────< (N) groups

proxies (1) ──────< (*) accounts
```

### Relationship Details

| From | To | Type | Description |
|------|-----|------|-------------|
| users | api_keys | One-to-Many | Each user has multiple API keys |
| users | user_subscriptions | One-to-Many | Each user has multiple subscriptions |
| users | user_allowed_groups | Many-to-Many | Users access to groups |
| users | usage_logs | One-to-Many | Each user has many usage records |
| users | user_attribute_values | One-to-Many | Each user has many attribute values |
| users | promo_code_usages | One-to-Many | Each user can use promo codes |
| groups | user_subscriptions | One-to-Many | Groups have many subscribers |
| groups | account_groups | One-to-Many | Groups contain multiple accounts |
| groups | user_allowed_groups | One-to-Many | Groups allow multiple users |
| groups | api_keys | One-to-Many | API keys assigned to groups |
| accounts | account_groups | One-to-Many | Accounts belong to groups |
| accounts | usage_logs | One-to-Many | Each account has many usage records |
| api_keys | usage_logs | One-to-Many | Each API key has many usage records |
| proxies | accounts | One-to-Many | Each proxy serves multiple accounts |
| promo_codes | promo_code_usages | One-to-Many | Each promo code has many usages |
| user_attribute_definitions | user_attribute_values | One-to-Many | Definitions have many values |

---

## Indexes

### Performance-Critical Indexes

#### users
```sql
CREATE UNIQUE INDEX users_email_idx ON users(email) WHERE deleted_at IS NULL;
CREATE INDEX users_status_idx ON users(status);
CREATE INDEX users_deleted_at_idx ON users(deleted_at);
```

#### api_keys
```sql
CREATE UNIQUE INDEX api_keys_key_idx ON api_keys(key);
CREATE INDEX api_keys_user_id_idx ON api_keys(user_id);
CREATE INDEX api_keys_group_id_idx ON api_keys(group_id);
CREATE INDEX api_keys_status_idx ON api_keys(status);
CREATE INDEX api_keys_deleted_at_idx ON api_keys(deleted_at);
```

#### accounts
```sql
CREATE INDEX accounts_platform_idx ON accounts(platform);
CREATE INDEX accounts_type_idx ON accounts(type);
CREATE INDEX accounts_status_idx ON accounts(status);
CREATE INDEX accounts_proxy_id_idx ON accounts(proxy_id);
CREATE INDEX accounts_priority_idx ON accounts(priority);
CREATE INDEX accounts_schedulable_idx ON accounts(schedulable);
CREATE INDEX accounts_deleted_at_idx ON accounts(deleted_at);
```

#### usage_logs
```sql
CREATE UNIQUE INDEX usage_logs_request_id_idx ON usage_logs(request_id);
CREATE INDEX usage_logs_user_id_idx ON usage_logs(user_id);
CREATE INDEX usage_logs_api_key_id_idx ON usage_logs(api_key_id);
CREATE INDEX usage_logs_account_id_idx ON usage_logs(account_id);
CREATE INDEX usage_logs_group_id_idx ON usage_logs(group_id);
CREATE INDEX usage_logs_created_at_idx ON usage_logs(created_at);
CREATE INDEX usage_logs_user_created_idx ON usage_logs(user_id, created_at);
CREATE INDEX usage_logs_apikey_created_idx ON usage_logs(api_key_id, created_at);
```

#### user_subscriptions
```sql
CREATE UNIQUE INDEX user_subscriptions_user_group_idx
  ON user_subscriptions(user_id, group_id)
  WHERE deleted_at IS NULL;
CREATE INDEX user_subscriptions_user_id_idx ON user_subscriptions(user_id);
CREATE INDEX user_subscriptions_group_id_idx ON user_subscriptions(group_id);
CREATE INDEX user_subscriptions_status_idx ON user_subscriptions(status);
CREATE INDEX user_subscriptions_expires_at_idx ON user_subscriptions(expires_at);
```

---

## Data Types

### MySQL Types Used

| Type | Usage | Example |
|------|-------|---------|
| BIGINT AUTO_INCREMENT | Auto-incrementing primary keys | `id` columns |
| BIGINT | Foreign keys, large integers | `user_id`, counts |
| INT | Standard integers | `concurrency`, `priority` |
| DECIMAL(p,s) | Precise decimal values | `balance DECIMAL(20,8)` |
| VARCHAR(n) | Variable-length strings | `email VARCHAR(255)` |
| TEXT | Unlimited text | `notes`, JSON storage |
| TIMESTAMP | Timestamps (automatically managed) | `created_at` |
| TINYINT(1) | True/false values | `enabled`, `schedulable` |
| JSON | JSON data type | `credentials`, `extra` |
| JSON | JSON array | `ip_whitelist` |

### Precision Notes

- **Balance/Amount fields**: `DECIMAL(20,8)` - supports up to 12 digits before decimal, 8 after
- **Rate multipliers**: `DECIMAL(10,4)` - supports up to 6 digits before decimal, 4 after
- **Usage tracking**: `DECIMAL(20,10)` - high precision for accumulated usage
- **Token counts**: `INT` - supports up to ~2 billion tokens per request

---

## Migration Guide

### Running Migrations

```bash
# Auto-migrate (development)
mvn mybatis-plus:generate

# Run migrations
mvn mybatis-plus:migrate

# Create new migration
mvn mybatis-plus:migrate-create -Dname=add_new_field
```

### Schema Change Workflow

1. **Modify entity** in `src/main/java/com/sub2api/entity/*.java`
2. **Update mapper XML** in `src/main/resources/mapper/*.xml`
3. **Regenerate MyBatis-Plus code**:
   ```bash
   mvn mybatis-plus:generate
   ```
4. **Test migration** in development
5. **Create versioned migration** (if needed):
   ```bash
   mvn mybatis-plus:migrate-create -Dname=my_new_migration
   ```
6. **Apply to production** during maintenance window

### Schema Examples

#### Adding a Field to Account

```java
// src/main/java/com/sub2api/entity/Account.java
@TableName("accounts")
public class Account {
    @TableId(type = IdType.AUTO)
    private Long id;

    // ... existing fields ...

    @TableField("new_field")
    private String newField;
}
```

#### Creating an Index

```sql
-- In migration SQL file
CREATE UNIQUE INDEX accounts_new_field_idx ON accounts(new_field);
```

---

## Database Maintenance

### Recommended Maintenance Tasks

#### Daily
- Monitor table sizes (especially `usage_logs`)
- Check for long-running queries
- Verify backup completion

#### Weekly
- Analyze query performance
- Update table statistics: `ANALYZE TABLE usage_logs, accounts, users;`
- Check index usage

#### Monthly
- Archive old `usage_logs` (implement retention policy)
- Optimize tables: `OPTIMIZE TABLE usage_logs;`
- Review and optimize slow queries

### Backup Strategy

```bash
# Full backup
mysqldump -u root -h localhost -p sub2api > backup_$(date +%Y%m%d).sql

# Schema-only backup
mysqldump -u root -h localhost -p --no-data sub2api > schema.sql

# Restore
mysql -u root -h localhost -p sub2api < backup_20240101.sql
```

---

## Performance Tips

### Query Optimization

1. **Use indexes** on foreign keys and timestamp columns
2. **Limit result sets** with pagination for large tables
3. **Use partial indexes** for soft-delete filtering
4. **Materialize views** for complex analytics queries
5. **Partition `usage_logs`** by date for very large deployments

### Common Query Patterns

```sql
-- Get active users with subscriptions
SELECT u.id, u.email, us.expires_at, g.name as group_name
FROM users u
JOIN user_subscriptions us ON u.id = us.user_id
JOIN groups g ON us.group_id = g.id
WHERE u.deleted_at IS NULL
  AND us.deleted_at IS NULL
  AND us.status = 'active'
  AND us.expires_at > NOW();

-- Get account usage statistics
SELECT
    a.id,
    a.name,
    a.platform,
    COUNT(ul.id) as total_requests,
    SUM(ul.actual_cost) as total_cost
FROM accounts a
LEFT JOIN usage_logs ul ON a.id = ul.account_id
WHERE a.deleted_at IS NULL
  AND a.status = 'active'
GROUP BY a.id, a.name, a.platform;
```

---

## See Also

- [PRD Document](./prd.md) - Product requirements
- [API Documentation](./api/index.md) - API endpoints
- [CLAUDE.md](../CLAUDE.md) - Development guide
