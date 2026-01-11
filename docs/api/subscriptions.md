# Subscriptions API

Base path: `/api/v1/subscriptions`

User subscription management and progress tracking.

## Endpoint Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/subscriptions` | List subscriptions | JWT |
| GET | `/api/v1/subscriptions/active` | Get active subscription | JWT |
| GET | `/api/v1/subscriptions/:id/progress` | Get subscription progress | JWT |
| GET | `/api/v1/subscriptions/summary` | Get subscription summary | JWT |

---

## Table of Contents

- [List Subscriptions](#1-list-subscriptions)
- [Get Active Subscription](#2-get-active-subscription)
- [Get Subscription Progress](#3-get-subscription-progress)
- [Get Subscription Summary](#4-get-subscription-summary)

---

## 1. List Subscriptions

List all subscriptions for the current user.

**Endpoint:** `GET /api/v1/subscriptions`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "group_id": 2,
      "group_name": "Claude Premium",
      "starts_at": "2024-01-01T00:00:00Z",
      "expires_at": "2024-12-31T23:59:59Z",
      "status": "active",
      "subscription_type": "premium",
      "daily_limit_usd": 50.0,
      "weekly_limit_usd": 250.0,
      "monthly_limit_usd": 1000.0,
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

---

## 2. Get Active Subscription

Get the user's currently active subscription.

**Endpoint:** `GET /api/v1/subscriptions/active`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "user_id": 1,
    "group_id": 2,
    "group_name": "Claude Premium",
    "starts_at": "2024-01-01T00:00:00Z",
    "expires_at": "2024-12-31T23:59:59Z",
    "status": "active",
    "subscription_type": "premium",
    "daily_limit_usd": 50.0,
    "weekly_limit_usd": 250.0,
    "monthly_limit_usd": 1000.0,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

**Response (404):** No active subscription found

---

## 3. Get Subscription Progress

Get current usage progress against subscription limits.

**Endpoint:** `GET /api/v1/subscriptions/progress`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "daily_usage": 15.50,
    "daily_limit": 50.0,
    "daily_remaining": 34.50,
    "daily_percentage": 31.0,
    "weekly_usage": 80.25,
    "weekly_limit": 250.0,
    "weekly_remaining": 169.75,
    "weekly_percentage": 32.1,
    "monthly_usage": 320.75,
    "monthly_limit": 1000.0,
    "monthly_remaining": 679.25,
    "monthly_percentage": 32.1,
    "resets_at": {
      "daily": "2024-01-16T00:00:00Z",
      "weekly": "2024-01-15T00:00:00Z",
      "monthly": "2024-02-01T00:00:00Z"
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| daily_usage | float | Today's usage in USD |
| daily_limit | float | Daily limit in USD |
| daily_remaining | float | Remaining daily quota |
| daily_percentage | float | Percentage used |
| weekly_usage | float | This week's usage in USD |
| weekly_limit | float | Weekly limit in USD |
| weekly_remaining | float | Remaining weekly quota |
| weekly_percentage | float | Percentage used |
| monthly_usage | float | This month's usage in USD |
| monthly_limit | float | Monthly limit in USD |
| monthly_remaining | float | Remaining monthly quota |
| monthly_percentage | float | Percentage used |
| resets_at | object | Reset timestamps |

---

## 4. Get Subscription Summary

Get detailed subscription summary with limits and features.

**Endpoint:** `GET /api/v1/subscriptions/summary`

**Authentication:** JWT

**Response (200 OK):**
```json
{
  "code": 0,
  "data": {
    "subscription": {
      "id": 1,
      "group_name": "Claude Premium",
      "subscription_type": "premium",
      "status": "active",
      "starts_at": "2024-01-01T00:00:00Z",
      "expires_at": "2024-12-31T23:59:59Z"
    },
    "limits": {
      "daily_usd": 50.0,
      "weekly_usd": 250.0,
      "monthly_usd": 1000.0,
      "concurrent_requests": 10,
      "models": ["claude-3-sonnet-20240229", "claude-3-opus-20240229", "claude-3-haiku-20240307"]
    },
    "features": {
      "streaming": true,
      "image_generation": true,
      "priority_support": true
    },
    "progress": {
      "daily_usage": 15.50,
      "daily_percentage": 31.0,
      "monthly_usage": 320.75,
      "monthly_percentage": 32.1
    }
  }
}
```

---

## Examples

### cURL Examples

```bash
# List subscriptions
curl -X GET http://localhost:8080/api/v1/subscriptions \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get active subscription
curl -X GET http://localhost:8080/api/v1/subscriptions/active \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get subscription progress
curl -X GET http://localhost:8080/api/v1/subscriptions/progress \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get subscription summary
curl -X GET http://localhost:8080/api/v1/subscriptions/summary \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### JavaScript Examples

```javascript
// List subscriptions
const listSubscriptions = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/subscriptions', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Get active subscription
const getActiveSubscription = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/subscriptions/active', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};

// Get subscription progress
const getSubscriptionProgress = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/subscriptions/progress', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  const data = await response.json();

  // Check if user is approaching limits
  if (data.data.daily_percentage > 80) {
    console.warn(`Daily usage at ${data.data.daily_percentage}%`);
  }

  return data;
};

// Get subscription summary
const getSubscriptionSummary = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/v1/subscriptions/summary', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  return await response.json();
};
```

---

## See Also

- [Usage API](./usage.md) - Detailed usage tracking
- [API Keys API](./api-keys.md) - Manage API keys
- [Groups API](./groups.md) - Group information
