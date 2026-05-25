# Contract: POST /api/v1/analyses

**Operation**: Analyze a meal photo and return nutritional breakdown
**Handler**: `AnalyzeMealHandler`
**Validator**: `AnalyzeMealValidator`

---

## Request

**Method**: `POST`
**Path**: `/api/v1/analyses?userId={guid}`
**Content-Type**: `multipart/form-data`

### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `guid` | ✅ | Client-supplied user identifier |

### Form Fields

| Field | Type | Required | Constraints |
|---|---|---|---|
| `image` | file | ✅ | JPEG or PNG, max 10 MB |

### Example cURL

```bash
curl -X POST "http://localhost:5000/api/v1/analyses?userId=a1b2c3d4-e5f6-7890-abcd-ef1234567890" \
  -F "image=@/path/to/meal.jpg"
```

---

## Responses

### 200 OK — Analysis succeeded

```json
{
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "userId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "analyzedAt": "2026-05-25T14:32:00Z",
    "totalCalories": 850,
    "totalProteinGrams": 45.20,
    "totalFatGrams": 28.10,
    "totalCarbGrams": 92.50,
    "foods": [
      {
        "name": "grilled chicken breast",
        "estimatedCalories": 330,
        "proteinGrams": 38.50,
        "fatGrams": 7.20,
        "carbGrams": 0.00
      },
      {
        "name": "white rice",
        "estimatedCalories": 360,
        "proteinGrams": 6.70,
        "fatGrams": 0.80,
        "carbGrams": 79.20
      },
      {
        "name": "steamed broccoli",
        "estimatedCalories": 160,
        "proteinGrams": 0.00,
        "fatGrams": 20.10,
        "carbGrams": 13.30
      }
    ]
  }
}
```

### 400 Bad Request — Validation failure

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Validation failed",
  "status": 400,
  "errors": {
    "image": ["File must be a JPEG or PNG image."],
    "userId": ["userId must not be empty."]
  }
}
```

### 422 Unprocessable Entity — No food detected in image

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "No food detected",
  "status": 422,
  "detail": "No recognizable food items were detected in the submitted image."
}
```

### 503 Service Unavailable — AI vision service unreachable

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Vision service unavailable",
  "status": 503,
  "detail": "The image analysis service is temporarily unavailable. Please try again later."
}
```

---

## ErrorOr → HTTP Mapping

| `ErrorOr` error type | HTTP Status |
|---|---|
| `Error.Validation` | 400 |
| `Error.Failure("Vision.NoFood", ...)` | 422 |
| `Error.Failure("Vision.Unavailable", ...)` | 503 |
| Success | 200 |

---

## Notes

- Raw image bytes are not stored (FR-010).
- The `analyzedAt` timestamp is set server-side (UTC); client-supplied timestamps are ignored.
- If a food name is identified by GPT-4o but not found in USDA, the item is included with
  `estimatedCalories: 0` and all gram values `0.0` (partial result, not a failure).
