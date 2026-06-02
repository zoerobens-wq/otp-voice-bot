# API Documentation

## Overview

Complete API documentation for the OTP Voice Verification Bot. Access the interactive API documentation at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Base URL

```
http://localhost:8000/api/v1
Production: https://yourdomain.com/api/v1
```

## Authentication

All endpoints require one of the following:

### Option 1: Bearer Token (JWT)
```
Authorization: Bearer <your_jwt_token>
```

### Option 2: API Key
```
X-API-Key: <your_api_key>
```

## Request/Response Format

All requests and responses use JSON format with appropriate HTTP status codes.

### Common Response Structure
```json
{
  "success": true,
  "data": { /* endpoint-specific data */ },
  "message": "Operation successful",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Error Response Structure
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid phone number",
    "details": { /* error-specific details */ }
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## Endpoints

### OTP Management

#### 1. Request OTP
Request generation and voice delivery of a one-time password.

**Endpoint**
```
POST /otp/request
```

**Request Body**
```json
{
  "phone_number": "+1234567890",
  "user_id": "user123",
  "email": "user@example.com",
  "metadata": {
    "ip_address": "192.168.1.1",
    "user_agent": "Mozilla/5.0..."
  }
}
```

**Parameters**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| phone_number | string | Yes | E.164 formatted phone number |
| user_id | string | Yes | Unique user identifier |
| email | string | No | User email for notifications |
| metadata | object | No | Additional context information |

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "request_id": "req-abc123",
    "phone_number": "+1234567890",
    "expiry_seconds": 300,
    "delivery_method": "voice_call",
    "call_status": "initiated"
  },
  "message": "OTP request created successfully"
}
```

**Error Responses**
- `400 Bad Request`: Invalid phone number format
- `429 Too Many Requests`: Rate limit exceeded
- `403 Forbidden`: User consent not provided

---

#### 2. Verify OTP
Verify the OTP code provided by the user.

**Endpoint**
```
POST /otp/verify
```

**Request Body**
```json
{
  "user_id": "user123",
  "otp_code": "123456",
  "request_id": "req-abc123"
}
```

**Parameters**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| user_id | string | Yes | Unique user identifier |
| otp_code | string | Yes | 6-digit OTP code |
| request_id | string | Yes | Request ID from OTP request |

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "verified": true,
    "user_id": "user123",
    "verification_token": "token-xyz789",
    "token_expiry": "2024-01-15T11:30:00Z"
  },
  "message": "OTP verified successfully"
}
```

**Error Responses**
- `400 Bad Request`: Invalid OTP format
- `401 Unauthorized`: Invalid OTP code
- `410 Gone`: OTP expired
- `404 Not Found`: Request not found

---

#### 3. Resend OTP
Resend the OTP via voice call to the user.

**Endpoint**
```
POST /otp/resend
```

**Request Body**
```json
{
  "user_id": "user123",
  "phone_number": "+1234567890",
  "request_id": "req-abc123"
}
```

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "request_id": "req-abc124",
    "phone_number": "+1234567890",
    "expiry_seconds": 300,
    "call_status": "initiated"
  },
  "message": "OTP resent successfully"
}
```

**Error Responses**
- `429 Too Many Requests`: Maximum resend attempts exceeded
- `404 Not Found`: User not found

---

#### 4. Get OTP Status
Check the status of an OTP request.

**Endpoint**
```
GET /otp/status/{phone_number}
```

**Parameters**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| phone_number | string | Yes | E.164 formatted phone number (URL encoded) |

**Query Parameters**
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string | Filter by user ID |

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "phone_number": "+1234567890",
    "request_id": "req-abc123",
    "status": "pending",
    "created_at": "2024-01-15T10:30:00Z",
    "expires_at": "2024-01-15T10:35:00Z",
    "attempts": 1,
    "max_attempts": 3
  }
}
```

---

### User Management

#### 1. Register User
Register a new user for OTP verification.

**Endpoint**
```
POST /users/register
```

**Request Body**
```json
{
  "phone_number": "+1234567890",
  "email": "user@example.com",
  "name": "John Doe",
  "consent_given": true
}
```

**Response (201 Created)**
```json
{
  "success": true,
  "data": {
    "user_id": "user123",
    "phone_number": "+1234567890",
    "email": "user@example.com",
    "created_at": "2024-01-15T10:30:00Z"
  },
  "message": "User registered successfully"
}
```

---

#### 2. Manage User Consent
Record or update user consent for OTP calls.

**Endpoint**
```
POST /users/consent
```

**Request Body**
```json
{
  "user_id": "user123",
  "consent_type": "otp_verification",
  "agreed_to_terms": true,
  "consent_method": "web_form"
}
```

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "user_id": "user123",
    "consent_recorded": true,
    "consent_timestamp": "2024-01-15T10:30:00Z"
  },
  "message": "Consent recorded successfully"
}
```

---

#### 3. Revoke User Consent
Revoke all consent for OTP calls (opt-out).

**Endpoint**
```
DELETE /users/{user_id}/consent
```

**Response (200 OK)**
```json
{
  "success": true,
  "message": "Consent revoked successfully. You will no longer receive OTP calls."
}
```

---

#### 4. Get User Information
Retrieve user profile information (GDPR compliance).

**Endpoint**
```
GET /users/{user_id}
```

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "user_id": "user123",
    "phone_number": "+1234567890",
    "email": "user@example.com",
    "name": "John Doe",
    "consent_given": true,
    "consent_timestamp": "2024-01-15T10:30:00Z",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

---

#### 5. Export User Data
Export all user data in machine-readable format (GDPR right to data portability).

**Endpoint**
```
GET /users/{user_id}/export
```

**Query Parameters**
| Parameter | Type | Description |
|-----------|------|-------------|
| format | string | Export format: json, csv (default: json) |

**Response (200 OK)**
```json
{
  "success": true,
  "data": {
    "profile": { /* user profile data */ },
    "consent_history": [ /* consent records */ ],
    "verification_history": [ /* OTP verification records */ ],
    "export_date": "2024-01-15T10:30:00Z"
  }
}
```

---

#### 6. Delete User Data
Delete all user data (GDPR right to be forgotten).

**Endpoint**
```
DELETE /users/{user_id}
```

**Request Body**
```json
{
  "reason": "user_request",
  "confirmation": true
}
```

**Response (200 OK)**
```json
{
  "success": true,
  "message": "User data deleted successfully within 30 days"
}
```

---

### Webhooks

#### 1. Twilio Call Status Webhook
Receives real-time call status updates from Twilio.

**Endpoint**
```
POST /webhooks/twilio/status
```

**Webhook Payload** (from Twilio)
```
CallSid=CA1234567890&CallStatus=completed&Duration=45
```

**Processing**
- Updates OTP request status
- Logs call details
- Triggers verification flow
- Records audit trail

---

#### 2. Verification Webhook
Send verification results to external service.

**Endpoint** (External)
```
POST /verify
```

**Payload**
```json
{
  "user_id": "user123",
  "verified": true,
  "timestamp": "2024-01-15T10:30:00Z",
  "verification_token": "token-xyz789"
}
```

---

### Health & Status

#### 1. Health Check
Basic health check endpoint.

**Endpoint**
```
GET /health
```

**Response (200 OK)**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

#### 2. Readiness Check
Check if service is ready to accept requests.

**Endpoint**
```
GET /health/ready
```

**Response (200 OK)**
```json
{
  "ready": true,
  "database": "connected",
  "redis": "connected",
  "twilio": "connected"
}
```

---

#### 3. Prometheus Metrics
Prometheus-compatible metrics endpoint.

**Endpoint**
```
GET /metrics
```

**Response**
```
# HELP otp_requests_total Total number of OTP requests
# TYPE otp_requests_total counter
otp_requests_total{status="success"} 1234
otp_requests_total{status="failed"} 56

# HELP otp_verification_duration_seconds OTP verification duration
# TYPE otp_verification_duration_seconds histogram
otp_verification_duration_seconds_bucket{le="0.1"} 100
```

---

## HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 400 | Bad Request | Invalid request parameters |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | User lacks permission |
| 404 | Not Found | Resource not found |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily unavailable |

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Input validation failed |
| INVALID_OTP | 401 | OTP code incorrect |
| OTP_EXPIRED | 410 | OTP has expired |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| NO_CONSENT | 403 | User consent not provided |
| USER_NOT_FOUND | 404 | User does not exist |
| INTERNAL_ERROR | 500 | Internal server error |

---

## Rate Limiting

Rate limits apply per IP address and per user:

| Endpoint | Limit | Window |
|----------|-------|--------|
| POST /otp/request | 5 requests | 1 minute |
| POST /otp/verify | 10 requests | 1 minute |
| POST /otp/resend | 3 requests | 1 hour |
| POST /users/register | 10 requests | 1 hour |

**Rate Limit Headers**
```
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 2
X-RateLimit-Reset: 1234567890
```

---

## Pagination

List endpoints support pagination:

**Query Parameters**
```
?page=1&page_size=20
```

**Response**
```json
{
  "data": [ /* items */ ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

---

## Changelog

### v1.0.0 (2024-01-15)
- Initial release
- OTP generation and verification
- User management
- Consent tracking
- Audit logging
- Twilio integration
- TCPA and GDPR compliance
