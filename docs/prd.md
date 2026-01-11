# Sub2API Backend - Product Requirements Document (PRD)

## Document Information

| Field | Value |
|-------|-------|
| Product | Sub2API Backend |
| Version | 1.0 |
| Last Updated | 2025-01-11 |
| Status | Active |

---

## Executive Summary

Sub2API Backend is a Java-based API gateway platform designed to distribute and manage API quotas from AI service subscriptions (Claude, Gemini, OpenAI, etc.) to end users. The system acts as a proxy layer that handles authentication, billing, load balancing, request forwarding, and comprehensive account management.

### Core Value Propositions

1. **Multi-Platform Aggregation** - Unified gateway for multiple AI service providers
2. **Intelligent Scheduling** - Smart load balancing with sticky session support
3. **Precise Billing** - Token-level usage tracking and cost calculation
4. **Enterprise Security** - Comprehensive security features and access control
5. **High Availability** - Redundancy, failover, and circuit breaker patterns

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [User Personas](#2-user-personas)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [Technical Architecture](#5-technical-architecture)
6. [Data Model](#6-data-model)
7. [Security Requirements](#7-security-requirements)
8. [Integration Points](#8-integration-points)
9. [Future Enhancements](#9-future-enhancements)

---

## 1. Product Overview

### 1.1 Product Vision

To provide a scalable, secure, and intelligent API gateway platform that enables efficient distribution of AI service quotas while maintaining precise billing and usage tracking.

### 1.2 Target Markets

- **SaaS Providers**: Companies offering AI API services to customers
- **Enterprise Teams**: Internal teams managing shared AI service subscriptions
- **Individual Developers**: Developers managing multiple AI service accounts
- **MSPs**: Managed Service Providers offering AI API management

### 1.3 Supported AI Platforms

| Platform | Authentication | Features |
|----------|---------------|----------|
| Anthropic Claude | API Key, OAuth | Messages, Models, Streaming |
| OpenAI | API Key, OAuth | Chat, Completions, Embeddings |
| Google Gemini | OAuth (Code Assist, AI Studio) | Chat, Streaming, Image Generation |
| Kimi | API Key, OAuth | Chat, Streaming |
| MiniMax | API Key, OAuth | Chat, Streaming |
| Antigravity | OAuth | Chat, Image Generation |

---

## 2. User Personas

### 2.1 Primary Personas

| Persona | Description | Key Needs |
|---------|-------------|-----------|
| **Platform Administrator** | Manages the entire Sub2API instance | User management, billing oversight, system monitoring |
| **Account Manager** | Manages AI service provider accounts | Account health, quota tracking, proxy configuration |
| **End User** | Consumes AI services through API keys | API key management, usage tracking, balance monitoring |

### 2.2 Secondary Personas

| Persona | Description | Key Needs |
|---------|-------------|-----------|
| **Developer** | Integrates Sub2API into applications | API documentation, webhooks, SDK support |
| **Financial Analyst** | Reviews billing and usage data | Usage reports, cost analysis, export capabilities |

---

## 3. Functional Requirements

Sub2API Backend provides comprehensive functionality through the following modules:

### 3.1 Authentication & Authorization

**See [`modules/authentication.md`](modules/authentication.md)**

Handles user authentication, API key management, and authorization:
- Email/password authentication with BCrypt hashing
- JWT token-based session management
- LinuxDo Connect OAuth SSO integration
- Secure API key generation and validation
- Role-based access control (Admin/User)
- Group-based permissions

### 3.2 Account Management

**See [`modules/account-management.md`](modules/account-management.md)**

Manages AI service provider accounts:
- Multi-platform account support (Claude, OpenAI, Gemini, Kimi, MiniMax, Antigravity)
- Multiple auth types (API Key, OAuth, Cookie)
- Account health monitoring and status tracking
- OAuth token refresh and rotation
- Per-account proxy configuration
- Account scheduling and priority management

### 3.3 Gateway & Proxy Features

**See [`modules/gateway.md`](modules/gateway.md)**

Core proxy functionality for AI API requests:
- Claude, OpenAI, Gemini, and Antigravity API compatibility
- Intelligent account selection with sticky sessions
- Connection pooling and HTTP/2 support
- Request/response header filtering for security
- SSE streaming support
- Account failover and load balancing

### 3.4 Billing & Usage Tracking

**See [`modules/billing.md`](modules/billing.md)**

Token counting, cost calculation, and balance management:
- Wallet-based prepaid system
- Subscription model with daily/weekly/monthly limits
- Real-time token counting (input/output/cache)
- Per-request cost calculation with rate multipliers
- Usage caching and circuit breaker pattern
- Image generation pricing (1K, 2K, 4K tokens)

### 3.5 Rate Limiting & Concurrency

**See [`modules/rate-limiting.md`](modules/rate-limiting.md)**

Request throttling and concurrency control:
- Per-user, per-account, and per-API key rate limiting
- Configurable concurrency limits
- Waiting queue with SSE ping
- Slot reservation system with TTL management
- Overload cooldown and recovery (529 error handling)

### 3.6 User Management

**See [`modules/user-management.md`](modules/user-management.md)**

User CRUD operations and profile management:
- User registration with email verification
- User profile management (email, username, notes)
- User status management (active/disabled)
- Per-user concurrency limits
- Balance management (top-up/deduct)
- Custom user attributes support

### 3.7 Group Management

**See [`modules/group-management.md`](modules/group-management.md)**

User group configuration and management:
- Group creation with platform assignment
- Group-specific rate multipliers
- Subscription limits per group (daily/weekly/monthly)
- Image generation pricing per group
- Client restrictions (Claude Code only, exclusive groups)
- Fallback group configuration

### 3.8 Monitoring & Analytics

**See [`modules/monitoring.md`](modules/monitoring.md)**

System monitoring and usage analytics:
- Real-time usage metrics dashboard
- Request-level logging and token usage aggregation
- Health check endpoints
- Account health monitoring
- Structured logging (JSON) with audit trails
- Security event logging

### 3.9 Security Features

**See [`modules/security.md`](modules/security.md)**

Comprehensive security implementation:
- BCrypt password hashing (cost factor 10+)
- Secure random API key generation (256 bits)
- JWT signature validation
- CORS configuration with allowlist
- Content Security Policy (CSP) headers
- URL allowlist/SSRF protection
- Encrypted credential storage (AES-256-GCM)
- SQL injection protection (parameterized queries)
- XSS protection
- Turnstile CAPTCHA integration

### 3.10 Configuration Management

**See [`modules/configuration.md`](modules/configuration.md)**

System configuration and settings:
- YAML-based configuration file
- Environment variable override support
- Configuration validation on startup
- Feature flags support
- Setup wizard for initial configuration
- Hot reload for supported settings

### 3.11 Run Modes

- **Standard Mode**: Full SaaS features with billing
- **Simple Mode**: No billing for internal use (requires explicit confirmation in production)

### 3.12 Proxy Support

- HTTP/HTTPS proxy support
- SOCKS5 proxy support
- Per-account proxy assignment
- Proxy health checking
- Proxy rotation and failover

### 3.13 Image Generation

- Antigravity image generation support
- Gemini 1.5 Pro image generation
- Multiple resolution pricing (1K, 2K, 4K tokens)

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Requirement | Target | Priority |
|-------------|--------|----------|
| PERF-001 | API response time (gateway) | < 100ms (p50), < 500ms (p99) | P0 |
| PERF-002 | Concurrent request handling | 1000+ concurrent requests | P0 |
| PERF-003 | Connection pool efficiency | < 10ms connection reuse | P0 |
| PERF-004 | Database query performance | < 50ms (p95) | P0 |
| PERF-005 | Redis cache hit rate | > 90% | P0 |

### 4.2 Scalability

| Requirement | Target | Priority |
|-------------|--------|----------|
| SCAL-001 | Horizontal scaling support | Stateless design | P0 |
| SCAL-002 | Database connection pooling | Configurable pool sizes | P0 |
| SCAL-003 | Caching strategy | Redis-based distributed cache | P0 |
| SCAL-004 | Max upstream clients | 5000+ cached clients | P0 |

### 4.3 Reliability

| Requirement | Target | Priority |
|-------------|--------|----------|
| REL-001 | System uptime | 99.9% | P0 |
| REL-002 | Failover time | < 5 seconds | P0 |
| REL-003 | Data durability | ACID transactions | P0 |
| REL-004 | Graceful shutdown | Complete in-flight requests | P0 |

### 4.4 Availability

| Requirement | Target | Priority |
|-------------|--------|----------|
| AVAIL-001 | Gateway availability | 99.9% | P0 |
| AVAIL-002 | Database availability | 99.9% | P0 |
| AVAIL-003 | Redis availability | 99.9% | P0 |

### 4.5 Maintainability

| Requirement | Target | Priority |
|-------------|--------|----------|
| MAINT-001 | Code coverage | > 70% | P1 |
| MAINT-002 | Documentation | Complete API docs | P0 |
| MAINT-003 | Logging coverage | All critical paths | P0 |
| MAINT-004 | Database migrations | Version-controlled | P0 |

### 4.6 Compatibility

| Requirement | Target | Priority |
|-------------|--------|----------|
| COMP-001 | API compatibility | OpenAI/Claude/Gemini spec | P0 |
| COMP-002 | Database support | MySQL 8+ | P0 |
| COMP-003 | Redis support | Redis 7+ | P0 |
| COMP-004 | Java version | Java 17+ | P0 |

---

## 5. Technical Architecture

### 5.1 Architecture Pattern

**Clean Architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                        Handler Layer                        │
│                   (Spring MVC Controllers)                   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                       Service Layer                         │
│                   (Business Logic)                           │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                    Repository Layer                         │
│                  (Data Access - MyBatis-Plus)               │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                   Database Layer                            │
│                  (MySQL + Redis)                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Language | Java | 17+ |
| Web Framework | Spring Boot | Latest |
| ORM | MyBatis-Plus | Latest |
| Database | MySQL | 8+ |
| Cache | Redis | 7+ |
| DI Framework | Spring DI | - |
| Authentication | JWT | - |
| Password Hashing | BCrypt | - |

### 5.3 Key Components

#### 5.3.1 Handler Layer
- HTTP request handling with Spring Boot
- Middleware pipeline (auth, logging, rate limiting)
- Request validation and response formatting

#### 5.3.2 Service Layer
- Business logic implementation
- External API integration
- Token counting and billing calculation

#### 5.3.3 Repository Layer
- Data access abstraction
- JPA/Hibernate for database operations
- Redis caching operations

#### 5.3.4 Gateway Module
- Request proxying and routing
- Account scheduling and selection
- Streaming response handling

### 5.4 Data Flow

```
User Request
    │
    ▼
┌─────────────┐
│   Middleware│ (Auth, Rate Limit, Logging)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Handler   │ (Request Validation)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Service   │ (Business Logic, Billing)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Gateway   │ (Account Selection, Proxy)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Upstream AI │ (Claude, OpenAI, Gemini, etc.)
│   Provider  │
└─────────────┘
```

---

## 6. Data Model

**See [`docs/database.md`](database.md) for complete database documentation including:**
- All 15 entity definitions with full field specifications
- Entity relationships and foreign keys
- Indexes and constraints for performance
- Migration guide and versioning
- Performance optimization tips

**See [`docs/redis.md`](redis.md) for complete Redis documentation including:**
- 15+ key patterns with data structures
- Caching strategies and TTL configurations
- 5 Lua scripts for atomic operations
- Cache invalidation patterns
- Operations guide and monitoring

### Key Data Concepts

The system uses a dual-storage architecture:

1. **MySQL (Primary Database)** - Persistent storage for:
   - User accounts and credentials
   - API keys and subscriptions
   - AI service provider accounts
   - Usage logs and billing records
   - Configuration and settings

2. **Redis (Cache & State)** - High-performance layer for:
   - Concurrency control (per-user, per-account)
   - Billing calculations with caching
   - Sticky session mapping
   - OAuth token storage
   - Rate limiting and circuit breakers
   - Daily usage tracking

---

## 7. Security Requirements

### 7.1 Authentication Security

| Requirement | Implementation |
|-------------|----------------|
| Password Storage | Bcrypt with cost factor 10+ |
| JWT Secret | Minimum 32 bytes, randomly generated |
| Token Expiration | Maximum 24 hours |
| API Key Entropy | Minimum 256 bits |

### 7.2 Network Security

| Requirement | Implementation |
|-------------|----------------|
| TLS Encryption | HTTPS for all external endpoints |
| CORS | Configurable allowlist |
| CSP | Configurable Content-Security-Policy |
| URL Validation | Allowlist-based SSRF protection |

### 7.3 Rate Limiting

| Target | Limit |
|--------|-------|
| Login attempts | 5 per minute per IP |
| API requests | Per-user configurable |
| Concurrent requests | Per-user configurable |

### 7.4 Audit Requirements

| Event | Logging |
|-------|---------|
| User login/logout | Required |
| Admin actions | Required |
| API key creation/deletion | Required |
| Account modifications | Required |
| Billing transactions | Required |

---

## 8. Integration Points

### 8.1 External AI Services

| Service | Integration Type | Authentication |
|---------|-----------------|----------------|
| Anthropic Claude | REST API | API Key, OAuth |
| OpenAI | REST API | API Key, OAuth |
| Google Gemini | REST API | OAuth |
| Kimi | REST API | API Key, OAuth |
| MiniMax | REST API | API Key, OAuth |
| Antigravity | REST API | OAuth |

### 8.2 Internal Services

| Service | Protocol | Purpose |
|---------|----------|---------|
| MySQL | TCP | Data persistence |
| Redis | TCP | Caching and state |
| OAuth Providers | HTTPS | User authentication |

### 8.3 Webhooks (Future)

| Event | Payload Format |
|-------|----------------|
| Account expiry | JSON |
| Low balance | JSON |
| Usage threshold | JSON |

---

## 9. Future Enhancements

### 9.1 Planned Features

| Feature | Priority | Timeline |
|---------|----------|----------|
| Webhook notifications | P1 | Q2 2025 |
| Multi-region support | P2 | Q3 2025 |
| Advanced analytics | P1 | Q2 2025 |
| Custom middleware plugins | P2 | Q3 2025 |
| GraphQL API | P3 | Q4 2025 |

### 9.2 Under Consideration

| Feature | Status |
|---------|--------|
| gRPC support | Evaluation |
| Event streaming (Kafka) | Evaluation |
| Advanced rate limiting algorithms | Evaluation |
| ML-based scheduling | Research |

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **SaaS** | Software as a Service |
| **API Key** | Authentication token for API access |
| **OAuth** | Open standard for authorization |
| **SSE** | Server-Sent Events |
| **SSRF** | Server-Side Request Forgery |
| **CSP** | Content Security Policy |
| **CORS** | Cross-Origin Resource Sharing |
| **TTL** | Time To Live |
| **SSO** | Single Sign-On |
| **CRUD** | Create, Read, Update, Delete |

---

## Appendix B: References

| Document | Location |
|----------|----------|
| API Documentation | `/docs/api/` |
| Module Documentation | `/docs/modules/` |
| Database Documentation | `/docs/database.md` |
| Redis Documentation | `/docs/redis.md` |
| Database Schema | See database.md |
| Configuration Guide | `/deploy/config.example.yaml` |
| Deployment Guide | `/README.md` |

---

## Change History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-11 | - | Initial PRD creation |
| 1.1 | 2025-01-11 | - | Updated tech stack to Java/MySQL, reorganized documentation |
| 1.2 | 2025-01-11 | - | Simplified PRD with module documentation references |
