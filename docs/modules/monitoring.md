# Monitoring & Analytics Module

## Module Overview

Provides system monitoring, usage analytics, logging, and health check capabilities for the Sub2API platform.

---

## Usage Monitoring

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| MON-001 | Real-time usage metrics dashboard | P0 |
| MON-002 | Request-level logging | P0 |
| MON-003 | Token usage aggregation | P0 |
| MON-004 | Cost analysis reports | P0 |
| MON-005 | User agent and IP tracking | P0 |

### Dashboard Metrics

**Real-time Metrics:**
- Total requests (current)
- Active users (current)
- Total cost (today/week/month)
- Average response time
- Error rate
- Model distribution
- Account health status

**Aggregation Levels:**
- Per user
- Per API key
- Per account
- Per model
- Per group
- Global (all users)

### Usage Analytics

**Token Usage:**
- Input vs output tokens
- Cache token savings
- Token usage over time
- Model comparison

**Cost Analysis:**
- Cost per model
- Cost per user
- Cost over time
- Budget utilization

**Request Analytics:**
- Request volume
- Success rate
- Error distribution
- Response time percentiles

---

## System Monitoring

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| MON-101 | Health check endpoints | P0 |
| MON-102 | Account health monitoring | P0 |
| MON-103 | Database connection monitoring | P0 |
| MON-104 | Redis connection monitoring | P0 |
| MON-105 | Upstream service monitoring | P0 |

### Health Checks

**Endpoints:**

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Basic health check |
| `GET /health/detailed` | Detailed health status |
| `GET /health/ready` | Readiness probe |
| `GET /health/live` | Liveness probe |

**Health Components:**
- Database connectivity
- Redis connectivity
- Upstream service availability
- Disk space
- Memory usage
- CPU usage

### Account Health Monitoring

**Health Indicators:**
- Last successful request time
- Error rate (rolling 5 minutes)
- Current status (active/error/disabled)
- Rate limit status
- Upstream response time

**Health States:**
- **Healthy:** Requests succeeding
- **Degraded:** High error rate or slow responses
- **Error:** Repeated failures
- **Disabled:** Manually disabled

---

## Logging

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| MON-201 | Structured logging (JSON) | P0 |
| MON-202 | Error logging with stack traces | P0 |
| MON-203 | Audit logging for admin actions | P0 |
| MON-204 | Security event logging | P0 |
| MON-205 | Configurable log levels | P0 |

### Log Levels

| Level | Description | Usage |
|-------|-------------|-------|
| DEBUG | Detailed debugging info | Development |
| INFO | General informational messages | Production |
| WARN | Warning messages | Production |
| ERROR | Error events | Production |
| FATAL | Critical failures | Production |

### Log Structure

**Request Log Entry:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "request_id": "req_abc123",
  "user_id": 1,
  "api_key_id": 5,
  "account_id": 10,
  "model": "claude-3-sonnet-20240229",
  "input_tokens": 100,
  "output_tokens": 200,
  "duration_ms": 1500,
  "status": "success",
  "ip_address": "192.168.1.1",
  "user_agent": "Mozilla/5.0..."
}
```

### Audit Logging

**Admin Actions:**
- User creation/modification/deletion
- Balance adjustments
- Account modifications
- Group changes
- Configuration updates

**Audit Log Entry:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "admin_id": 1,
  "action": "user.balance.update",
  "target_type": "user",
  "target_id": 5,
  "changes": {"balance": {"from": 10.0, "to": 20.0}},
  "ip_address": "192.168.1.100"
}
```

### Security Event Logging

**Security Events:**
- Failed login attempts
- Suspicious activity
- Rate limit violations
- Unauthorized access attempts
- API key abuse

---

## Metrics Storage

### Redis Metrics

**Real-time Metrics:**
```
metrics:requests:total -> Counter
metrics:requests:success -> Counter
metrics:requests:failed -> Counter
metrics:tokens:input -> Counter
metrics:tokens:output -> Counter
metrics:cost:total -> Counter
```

**Time-series Data:**
```
metrics:requests:{date} -> Daily totals
metrics:cost:{user_id}:{date} -> Per-user daily cost
metrics:usage:{account_id}:{date} -> Per-account daily usage
```

### Database Aggregation

**Usage Logs Table:**
- Immutable request records
- Detailed token counts
- Cost breakdown
- Performance metrics
- User/IP tracking

**Aggregation Queries:**
- Daily/weekly/monthly summaries
- Per-user statistics
- Per-model statistics
- Cost analysis reports

---

## API Endpoints

### Monitoring Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/dashboard/stats` | Dashboard statistics |
| GET | `/api/v1/admin/dashboard/realtime` | Real-time metrics |
| GET | `/api/v1/admin/dashboard/usage-trend` | Usage trends |
| GET | `/api/v1/admin/usage` | Usage logs (paginated) |

See [Admin Dashboard API](../api/admin/dashboard.md) and [Admin Usage API](../api/admin/usage.md) for details.

---

## See Also

- [Gateway Module](./gateway.md) - Request logging integration
- [Billing Module](./billing.md) - Cost tracking
- [Redis Documentation](../redis.md) - Metrics key patterns
