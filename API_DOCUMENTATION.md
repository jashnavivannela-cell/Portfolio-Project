# API Documentation

Base URL (local): `http://localhost:5000`

## 1. Health check

**GET** `/api/health`

Checks that the Express API is responding.

**Response — 200**
```json
{
  "success": true,
  "message": "Portfolio API is running"
}
```

## 2. Create contact message

**POST** `/api/contact`

Stores a visitor's contact message in the MongoDB `contacts` collection.

**Headers**
```text
Content-Type: application/json
```

**Request body**
```json
{
  "name": "Sam Taylor",
  "email": "sam@example.com",
  "subject": "Project enquiry",
  "message": "Hello, I would like to know more."
}
```

| Field | Required | Validation |
|---|---|---|
| name | Yes | Non-empty string, max 80 characters |
| email | Yes | Valid email format, max 120 characters |
| subject | No | String, max 120 characters |
| message | Yes | Non-empty string, max 2000 characters |

**Success — 201**
```json
{
  "success": true,
  "message": "Thanks! Your message has been saved.",
  "data": { "id": "MongoDB-generated-id" }
}
```

**Validation failure — 400**
```json
{
  "success": false,
  "message": "Please enter a valid email address."
}
```

**Rate limit:** 8 requests per 15 minutes per client for this endpoint.
