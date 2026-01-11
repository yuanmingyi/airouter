# Sub2API Backend API Documentation

## Overview

Sub2API Backend is a multi-platform AI service proxy that provides unified access to Claude, OpenAI, Gemini, Kimi, MiniMax, and Antigravity APIs through a single gateway. The system supports user management, API key authentication, group-based routing, usage tracking, and comprehensive admin panel.

## Base URLs

| Environment | Base URL |
|-------------|----------|
| Local | `http://localhost:8080` |
| Production | (Configured via `server.host` and `server.port`) |

## Documentation Modules

### Common Reference

- [Common Reference](./common.md) - Authentication, errors, pagination, response formats

### User APIs

- [Authentication](./authentication.md) - User registration, login, OAuth
- [User Management](./user.md) - User profile, password management
- [API Keys](./api-keys.md) - API key CRUD operations
- [Usage Tracking](./usage.md) - Usage statistics and history
- [Subscriptions](./subscriptions.md) - User subscriptions and progress
- [Redeem Codes](./redeem.md) - Redeem code operations

### Gateway APIs

- [Gateway Endpoints](./gateway.md) - Claude, OpenAI, Gemini, Antigravity proxy APIs

### Admin APIs

- [Admin Dashboard](./admin/dashboard.md) - Statistics and analytics
- [User Management](./admin/users.md) - User CRUD and management
- [Group Management](./admin/groups.md) - Group configuration
- [Account Management](./admin/accounts.md) - AI service account management
- [OAuth Management](./admin/oauth.md) - OAuth operations
- [Proxy Management](./admin/proxies.md) - Proxy configuration
- [Redeem Codes](./admin/redeem-codes.md) - Redeem code management
- [Promo Codes](./admin/promo-codes.md) - Promotional code management
- [System Settings](./admin/settings.md) - System configuration
- [System Management](./admin/system.md) - Updates, version, restart
- [Subscription Management](./admin/subscriptions.md) - Subscription administration
- [Usage Management](./admin/usage.md) - Usage analytics
- [User Attributes](./admin/user-attributes.md) - Custom user attributes

### Infrastructure Documentation

- [Database Documentation](../database.md) - MySQL schema, entities, relationships, indexes, migrations
- [Redis Documentation](../redis.md) - Redis key patterns, caching strategies, Lua scripts, operations
- [PRD](../prd.md) - Product Requirements Document with technical architecture

---

## Quick Links

| Feature | Description | Link |
|---------|-------------|------|
| Authentication | Register, login, OAuth flows | [Authentication](./authentication.md) |
| API Keys | Create and manage API keys | [API Keys](./api-keys.md) |
| Gateway | Claude, OpenAI, Gemini APIs | [Gateway](./gateway.md) |
| Usage | View usage statistics | [Usage](./usage.md) |
| Admin | Full admin documentation | [Admin Index](./admin/index.md) |

---

## Support

For issues or questions, please refer to the main project [README](../README.md) or open an issue on GitHub.
