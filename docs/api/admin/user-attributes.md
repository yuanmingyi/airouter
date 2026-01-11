# Admin User Attributes API

Base path: `/api/v1/admin/user-attributes`

Custom user field management.

## Table of Contents

- [List Attribute Definitions](#1-list-attribute-definitions)
- [Create Attribute Definition](#2-create-attribute-definition)
- [Get Batch User Attributes](#3-get-batch-user-attributes)
- [Reorder Definitions](#4-reorder-definitions)
- [Update Definition](#5-update-definition)
- [Delete Definition](#6-delete-definition)

---

## 1. List Attribute Definitions

List all custom attribute definitions.

**Endpoint:** `GET /api/v1/admin/user-attributes`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "name": "company",
      "label": "Company",
      "type": "text",
      "required": false,
      "options": null,
      "order": 1,
      "created_at": "2024-01-01T00:00:00Z"
    },
    {
      "id": 2,
      "name": "tier",
      "label": "Customer Tier",
      "type": "select",
      "required": false,
      "options": ["basic", "pro", "enterprise"],
      "order": 2,
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

---

## 2. Create Attribute Definition

Create a new custom attribute definition.

**Endpoint:** `POST /api/v1/admin/user-attributes`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "name": "account_manager",
  "label": "Account Manager",
  "type": "text",
  "required": false,
  "options": null,
  "order": 3
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Attribute name (snake_case) |
| label | string | Yes | Display label |
| type | string | Yes | Attribute type (text/number/select/boolean/date) |
| required | boolean | No | Required field |
| options | array | No | Options for select type |
| order | int | No | Display order |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Attribute definition created",
  "data": {
    "id": 3,
    "name": "account_manager"
  }
}
```

---

## 3. Get Batch User Attributes

Get custom attributes for multiple users.

**Endpoint:** `POST /api/v1/admin/user-attributes/batch`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "user_ids": [1, 2, 3]
}
```

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "user_id": 1,
      "attributes": {
        "company": "Acme Corp",
        "tier": "enterprise",
        "account_manager": "john.doe"
      }
    },
    {
      "user_id": 2,
      "attributes": {
        "company": "Startup Inc",
        "tier": "basic"
      }
    }
  ]
}
```

---

## 4. Reorder Definitions

Reorder attribute definitions.

**Endpoint:** `PUT /api/v1/admin/user-attributes/reorder`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "orders": [
    {"id": 1, "order": 1},
    {"id": 2, "order": 2},
    {"id": 3, "order": 3}
  ]
}
```

---

## 5. Update Definition

Update an attribute definition.

**Endpoint:** `PUT /api/v1/admin/user-attributes/:id`

**Authentication:** Admin JWT

**Request Body:**
```json
{
  "label": "Updated Label",
  "required": true,
  "options": ["option1", "option2"]
}
```

---

## 6. Delete Definition

Delete an attribute definition.

**Endpoint:** `DELETE /api/v1/admin/user-attributes/:id`

**Authentication:** Admin JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Attribute definition deleted"
}
```

---

## Examples

### cURL Examples

```bash
# Create attribute definition
curl -X POST http://localhost:8080/api/v1/admin/user-attributes \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "company",
    "label": "Company",
    "type": "text",
    "required": false
  }'

# List attribute definitions
curl -X GET http://localhost:8080/api/v1/admin/user-attributes \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN"

# Get batch user attributes
curl -X POST http://localhost:8080/api/v1/admin/user-attributes/batch \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_ids": [1, 2, 3]}'

# Update definition
curl -X PUT http://localhost:8080/api/v1/admin/user-attributes/1 \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label": "Updated Label", "required": true}'
```

---

## See Also

- [Admin Index](./index.md) - All admin endpoints
- [User Management](./users.md) - User operations
