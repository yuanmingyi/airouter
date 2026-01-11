# Configuration Management Module

## Module Overview

Handles system configuration through YAML files, environment variables, and runtime settings management.

---

## Configuration Requirements

### Requirements

| ID | Description | Priority |
|----|-------------|----------|
| CFG-001 | YAML-based configuration file | P0 |
| CFG-002 | Environment variable override | P0 |
| CFG-003 | Configuration validation | P0 |
| CFG-004 | Feature flags support | P1 |
| CFG-005 | Setup wizard for initial configuration | P0 |

---

## Configuration File

### File Location

**Default:** `./config.yaml`

**Environment Override:** `CONFIG_PATH` environment variable

**Example:** `CONFIG_PATH=/etc/sub2api/config.yaml`

### Configuration Structure

```yaml
# Server Configuration
server:
  host: "0.0.0.0"
  port: 8080
  mode: "release"  # debug, release
  trusted_proxies:
    - "127.0.0.1"
    - "10.0.0.0/8"

# Database Configuration
database:
  host: "localhost"
  port: 3306
  user: "sub2api"
  password: "${DB_PASSWORD}"  # Environment variable
  database: "sub2api"
  max_open_conns: 100
  max_idle_conns: 10
  conn_max_lifetime: 3600  # seconds

# Redis Configuration
redis:
  host: "localhost"
  port: 6379
  password: "${REDIS_PASSWORD}"
  db: 0
  pool_size: 100

# JWT Configuration
jwt:
  secret: "${JWT_SECRET}"  # Min 32 bytes
  expiration: 24h  # Max 24 hours
  issuer: "sub2api"

# Gateway Configuration
gateway:
  timeout:
    connect: 30s
    request_header: 60s
    response_header: 60s
  connection_pool:
    max_idle_conns: 100
    max_idle_conns_per_host: 10
    idle_conn_timeout: 90s
  request_size_limit: 104857600  # 100MB
  sse_line_limit: 1048576  # 1MB

# Security Configuration
security:
  cors:
    allowed_origins:
      - "https://example.com"
    allowed_methods:
      - "GET"
      - "POST"
      - "PUT"
      - "DELETE"
    allowed_headers:
      - "Authorization"
      - "Content-Type"
    max_age: 86400
  url_allowlist:
    - "https://api.anthropic.com/*"
    - "https://api.openai.com/*"
  response_headers:
    remove:
      - "Server"
      - "X-Powered-By"
  trusted_proxies:
    - "127.0.0.1"
    - "10.0.0.0/8"

# Pricing Configuration
pricing:
  remote_url: "https://example.com/pricing.json"
  update_interval: 1h
  fallback_embedded: true

# Rate Limiting Configuration
rate_limiting:
  default_user_concurrency: 5
  default_account_concurrency: 3
  slot_ttl: 300s
  queue_max_wait: 300s
  queue_ping_interval: 15s

# Logging Configuration
logging:
  level: "INFO"  # DEBUG, INFO, WARN, ERROR, FATAL
  format: "json"
  output: "stdout"
```

---

## Environment Variables

### Variable Override Pattern

Any YAML value can be overridden via environment variables:

**Pattern:** `SECTION__KEY=value`

**Examples:**
```bash
SERVER__PORT=9090
DATABASE__HOST=db.example.com
DATABASE__PASSWORD=secret123
JWT__SECRET=your-secret-key-min-32-bytes
```

### Required Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `DB_PASSWORD` | Database password | `secret123` |
| `REDIS_PASSWORD` | Redis password | `secret456` |
| `JWT_SECRET` | JWT signing secret (min 32 bytes) | `your-super-secret-key-at-least-32-bytes-long` |

---

## Configuration Validation

### Validation Rules

**Server Configuration:**
- Port: 1-65535
- Mode: `debug`, `release`, `test`
- Host: Valid IP or hostname

**Database Configuration:**
- Port: 1-65535
- Max connections: 1-10000
- Connection lifetime: 60-86400 seconds

**Security Configuration:**
- JWT secret: Minimum 32 bytes
- CORS origins: Valid URLs
- Trusted proxies: Valid CIDR notation

### Validation Errors

**Behavior:**
- Fail fast on startup
- Clear error messages
- Show invalid values
- Suggest corrections

---

## Feature Flags

### Flag Configuration

```yaml
feature_flags:
  linuxdo_oauth: true
  captcha_enabled: true
  registration_enabled: true
  simple_mode: false
```

### Flag Types

| Flag | Type | Description |
|------|------|-------------|
| `linuxdo_oauth` | boolean | Enable LinuxDo OAuth SSO |
| `captcha_enabled` | boolean | Enable CAPTCHA on register/login |
| `registration_enabled` | boolean | Allow new user registration |
| `simple_mode` | boolean | Enable simple mode (no billing) |

---

## Run Modes

### Standard Mode (Default)

**Features:**
- Full billing and balance tracking
- Subscription management
- All payment features
- Complete SaaS functionality

**Configuration:**
```yaml
run_mode: "standard"
simple_mode_confirm: false
```

### Simple Mode

**Features:**
- No billing/balance checks
- No subscription management
- Simplified deployment
- For internal/private use

**Configuration:**
```yaml
run_mode: "simple"
simple_mode_confirm: true  # Required in production
```

**Production Safety:**
- Simple mode requires explicit confirmation
- Prevents accidental deployment
- Clear warning in logs

---

## Setup Wizard

### Initial Setup Flow

1. **Welcome Screen**
   - Introduction to Sub2API
   - License acceptance

2. **Database Configuration**
   - Connection details
   - Test connection

3. **Admin Account**
   - Create admin user
   - Set password

4. **Basic Configuration**
   - Server settings
   - Security settings

5. **Complete Setup**
   - Generate config.yaml
   - Start services

---

## API Endpoints

### Configuration Endpoints (Admin Only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/settings` | Get all settings |
| PUT | `/api/v1/admin/settings` | Update settings |
| POST | `/api/v1/admin/settings/validate` | Validate configuration |

See [Admin Settings API](../api/admin/settings.md) for details.

---

## Configuration Reload

### Hot Reload

**Supported Settings:**
- Feature flags
- Rate limits
- Logging level
- CORS configuration

**Requires Restart:**
- Database configuration
- Server host/port
- JWT secret
- Redis configuration

### Reload Command

```bash
# Send SIGHUP to reload configuration
kill -HUP <pid>

# Or use admin API
curl -X POST http://localhost:8080/api/v1/admin/settings/reload \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

## Best Practices

### Development
- Use `config.example.yaml` as template
- Never commit secrets to repository
- Use environment variables for sensitive data
- Document all configuration options

### Production
- Use strong secrets (min 32 bytes)
- Enable HTTPS
- Restrict trusted proxies
- Regular configuration audits
- Backup configuration files

---

## See Also

- [Security Module](./security.md) - Security configuration
- [Database Documentation](../database.md) - Database configuration
- [Redis Documentation](../redis.md) - Redis configuration
