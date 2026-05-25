# Contract: DELETE /api/v1/analyses/{id}

**Operation**: Delete a meal analysis record
**Handler**: `DeleteAnalysisHandler`

---

## Request

**Method**: `DELETE`
**Path**: `/api/v1/analyses/{id}`
**Content-Type**: N/A (no body)

### Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `guid` | ✅ | The `id` of the `MealAnalysis` record to delete |

### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `guid` | ✅ | Must match the `userId` on the record (ownership check) |

### Example cURL

```bash
curl -X DELETE "http://localhost:5000/api/v1/analyses/3fa85f64-5717-4562-b3fc-2c963f66afa6?userId=a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

---

## Responses

### 204 No Content — Record deleted successfully

No response body.

---

### 404 Not Found — Record does not exist or userId does not match

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Not found",
  "status": 404,
  "detail": "Meal analysis record not found."
}
```

> The handler queries by both `id` AND `userId`. If the record exists but belongs to
> a different user, the response is still 404 (not 403) to avoid leaking record existence.

### 400 Bad Request — Validation failure

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Validation failed",
  "status": 400,
  "errors": {
    "id": ["id must not be empty."],
    "userId": ["userId must not be empty."]
  }
}
```

---

## ErrorOr → HTTP Mapping

| `ErrorOr` error type | HTTP Status |
|---|---|
| `Error.Validation` | 400 |
| `Error.NotFound` | 404 |
| Success | 204 |

---

## Notes

- Deleting a `MealAnalysis` also deletes all associated `IdentifiedFood` records via
  cascade delete (configured in EF Core, not application code).
- The `userId` ownership check prevents users from deleting other users' records without
  returning a 403 that would reveal the record's existence.
- This operation is irreversible. No soft-delete in v1.
