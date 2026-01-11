# Sub2API Redis Documentation

## Overview

Sub2API uses **Redis 7+** as a caching layer and state management system for concurrent request handling, rate limiting, and performance optimization. Redis stores temporary state for concurrency control, billing calculations, session management, and various caches to reduce database load.

**Key Use Cases:**
- Concurrency control for API requests
- Rate limiting (IP-based, API key-based)
- Billing and subscription caching
- Sticky session management
- Email verification codes
- OAuth token caching
- Temporary account scheduling state

---

## Table of Contents

- [Configuration](#configuration)
- [Key Patterns](#key-patterns)
- [Data Structures](#data-structures)
- [Usage by Area](#usage-by-area)
- [TTL Configuration](#ttl-configuration)
- [Lua Scripts](#lua-scripts)
- [Cache Invalidation](#cache-invalidation)
- [Performance](#performance)
- [Operations](#operations)

---

## Configuration

### Redis Client Configuration

```yaml
# config.yaml
redis:
  host: "localhost"
  port: 6379
  password: ""              # Optional password
  db: 0                     # Database number
  dial_timeout_seconds: 5   # Connection timeout
  read_timeout_seconds: 3   # Read operation timeout
  write_timeout_seconds: 3  # Write operation timeout
  pool_size: 128            # Connection pool size
  min_idle_conns: 10        # Minimum idle connections
```

### Connection Initialization

```go
// backend/internal/repository/redis.go
redis.NewClient(&redis.Options{
    Addr:         fmt.Sprintf("%s:%d", cfg.Host, cfg.Port),
    Password:     cfg.Password,
    DB:           cfg.DB,
    DialTimeout:  time.Duration(cfg.DialTimeoutSeconds) * time.Second,
    ReadTimeout:  time.Duration(cfg.ReadTimeoutSeconds) * time.Second,
    WriteTimeout: time.Duration(cfg.WriteTimeoutSeconds) * time.Second,
    PoolSize:     cfg.PoolSize,
    MinIdleConns: cfg.MinIdleConns,
})
```

---

## Key Patterns

### Key Naming Convention

Redis keys follow a consistent `prefix:category:identifier` pattern:

| Category | Prefix Pattern | Example | Purpose |
|----------|----------------|---------|---------|
| Billing | `billing:balance:{userID}` | `billing:balance:12345` | User balance cache |
| Billing | `billing:sub:{userID}:{groupID}` | `billing:sub:12345:67890` | Subscription cache |
| Concurrency | `concurrency:account:{id}` | `concurrency:account:67890` | Account concurrency slots |
| Concurrency | `concurrency:user:{id}` | `concurrency:user:12345` | User concurrency slots |
| Sticky Session | `sticky_session:{groupID}:{hash}` | `sticky_session:100:abc123` | Session affinity |
| Rate Limit | `apikey:ratelimit:{userID}` | `apikey:ratelimit:12345` | API key creation limit |
| Rate Limit | `rate_limit:{key}:{ip}` | `rate_limit:login:192.168.1.1` | IP rate limiting |
| Email Verify | `verify_code:{email}` | `verify_code:user@example.com` | Verification code |
| Redeem | `redeem:ratelimit:{userID}` | `redeem:ratelimit:12345` | Redeem rate limit |
| Redeem | `redeem:lock:{code}` | `redeem:lock:CODE123` | Redeem distributed lock |
| Fingerprint | `fingerprint:{accountID}` | `fingerprint:67890` | Account identity |
| Gemini Token | `gemini:token:{cacheKey}` | `gemini:token:acc_67890` | OAuth token cache |
| Temp Unsched | `temp_unsched:account:{id}` | `temp_unsched:account:67890` | Scheduling state |
| Update Info | `update:latest` | `update:latest` | Update notification |
| API Daily Usage | `{apiKeyString}` | `sk-abc123...` | Daily API usage count |

---

## Data Structures

### Strings

Used for simple key-value storage.

```
# User balance
billing:balance:12345 = "100.50"

# API key daily usage
sk-abc123def456 = "150"

# Rate limit counter
rate_limit:login:192.168.1.1 = "5"
TTL: 60 seconds
```

### Hashes

Used for structured data with multiple fields.

```
# Subscription cache
HGETALL billing:sub:12345:67890
{
  "status": "active",
  "expires_at": "2024-12-31T23:59:59Z",
  "daily_usage": "15.50",
  "weekly_usage": "80.25",
  "monthly_usage": "320.75",
  "version": "1"
}
TTL: 5 minutes
```

### Sorted Sets

Used for ordered collections with timestamp scores.

```
# Concurrency slots (members=requestID, scores=timestamp)
ZRANGE concurrency:account:67890 0 -1 WITHSCORES
1) "req_abc123" 1672531200
2) "req_def456" 1672531260
3) "req_ghi789" 1672531320

# Expired slots cleaned automatically
ZREMRANGEBYSCORE concurrency:account:67890 0 {now_ttl}
```

---

## Usage by Area

### 1. Concurrency Control

**File:** `internal/repository/concurrency_cache.go`

Controls concurrent requests per account and per user.

**Key Patterns:**
- `concurrency:account:{id}` - Account-level concurrency
- `concurrency:user:{id}` - User-level concurrency

**Data Structure:** Sorted Set
- **Member:** Request ID (UUID)
- **Score:** Expiration timestamp

**Operations:**
- Acquire slot atomically (Lua script)
- Count active slots (with auto-cleanup)
- Release slot on completion
- Wait queue management

**Lua Scripts:**

```lua
-- Acquire slot (check limit + add with timestamp)
local count = redis.call('ZCARD', KEYS[1])
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[2])
if count < tonumber(ARGV[1]) then
  redis.call('ZADD', KEYS[1], ARGV[3], ARGV[4])
  return 1
end
return 0

-- Count active slots (cleanup expired)
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1])
return redis.call('ZCARD', KEYS[1])
```

---

### 2. Billing & Subscription Cache

**File:** `internal/repository/billing_cache.go`

Caches user balance and subscription data to reduce database load.

**Key Patterns:**
- `billing:balance:{userID}` - User balance
- `billing:sub:{userID}:{groupID}` - Subscription data

**Data Structure:**
- Balance: String (decimal value)
- Subscription: Hash with multiple fields

**Operations:**
- Get/Set balance with atomic deduction (Lua)
- Get/Set subscription with usage tracking
- Invalidate on changes

**Lua Scripts:**

```lua
-- Atomic balance deduction
local current = redis.call('GET', KEYS[1])
if current and tonumber(current) >= tonumber(ARGV[1]) then
  redis.call('SET', KEYS[1], tonumber(current) - tonumber(ARGV[1]))
  return 1
end
return 0

-- Update subscription usage
local current = redis.call('HGET', KEYS[1], ARGV[1])
if current then
  local new_val = tonumber(current) + tonumber(ARGV[2])
  redis.call('HSET', KEYS[1], ARGV[1], new_val)
  return new_val
end
return nil
```

---

### 3. Rate Limiting

**File:** `internal/middleware/rate_limiter.go`

Implements sliding window rate limiting for various endpoints.

**Key Patterns:**
- `rate_limit:{endpoint}:{ip}` - IP-based rate limit
- `apikey:ratelimit:{userID}` - API key creation rate limit
- `redeem:ratelimit:{userID}` - Redeem attempt rate limit

**Data Structure:** String with TTL

**Implementation:**
```go
// Increment counter and set TTL atomically
pipe := rdb.Pipeline()
pipe.Incr(ctx, key)
pipe.Expire(ctx, key, windowDuration)
results, _ := pipe.Exec(ctx)
count := results[0].(*redis.IntCmd).Val()
```

**Configurable Limits:**
| Endpoint | Limit | Window |
|----------|-------|--------|
| Login | 10 attempts | 1 minute |
| Register | 3 attempts | 1 hour |
| API Key Creation | 5 keys | 24 hours |
| Redeem Code | 5 attempts | 24 hours |

---

### 4. API Key Management

**File:** `internal/repository/api_key_cache.go**

Tracks API key creation and daily usage.

**Key Patterns:**
- `apikey:ratelimit:{userID}` - Creation rate limit
- `{apiKeyValue}` - Daily usage counter

**Data Structure:** String counters

**TTL:**
- Creation rate limit: 24 hours
- Daily usage: 1 hour (resets daily)

---

### 5. Sticky Session Management

**File:** `internal/repository/gateway_cache.go`

Maintains session affinity for load balancing across multiple accounts.

**Key Pattern:** `sticky_session:{groupID}:{sessionHash}`

**Session Hash:** Computed from:
- User ID
- API Key ID
- Client identifier (IP/User-Agent)

**Data Structure:** String (account ID)

**Purpose:** Ensures requests from the same session go to the same upstream account for conversation continuity.

---

### 6. Email Verification

**File:** `internal/repository/email_cache.go`

Stores email verification codes with metadata.

**Key Pattern:** `verify_code:{email}`

**Data Structure:** JSON-encoded verification data
```json
{
  "code": "123456",
  "attempts": 1,
  "expires_at": "2024-01-15T10:35:00Z"
}
```

**TTL:** Configurable (typically 5-15 minutes)

---

### 7. Redeem Code System

**File:** `internal/repository/redeem_cache.go`

Manages redeem code rate limiting and distributed locking.

**Key Patterns:**
- `redeem:ratelimit:{userID}` - Attempt rate limit
- `redeem:lock:{code}` - Distributed lock (SETNX)

**Data Structure:** String

**TTL:**
- Rate limit: 24 hours
- Lock: 10 seconds (prevents double-spending)

**Implementation:**
```go
// Acquire lock using SETNX
locked, _ := rdb.SetNX(ctx, lockKey, "1", 10*time.Second).Result()
if !locked {
    return errors.New("redeem in progress")
}
defer rdb.Del(ctx, lockKey)
```

---

### 8. OAuth Token Management

**File:** `internal/repository/gemini_token_cache.go`

Caches OAuth tokens to reduce provider API calls.

**Key Pattern:** `gemini:token:{cacheKey}`

**Cache Key Components:**
- Account ID
- OAuth type (code_assist/ai_studio)

**Data Structure:** JSON-encoded token data
```json
{
  "access_token": "ya29.abc123...",
  "refresh_token": "refresh_token",
  "expires_at": "2024-01-15T10:30:00Z",
  "token_type": "Bearer"
}
```

**TTL:** Configurable (typically until token expires)

---

### 9. Temporary Account Scheduling

**File:** `internal/repository/temp_unsched_cache.go**

Manages temporary scheduling restrictions for accounts.

**Key Pattern:** `temp_unsched:account:{accountID}`

**Data Structure:** JSON-encoded state
```json
{
  "until": "2024-01-15T10:30:00Z",
  "reason": "rate_limited"
}
```

**Behavior:** Only extends expiration time, never reduces it (prevents race conditions)

**Lua Script:**
```lua
-- Conditional update (only extend, not reduce)
local current = redis.call('GET', KEYS[1])
if not current or tonumber(current) < tonumber(ARGV[1]) then
  redis.call('SET', KEYS[1], ARGV[1])
  redis.call('EXPIREAT', KEYS[1], ARGV[1])
  return 1
end
return 0
```

---

### 10. Update Management

**File:** `internal/repository/update_cache.go**

Caches update notification information.

**Key Pattern:** `update:latest`

**Data Structure:** JSON-encoded update info
```json
{
  "version": "1.1.0",
  "release_url": "https://github.com/...",
  "published_at": "2024-01-15T00:00:00Z",
  "release_notes": "New features"
}
```

**TTL:** 1 hour

---

### 11. Account Fingerprinting

**File:** `internal/repository/identity_cache.go**

Stores account identity fingerprints for security tracking.

**Key Pattern:** `fingerprint:{accountID}`

**Data Structure:** JSON-encoded fingerprint data

**TTL:** 24 hours

---

## TTL Configuration

### Default TTL Values

| Cache Type | TTL | Config Source |
|------------|-----|----------------|
| User Balance | 5 minutes | Constant |
| Subscription Data | 5 minutes | Constant |
| Concurrency Slots | Dynamic (configurable) | `gateway.concurrency_slot_ttl_minutes` (default: 30) |
| Sticky Session | Dynamic | `gateway.scheduling.sticky_session_wait_timeout` |
| Rate Limit Counter | Window duration | Per-endpoint config |
| API Key Creation | 24 hours | Constant |
| API Key Daily Usage | 1 hour | Constant |
| Email Verify Code | 5-15 minutes | Email service config |
| Redeem Lock | 10 seconds | Constant |
| Fingerprint | 24 hours | Constant |
| Gemini Token | Until expiration | Token expiry |
| Update Info | 1 hour | Constant |
| Temp Unscheduled | Until time | Dynamic |

### Configurable TTLs from YAML

```yaml
gateway:
  # Concurrency slot expiration time
  concurrency_slot_ttl_minutes: 30

  # Sticky session TTL
  scheduling:
    sticky_session_wait_timeout: 300      # 5 minutes
    fallback_wait_timeout: 60              # 1 minute
```

---

## Lua Scripts

### Script 1: Acquire Concurrency Slot

**Purpose:** Atomically check concurrency limit and acquire slot

```lua
-- KEYS[1]: concurrency key (e.g., "concurrency:account:123")
-- ARGV[1]: max concurrency
-- ARGV[2]: current timestamp (for cleanup)
-- ARGV[3]: expiration timestamp
-- ARGV[4]: request ID

local count = redis.call('ZCARD', KEYS[1])
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[2])

if count < tonumber(ARGV[1]) then
  redis.call('ZADD', KEYS[1], ARGV[3], ARGV[4])
  return 1  -- success
end

return 0  -- limit exceeded
```

### Script 2: Count Active Slots

**Purpose:** Count active slots with expired cleanup

```lua
-- KEYS[1]: concurrency key
-- ARGV[1]: current timestamp (for cleanup)

redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1])
return redis.call('ZCARD', KEYS[1])
```

### Script 3: Deduct Balance

**Purpose:** Atomically deduct from cached balance

```lua
-- KEYS[1]: balance key
-- ARGV[1]: amount to deduct

local current = redis.call('GET', KEYS[1])
if current then
  local balance = tonumber(current)
  local deduct = tonumber(ARGV[1])
  if balance >= deduct then
    redis.call('SET', KEYS[1], balance - deduct)
    return 1  -- success
  end
end
return 0  -- insufficient funds
```

### Script 4: Update Subscription Usage

**Purpose:** Increment usage metric with optional cap

```lua
-- KEYS[1]: subscription key
-- ARGV[1]: field name (e.g., "daily_usage")
-- ARGV[2]: increment amount
-- ARGV[3]: optional cap (0 = no cap)

local current = redis.call('HGET', KEYS[1], ARGV[1])
if current then
  local new_val = tonumber(current) + tonumber(ARGV[2])
  local cap = tonumber(ARGV[3])

  if cap > 0 and new_val > cap then
    new_val = cap
  end

  redis.call('HSET', KEYS[1], ARGV[1], new_val)
  return new_val
end

return nil
```

### Script 5: Temporary Unsched Conditional Update

**Purpose:** Only extend expiration, never reduce

```lua
-- KEYS[1]: temp unsched key
-- ARGV[1]: new expiration timestamp

local current = redis.call('GET', KEYS[1])
if not current or tonumber(current) < tonumber(ARGV[1]) then
  redis.call('SET', KEYS[1], ARGV[1])
  redis.call('EXPIREAT', KEYS[1], ARGV[1])
  return 1  -- updated
end

return 0  -- not updated (existing is later)
```

---

## Cache Invalidation

### Explicit Invalidation

```go
// Invalidate user balance
func (c *BillingCache) InvalidateUserBalance(ctx context.Context, userID int64) {
    key := fmt.Sprintf("billing:balance:%d", userID)
    c.rdb.Del(ctx, key)
}

// Invalidate subscription
func (c *BillingCache) InvalidateSubscriptionCache(ctx context.Context, userID, groupID int64) {
    key := fmt.Sprintf("billing:sub:%d:%d", userID, groupID)
    c.rdb.Del(ctx, key)
}
```

### TTL-Based Expiration

Most caches use TTL for automatic expiration:
- Balance/Subscription: 5 minutes
- Rate limits: Window duration
- Verification codes: Short-lived (minutes)
- Concurrency slots: Dynamic (based on request duration)

### Time-Based Cleanup

Concurrency slots use timestamp-based cleanup:
```lua
-- Remove slots with expiration < current_time
ZREMRANGEBYSCORE key 0 {now_timestamp}
```

---

## Performance

### Connection Pooling

**Configuration:**
```yaml
redis:
  pool_size: 128        # Total connections
  min_idle_conns: 10    # Warm connections
```

**Benefits:**
- Reduces connection overhead
- Maintains warm connections for rapid requests
- Prevents connection storms

### Pipeline Operations

Batch multiple operations for network efficiency:

```go
pipe := rdb.Pipeline()
pipe.Incr(ctx, key)
pipe.Expire(ctx, key, ttl)
pipe.HGet(ctx, otherKey, field)
_, err := pipe.Exec(ctx)
```

### Atomic Operations

Lua scripts ensure atomicity without network round-trips:
- Concurrency slot acquisition
- Balance deduction
- Usage updates

### Graceful Degradation

Some operations continue on Redis failure:
- Rate limiter: Allows request if Redis is down
- Billing: Falls back to database

---

## Operations

### Monitoring Redis

```bash
# Check Redis info
redis-cli INFO stats

# Monitor commands in real-time
redis-cli MONITOR

# Check memory usage
redis-cli INFO memory

# Check connected clients
redis-cli CLIENT LIST

# Check slow log
redis-cli SLOWLOG GET 10
```

### Common Operations

```bash
# View all keys (use carefully in production)
redis-cli KEYS "*"

# View specific pattern
redis-cli KEYS "billing:*"

# Get value
redis-cli GET "billing:balance:12345"

# Get hash fields
redis-cli HGETALL "billing:sub:12345:67890"

# View sorted set with scores
redis-cli ZRANGE "concurrency:account:67890" 0 -1 WITHSCORES

# Check TTL
redis-cli TTL "billing:balance:12345"

# Set value
redis-cli SET "test:key" "value" EX 300

# Delete key
redis-cli DEL "test:key"

# Flush database (use with caution!)
redis-cli FLUSHDB
```

### Debugging

```bash
# Check concurrency for an account
redis-cli ZRANGE "concurrency:account:67890" 0 -1 WITHSCORES

# Check rate limit status
redis-cli GET "rate_limit:login:192.168.1.1"

# Check sticky session
redis-cli GET "sticky_session:100:abc123"

# Monitor in real-time
redis-cli MONITOR | grep "billing"
```

### Health Check

```bash
# Test Redis connection
redis-cli PING

# Check response time
redis-cli --latency-history

# Check memory fragmentation
redis-cli INFO memory | grep mem_fragmentation_ratio
```

---

## Best Practices

### 1. Key Design

- **Use descriptive prefixes** for namespacing
- **Include entity IDs** for easy lookup
- **Avoid overly long keys** (performance impact)
- **Use consistent patterns** across similar features

### 2. TTL Management

- **Set appropriate TTLs** to prevent memory bloat
- **Use shorter TTLs** for frequently changing data
- **Use longer TTLs** for relatively static data
- **Consider cache warm-up** after restart

### 3. Error Handling

- **Implement graceful degradation** where possible
- **Log Redis errors** for monitoring
- **Use context timeouts** to prevent hangs
- **Retry transient errors** appropriately

### 4. Performance

- **Use pipelines** for batch operations
- **Prefer Lua scripts** for atomic operations
- **Avoid large values** (max 10MB recommended)
- **Monitor memory usage** and set maxmemory limit

### 5. Security

- **Use AUTH** in production
- **Run Redis on private network**
- **Disable dangerous commands** (FLUSHALL, FLUSHDB, CONFIG)
- **Use separate databases** for different environments

---

## Troubleshooting

### Common Issues

#### High Memory Usage

**Symptoms:** Redis using too much memory

**Solutions:**
```bash
# Check memory by key pattern
redis-cli --bigkeys --pattern "concurrency:*"

# Reduce TTL for non-critical caches
# Adjust concurrency_slot_ttl_minutes in config
```

#### Connection Pool Exhaustion

**Symptoms:** Timeout errors, slow responses

**Solutions:**
```yaml
redis:
  pool_size: 256        # Increase pool size
  min_idle_conns: 20    # More warm connections
  dial_timeout_seconds: 10
```

#### Stale Cache Issues

**Symptoms:** Old data being served

**Solutions:**
```bash
# Clear specific cache pattern
redis-cli --scan --pattern "billing:sub:*" | xargs redis-cli DEL

# Or restart Redis to clear all
redis-cli FLUSHDB
```

---

## See Also

- [Database Documentation](./database.md) - PostgreSQL schema
- [API Documentation](./api/index.md) - API endpoints
- [PRD Document](./prd.md) - Product requirements
