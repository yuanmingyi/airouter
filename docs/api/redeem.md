# Redeem Codes API

Base path: `/api/v1/redeem`

Redeem promotional codes for account bonuses.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/redeem` | Redeem code | JWT |
| GET | `/api/v1/redeem/history` | Get redeem history | JWT |

---

## Table of Contents

- [Redeem Code](#1-redeem-code)
- [Get Redeem History](#2-get-redeem-history)

---

## 1. Redeem Code

Redeem a promotional code to add bonus balance.

**Endpoint:** `POST /api/v1/redeem`

**Authentication:** JWT

**Request Body:**
```json
{
  "code": "WELCOME2024"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| code | string | Yes | Redeem code to redeem |

**Response (200 OK):**
```json
{
  "code": 0,
  "message": "Code redeemed successfully",
  "data": {
    "bonus_amount": 10.0,
    "new_balance": 15.50,
    "code": "WELCOME2024"
  }
}
```

**Error Responses:**
- `400` - Invalid code
- `400` - Code already redeemed
- `400` - Code expired
- `400` - Maximum uses reached

---

## 2. Get Redeem History

Get current user's redeem code usage history.

**Endpoint:** `GET /api/v1/redeem/history`

**Authentication:** JWT

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 1 | Page number |
| page_size | int | 20 | Items per page |

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": 1,
        "user_id": 1,
        "code": "WELCOME2024",
        "bonus_amount": 10.0,
        "balance_before": 5.50,
        "balance_after": 15.50,
        "redeemed_at": "2024-01-15T10:30:00Z"
      },
      {
        "id": 2,
        "user_id": 1,
        "code": "PROMO2024",
        "bonus_amount": 5.0,
        "balance_before": 15.50,
        "balance_after": 20.50,
        "redeemed_at": "2024-01-10T14:20:00Z"
      }
    ],
    "total": 2,
    "page": 1,
    "page_size": 20
  }
}
```

---

## Examples

### cURL Examples

```bash
# Redeem a code
curl -X POST http://localhost:8080/api/v1/redeem \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "WELCOME2024"}'

# Get redeem history
curl -X GET http://localhost:8080/api/v1/redeem/history \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### JavaScript Examples

```javascript
// Redeem a code
const redeemCode = async (code) => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/redeem', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ code })
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.message || 'Failed to redeem code');
  }

  return await response.json();
};

// Get redeem history
const getRedeemHistory = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/redeem/history', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Usage example
const tryRedeem = async () => {
  try {
    const result = await redeemCode('WELCOME2024');
    console.log(`Redeemed $${result.data.bonus_amount} bonus!`);
    console.log(`New balance: $${result.data.new_balance}`);
  } catch (error) {
    console.error('Redeem failed:', error.message);
  }
};
```

---

## See Also

- [User Management API](./user.md) - User profile and balance
- [Subscriptions API](./subscriptions.md) - Subscription management
- [Authentication API](./authentication.md) - Validate promo codes before registration
