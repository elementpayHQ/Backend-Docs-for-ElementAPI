# Getting Started Guide for Devs

This guide will walk you through the process of registering an account and obtaining API keys to integrate with the Element Pay Aggregator sandbox.

---

## Prerequisites

- A valid email address
- Basic knowledge of HTTP requests and JSON
- Your preferred HTTP client (cURL, Postman, etc.)

---

## Step 1: Register Your Account

**Endpoint:** `POST /auth/register`

Create your developer account to access the sandbox.

### Request

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/auth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your-email@example.com",
    "password": "YourSecurePassword123"
  }'
```

### Request Body

| Field     | Type   | Required | Description                                    |
|-----------|--------|----------|------------------------------------------------|
| `email`   | string | Yes      | Your email address (must be valid)             |
| `password`| string | Yes      | Password (min 8 chars, 1 number, 1 upper, 1 lower) |
| `role`    | string | No       | Defaults to "developer"                        |

### Response

```json
{
  "id": 123,
  "email": "your-email@example.com",
  "role": "developer",
  "is_active": false,
  "email_verified": false,
  "kyc_verified": false,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Note:** Your account will be inactive until you verify your email address.

---

## Step 2: Verify Your Email

**Endpoint:** `POST /auth/verify-email`

After registration, you'll receive a verification code via email. Use it to activate your account.

### Request

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/auth/verify-email" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your-email@example.com",
    "verification_code": "123456"
  }'
```

### Request Body

| Field              | Type   | Required | Description                    |
|--------------------|--------|----------|--------------------------------|
| `email`            | string | Yes      | Your registered email address  |
| `verification_code`| string | Yes      | 6-digit code from your email   |

### Response

```json
{
  "message": "Email verified successfully. Your account is now active."
}
```

---

## 🔑 Step 3: Login to Get Access Token

**Endpoint:** `POST /auth/login`

Authenticate to receive your access token for API operations.

### Request

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your-email@example.com",
    "password": "YourSecurePassword123"
  }'
```

### Request Body

| Field     | Type   | Required | Description           |
|-----------|--------|----------|-----------------------|
| `email`   | string | Yes      | Your email address    |
| `password`| string | Yes      | Your password         |

### Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "id": 123,
    "email": "your-email@example.com",
    "role": "developer",
    "is_active": true,
    "email_verified": true,
    "kyc_verified": false
  }
}
```

**Important:** Save the `access_token` - you'll need it for the next step.

---

## Step 4: Create Your API Key

**Endpoint:** `POST /api-keys`

Create an API key for making authenticated requests to the Element Pay sandbox.

### Request

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN_HERE" \
  -d '{
    "name": "My Production API Key",
    "rotate_existing": false,
    "webhook_url": "https://your-app.com/webhooks",
    "webhook_secret": "your-webhook-secret-123"
  }'
```

### Request Body

| Field            | Type    | Required | Description                                    |
|------------------|---------|----------|------------------------------------------------|
| `name`           | string  | Yes      | Human-readable name for your API key (1-100 chars) |
| `rotate_existing`| boolean | No       | If true, revokes old keys before creating new one |
| `webhook_url`    | string  | No       | URL for receiving webhook notifications         |
| `webhook_secret` | string  | No       | Secret for webhook signature verification (8-128 chars) |

### Response

```json
{
  "status": "success",
  "message": "API key created successfully. Store this key securely - it will not be shown again.",
  "data": {
    "name": "My Production API Key",
    "key": "is_test_1234567890abcdef1234567890abcdef",
    "environment": "sandbox",
    "created_at": "2024-01-15T10:30:00Z",
    "webhook_url": "https://your-app.com/webhooks",
    "has_webhook_secret": true
  }
}
```

**⚠️ Critical:** Save the `key` value immediately! It will not be shown again for security reasons.

---

## 🔍 Step 5: Verify Your API Key

**Endpoint:** `GET /api-keys`

List your active API keys to confirm creation.

### Request

```bash
curl -X GET "https://sandbox.elementpay.net/api/v1/api-keys" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN_HERE"
```

### Response

```json
{
  "status": "success",
  "message": "Found 1 active API key(s)",
  "data": [
    {
      "id": 456,
      "name": "My Production API Key",
      "key_preview": "is_test_12345678...",
      "environment": "sandbox",
      "revoked": false,
      "created_at": "2024-01-15T10:30:00Z",
      "last_used_at": null,
      "webhook_url": "https://your-app.com/webhooks",
      "has_webhook_secret": true
    }
  ]
}
```

---

## Step 6: Start Using the API

Now you can use your API key to make authenticated requests to the Element Pay sandbox.

### Example: Creating an Onramp Order

```bash
curl -X POST "https://sandbox.elementpay.net/api/v1/orders/create" \
  -H "Content-Type: application/json" \
  -H "x-api-key: is_test_1234567890abcdef1234567890abcdef" \
  -d '{
    "user_address": "0x1234567890123456789012345678901234567890",
    "token": "0xA0b86a33E6441b8c4C8C8C8C8C8C8C8C8C8C8C8C8",
    "order_type": 0,
    "fiat_payload": {
      "amount_fiat": 1000.00,
      "cashout_type": "PHONE",
      "phone_number": "254712345678",
      "currency": "KES"
    }
  }'
```

---

## Environment Types

The API supports different environments:

- **Sandbox**: For testing and development
- **Live**: For production use (requires KYC verification)

Your API key will be created in the environment where the API is deployed.

---

## Security Best Practices

1. **Store API keys securely** - Never commit them to version control
2. **Use environment variables** - Store keys in your application's environment
3. **Rotate keys regularly** - Use the `rotate_existing` flag to create new keys
4. **Use HTTPS** - Always make requests over secure connections
5. **Validate webhooks** - Use the webhook secret to verify webhook authenticity

---

## 🆘 Need Help?

- **API Documentation**: Visit [docs.elementpay.net](https://docs.elementpay.net)
- **Support**: Contact the Element Pay team for assistance
- **Rate Limits**: Check response headers for rate limit information

---

## 📝 Next Steps

1. **Read the API Documentation** - Explore available endpoints and features at [docs.elementpay.net](https://docs.elementpay.net)
2. **Set up Webhooks** - Configure webhook URLs for real-time notifications
3. **Test in Sandbox** - Use the sandbox environment for development
4. **Complete KYC** - Required for live environment access
5. **Go Live** - Deploy your integration to production

Happy coding! 🎉
