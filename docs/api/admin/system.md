# Admin System API

Base path: `/api/v1/admin/system`

System updates, version, and maintenance endpoints.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/admin/system/version` | Get version | Admin JWT |
| GET | `/api/v1/admin/system/check-updates` | Check updates | Admin JWT |
| POST | `/api/v1/admin/system/update` | Perform update | Admin JWT |
| POST | `/api/v1/admin/system/rollback` | Rollback | Admin JWT |
| POST | `/api/v1/admin/system/restart` | Restart service | Admin JWT |

---

## Table of Contents

- [Get Version](#1-get-version)
- [Check Updates](#2-check-updates)
- [Perform Update](#3-perform-update)
- [Rollback](#4-rollback)
- [Restart Service](#5-restart-service)

---

## 1. Get Version

Get system version information.

**Endpoint:** `GET /api/v1/admin/system/version`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "version": "1.0.0",
    "commit": "abc123def456",
    "build_time": "2024-01-01T00:00:00Z",
    "go_version": "go1.21.5"
  }
}
```

---

## 2. Check Updates

Check for available system updates.

**Endpoint:** `GET /api/v1/admin/system/check-updates`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "has_update": true,
    "current_version": "1.0.0",
    "latest_version": "1.1.0",
    "release_url": "https://github.com/Wei-Shaw/sub2api/releases/tag/v1.1.0",
    "release_notes": "New features and bug fixes",
    "published_at": "2024-01-15T00:00:00Z"
  }
}
```

---

## 3. Perform Update

Update the system to the latest version.

**Endpoint:** `POST /api/v1/admin/system/update`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "version": "1.1.0"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| version | string | No | Target version (default: latest) |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Update initiated successfully",
  "data": {
    "update_id": "update_abc123",
    "status": "downloading",
    "estimated_time_seconds": 60
  }
}
```

---

## 4. Rollback

Rollback to the previous version.

**Endpoint:** `POST /api/v1/admin/system/rollback`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Rollback initiated successfully",
  "data": {
    "previous_version": "1.0.0",
    "status": "restoring"
  }
}
```

---

## 5. Restart Service

Restart the Sub2API service.

**Endpoint:** `POST /api/v1/admin/system/restart`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Service restart initiated"
}
```

**Note:** The service will be temporarily unavailable during restart.

---

## Examples

### cURL Examples

```bash
# Get version
curl -X GET http://localhost:8080/api/v1/admin/system/version \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Check for updates
curl -X GET http://localhost:8080/api/v1/admin/system/check-updates \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Perform update
curl -X POST http://localhost:8080/api/v1/admin/system/update \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version": "1.1.0"}'

# Rollback
curl -X POST http://localhost:8080/api/v1/admin/system/rollback \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Restart service
curl -X POST http://localhost:8080/api/v1/admin/system/restart \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [Settings API](./settings.md) - System configuration
