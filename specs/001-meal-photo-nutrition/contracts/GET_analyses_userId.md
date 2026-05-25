# Contract: GET /api/v1/analyses/{userId}

**Operation**: Retrieve meal analysis history for a user
**Handler**: `GetMealHistoryHandler`

---

## Request

**Method**: `GET`
**Path**: `/api/v1/analyses/{userId}`
**Content-Type**: N/A (no body)

### Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `guid` | ✅ | User whose history to retrieve |

### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `date` | `string` (yyyy-MM-dd) | ❌ | Filter results to a specific calendar date (UTC) |

### Example cURL

```bash
# Full history
curl "http://localhost:5000/api/v1/analyses/a1b2c3d4-e5f6-7890-abcd-ef1234567890"

# Filter by date
curl "http://localhost:5000/api/v1/analyses/a1b2c3d4-e5f6-7890-abcd-ef1234567890?date=2026-05-25"
```

---

## Responses

### 200 OK — History returned (empty list is valid)

```json
{
  "data": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "analyzedAt": "2026-05-25T14:32:00Z",
      "totalCalories": 850,
      "totalProteinGrams": 45.20,
      "totalFatGrams": 28.10,
      "totalCarbGrams": 92.50,
      "foodCount": 3
    },
    {
      "id": "7cb12a93-1234-4abc-b000-ff9988776655",
      "analyzedAt": "2026-05-25T09:10:00Z",
      "totalCalories": 420,
      "totalProteinGrams": 12.00,
      "totalFatGrams": 15.50,
      "totalCarbGrams": 55.00,
      "foodCount": 2
    }
  ]
}
```

> An empty `"data": []` array is returned when no records match — not a 404.

### 400 Bad Request — Invalid userId or date format

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Validation failed",
  "status": 400,
  "errors": {
    "userId": ["userId must not be empty."],
    "date": ["date must be in yyyy-MM-dd format."]
  }
}
```

---

## Response DTO: `MealAnalysisSummaryDto`

Summary view — does not include the per-food breakdown. Use `POST` response for full
detail (full detail is not re-fetchable by design in v1).

| Field | Type | Notes |
|---|---|---|
| `id` | `guid` | Record identifier (use for DELETE) |
| `analyzedAt` | `datetime` (ISO 8601 UTC) | When the analysis was performed |
| `totalCalories` | `int` | Aggregated total |
| `totalProteinGrams` | `decimal` | Aggregated total |
| `totalFatGrams` | `decimal` | Aggregated total |
| `totalCarbGrams` | `decimal` | Aggregated total |
| `foodCount` | `int` | Number of identified food items |

---

## Notes

- Results are ordered by `analyzedAt` descending (most recent first).
- Date filter matches on the UTC date of `AnalyzedAt`.
- No pagination in v1; large history sets are returned in full.
