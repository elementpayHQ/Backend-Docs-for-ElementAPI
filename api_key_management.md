# 🔑 API Key Management Guide

This guide covers everything you need to know about managing your API keys for the Element Pay Aggregator sandbox.

---

## Overview

API keys are the primary method of authentication for the Element Pay sandbox. They allow you to:

- Make authenticated requests to protected endpoints
- Receive webhook notifications
- Track usage and manage access

---

## Authentication Methods

### 1. API Key Authentication (Primary)

Use the `x-api-key` header for most API requests:

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/orders/create" \
  -H "Content-Type: application/json" \
  -H "x-api-key: is_test_1234567890abcdef1234567890abcdef" \
  -d '{...}'
```

### 2. Bearer Token Authentication (Management Only)

Use JWT bearer tokens for API key management operations:

```bash
curl -X GET "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

---

## Creating API Keys

### Basic API Key Creation

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "name": "My API Key",
    "rotate_existing": false
  }'
```

### API Key with Webhook Configuration

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "name": "Production Key with Webhooks",
    "rotate_existing": false,
    "webhook_url": "https://your-app.com/webhooks/elementpay",
    "webhook_secret": "your-super-secret-webhook-key-123"
  }'
```

### Request Parameters

| Parameter        | Type    | Required | Description                                    |
|------------------|---------|----------|------------------------------------------------|
| `name`           | string  | Yes      | Human-readable name (1-100 characters)        |
| `rotate_existing`| boolean | No       | Revoke old keys before creating new one       |
| `webhook_url`    | string  | No       | HTTPS URL for webhook notifications            |
| `webhook_secret` | string  | No       | Secret for webhook verification (8-128 chars) |

### Response

```json
{
  "status": "success",
  "message": "API key created successfully. Store this key securely - it will not be shown again.",
  "data": {
    "name": "Production Key with Webhooks",
    "key": "is_test_1234567890abcdef1234567890abcdef",
    "environment": "sandbox",
    "created_at": "2024-01-15T10:30:00Z",
    "webhook_url": "https://your-app.com/webhooks/elementpay",
    "has_webhook_secret": true
  }
}
```

**⚠️ Important:** The `key` field is only shown once. Store it securely immediately!

---

## Listing API Keys

### Get All Active Keys

```bash
curl -X GET "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Response

```json
{
  "status": "success",
  "message": "Found 2 active API key(s)",
  "data": [
    {
      "id": 123,
      "name": "Production Key",
      "key_preview": "is_test_12345678...",
      "environment": "sandbox",
      "revoked": false,
      "created_at": "2024-01-15T10:30:00Z",
      "last_used_at": "2024-01-15T11:45:00Z",
      "webhook_url": "https://your-app.com/webhooks",
      "has_webhook_secret": true
    },
    {
      "id": 124,
      "name": "Test Key",
      "key_preview": "is_test_87654321...",
      "environment": "sandbox",
      "revoked": false,
      "created_at": "2024-01-15T12:00:00Z",
      "last_used_at": null,
      "webhook_url": null,
      "has_webhook_secret": false
    }
  ]
}
```

**Note:** Only a preview of the key is shown for security reasons.

---

## Updating Webhook Configuration

### Update Webhook URL and Secret

```bash
curl -X PATCH "https://sandbox.elementpay.net/api/v1/api-keys/123/webhook" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "webhook_url": "https://new-webhook-url.com/webhooks",
    "webhook_secret": "new-webhook-secret-456"
  }'
```

### Update Only Webhook URL

```bash
curl -X PATCH "https://sandbox.elementpay.net/api/v1/api-keys/123/webhook" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "webhook_url": "https://new-webhook-url.com/webhooks"
  }'
```

### Update Only Webhook Secret

```bash
curl -X PATCH "https://sandbox.elementpay.net/api/v1/api-keys/123/webhook" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "webhook_secret": "new-webhook-secret-456"
  }'
```

### Response

```json
{
  "status": "success",
  "message": "Webhook configuration updated successfully for API key 123",
  "data": {
    "key_id": 123,
    "environment": "sandbox",
    "webhook_url": "https://new-webhook-url.com/webhooks",
    "has_webhook_secret": true,
    "updated_at": "2024-01-15T13:30:00Z"
  }
}
```

---

## Revoking API Keys

### Revoke a Specific Key

```bash
curl -X DELETE "https://sandbox.elementpay.net/api/v1/api-keys/123" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Response

```json
{
  "status": "success",
  "message": "API key 123 successfully revoked in sandbox environment",
  "data": {
    "revoked_count": 1,
    "key_id": 123,
    "environment": "sandbox"
  }
}
```

### Rotate Keys (Revoke Old, Create New)

```bash
# Step 1: Create new key with rotation
curl -X POST "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "name": "New Production Key",
    "rotate_existing": true,
    "webhook_url": "https://your-app.com/webhooks",
    "webhook_secret": "your-webhook-secret"
  }'
```

---

## Environment Management

### Environment Types

- **Sandbox**: For development and testing
- **Live**: For production use (requires KYC verification)

### Environment-Specific Keys

API keys are tied to the environment where they're created. You cannot use a sandbox key in live environment.

### KYC Requirements

For live environment access:

1. Complete KYC verification process
2. Contact Element Pay team for approval
3. Keys created before KYC completion will be restricted

---

## Security Best Practices

### 1. Key Storage

```bash
# Good - Environment variables
export ELEMENTPAY_API_KEY="is_test_1234567890abcdef1234567890abcdef"

# Bad - Hardcoded in code
API_KEY = "is_test_1234567890abcdef1234567890abcdef"
```

### 2. Key Rotation

- Rotate keys regularly (every 90 days recommended)
- Use the `rotate_existing` flag for seamless transitions
- Update all applications using the old key

### 3. Webhook Security

```python
# Example webhook verification
import hmac
import hashlib

def verify_webhook_signature(payload, signature, secret):
    expected_signature = hmac.new(
        secret.encode('utf-8'),
        payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(signature, expected_signature)
```

### 4. Access Control

- Use different keys for different environments
- Create separate keys for different applications
- Monitor key usage and revoke unused keys

---

## Key Usage Monitoring

### Check Last Used Time

The `last_used_at` field in the key listing shows when the key was last used:

```json
{
  "last_used_at": "2024-01-15T11:45:00Z"
}
```

### Monitor for Suspicious Activity

- Keys with no recent usage might be compromised
- Multiple failed requests might indicate brute force attempts
- Unusual usage patterns should trigger investigation

---

## 🚨 Troubleshooting

### Common Issues

#### 1. "API key not found" Error

```json
{
  "detail": "Invalid API key"
}
```

**Solutions:**

- Verify the key is correct and not truncated
- Check if the key has been revoked
- Ensure you're using the right environment

#### 2. "Inactive users cannot create API keys" Error

```json
{
  "detail": "Inactive users cannot create API keys"
}
```

**Solutions:**

- Verify your email address
- Complete the email verification process
- Contact support if issues persist

#### 3. "You must complete KYC" Error (NOT REQUIRED FOR SANDBOX KEYS)

```json
{
  "detail": "You must complete KYC before generating an API key. Our team has been notified."
}
```

**Solutions:**

- Complete KYC verification process (For LIVE keys)
- Contact Element Pay team for assistance
- Use sandbox environment for testing

### Rate Limiting

If you encounter rate limiting:

```json
{
  "detail": "Rate limit exceeded"
}
```

**Solutions:**

- Implement exponential backoff
- Reduce request frequency
- Contact support for rate limit increases

---

## Support

For API key management issues:

1. **Check the documentation** - This guide and API docs at [docs.elementpay.net](https://docs.elementpay.net)
2. **Review error messages** - They often contain specific guidance
3. **Contact support** - For account or technical issues
4. **Emergency revocation** - Contact support immediately if keys are compromised

---

## Best Practices Summary

1. **Store keys securely** in environment variables
2. **Rotate keys regularly** using the rotation feature
3. **Use different keys** for different environments
4. **Monitor usage** and revoke unused keys
5. **Validate webhooks** using the provided secret
6. **Keep keys private** and never commit them to version control
7. **Use HTTPS** for all API communications
8. **Implement proper error handling** for authentication failures

Happy integrating! 🎉
