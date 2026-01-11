# Rate Limiting & Concurrency Control Module

## Module Overview

Manages rate limiting, concurrency control, and request queuing for the gateway to ensure fair resource allocation and system stability.

---

## Rate Limiting

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| RL-001 | Per-user rate limiting | P0 |
| RL-002 | Per-account rate limiting | P0 |
| RL-003 | Per-API key rate limiting | P0 |
| RL-004 | Overload cooldown (529 error handling) | P0 |
| RL-005 | Dynamic rate adjustment | P2 |

### Rate Limiting Strategy

#### Per-User Rate Limiting
- Requests per minute/hour/day
- Configurable per user
- Admin override capability
- Rate limit headers in response

#### Per-Account Rate Limiting
- Protect upstream accounts from abuse
- Respect platform-specific limits
- Automatic cooldown on 429 errors
- Recovery with exponential backoff

#### Per-API Key Rate Limiting
- Independent of user limits
- Prevent single key abuse
- Configurable per key
- Usage tracking per key

### Rate Limit Response

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 50
X-RateLimit-Reset: 1640995200
Retry-After: 60
```

**Response Codes:**
- `429 Too Many Requests` - Rate limit exceeded
- `503 Service Unavailable` - Overloaded

---

## Concurrency Control

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| RL-101 | User concurrency limits (configurable) | P0 |
| RL-102 | Account concurrency limits | P0 |
| RL-103 | Waiting queue with SSE ping | P0 |
| RL-104 | Slot reservation system | P0 |
| RL-105 | Concurrency slot TTL management | P0 |

### Concurrency Limits

#### User Concurrency
- Maximum simultaneous requests per user
- Default: 5 concurrent requests
- Configurable per user
- Admin override capability

#### Account Concurrency
- Maximum simultaneous requests per account
- Default: 3 concurrent requests
- Prevents account overload
- Respects upstream limits

### Slot Reservation System

**Reservation Flow:**
1. Request arrives
2. Check available user slots
3. Check available account slots
4. Reserve slots atomically
5. Process request
6. Release slots on completion

**Slot TTL:**
- Slot timeout: 5 minutes (configurable)
- Automatic release on timeout
- Prevents zombie slots
- Cleanup of stale reservations

### Waiting Queue

**Queue Behavior:**
- SSE-based queue notification
- Ping interval: 15 seconds
- Max queue wait: 5 minutes (configurable)
- Automatic rejection on timeout

**Queue Position:**
```
event: queue_update
data: {"position": 3, "estimated_wait": 45}
```

---

## Overload Handling

### Overload Detection

**Triggers:**
- Upstream 529/429 errors
- High response times
- Connection failures
- Rate limit exceeded

### Overload Response

**Immediate Actions:**
- Mark account as rate limited
- Set cooldown expiration
- Redirect to healthy accounts
- Return 503 with retry-after

**Recovery:**
- Exponential backoff
- Gradual traffic restoration
- Health check verification
- Auto-clear on success

---

## Redis Implementation

### Key Patterns

```
# Rate limiting
ratelimit:user:{user_id}:{window} -> counter
ratelimit:account:{account_id}:{window} -> counter
ratelimit:key:{key_id}:{window} -> counter

# Concurrency
concurrency:user:{user_id} -> Set of request IDs
concurrency:account:{account_id} -> Set of request IDs

# Overload
overload:account:{account_id} -> cooldown expiration timestamp
```

### Lua Scripts

**Acquire Slot:**
```lua
-- Check and reserve concurrency slot
-- Returns: {success, current_count}
```

**Release Slot:**
```lua
-- Release reserved slot with cleanup
-- Returns: {released, remaining_count}
```

---

## API Endpoints

Rate limiting is enforced automatically on all gateway endpoints. Admin endpoints for configuration:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/users/:id/concurrency` | Get user concurrency |
| PUT | `/api/v1/admin/users/:id/concurrency` | Update user concurrency |

---

## Configuration

### Configurable Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| user.concurrency.default | Default user concurrency | 5 |
| account.concurrency.default | Default account concurrency | 3 |
| slot.ttl | Slot timeout in seconds | 300 |
| queue.max_wait | Max queue wait in seconds | 300 |
| queue.ping_interval | SSE ping interval in seconds | 15 |

---

## See Also

- [Gateway Module](./gateway.md) - Request scheduling
- [Account Management Module](./account-management.md) - Account health
- [Redis Documentation](../redis.md) - Redis key patterns
