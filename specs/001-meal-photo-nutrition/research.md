# Research: Meal Photo Nutrition Analysis

**Phase**: 0 — Pre-design unknowns resolved
**Date**: 2026-05-25
**Feature**: [spec.md](./spec.md) | [plan.md](./plan.md)

---

## Decision 1 — AI Vision Service for Food Identification

**Question**: Which AI service should identify food items from meal photos?

**Decision**: **Azure OpenAI (GPT-4o with vision)**

**Rationale**:
- GPT-4o vision produces natural-language food names (e.g., "grilled chicken breast",
  "white rice", "steamed broccoli") that map directly to USDA FoodData Central search
  queries — no post-processing heuristics required.
- Superior recognition accuracy for diverse food types compared to general computer vision
  tag APIs (Azure AI Vision Florence dense captioning).
- The `Azure.AI.OpenAI` NuGet package is published by Microsoft — fully compliant with the
  project's dependency policy (Principle V, constitution §Tech Stack).
- A single structured prompt can be tuned to return standardized, USDA-searchable food
  names and filter out non-food content.

**Alternatives considered**:

| Service | Reason rejected |
|---|---|
| Azure AI Vision (Florence 2) | Returns generic object tags; food names are often too generic to map to USDA items (e.g., "food" instead of "chicken breast") |
| Clarifai Food Model | Third-party, individual-author backing risk; below project's established-OSS threshold |
| Nutritionix AI | Proprietary; requires paid subscription even for basic use; not a NuGet package |

**Implementation notes**:
- Package: `Azure.AI.OpenAI` (latest stable, Microsoft)
- Model: `gpt-4o` deployed via Azure OpenAI Service
- Configuration keys: `AzureOpenAI:Endpoint`, `AzureOpenAI:ApiKey`, `AzureOpenAI:DeploymentName`
- Prompt strategy: structured JSON response asking for food name list; explicit fallback
  instruction: if no food is visible, return `{ "foods": [] }`
- Confidence handling: ask GPT-4o to score each item 1–10; exclude items below score 5

---

## Decision 2 — USDA FoodData Central Integration

**Question**: How do we get nutritional data for each identified food name?

**Decision**: **USDA FoodData Central REST API** — text search + nutrient extraction

**Rationale**: Already established as the project's nutrition data source. Free,
no registration required for `DEMO_KEY`. Provides KCAL (ID 1008), Protein (ID 1003),
Fat (ID 1004), Carbs (ID 1005) per food item.

**Integration flow**:
1. For each food name returned by GPT-4o, call
   `GET https://api.nal.usda.gov/fdc/v1/foods/search?query={name}&api_key=DEMO_KEY&pageSize=1`
2. Take the first result; extract nutrient values by nutrient ID
3. If no result found for a food name, skip that item and continue with others
4. If all food names miss USDA lookup, return the AI-identified names with null nutrition
   values and a note in the response (partial success, not a failure)

**Rate limits**: DEMO_KEY allows 30 req/min, 1000 req/day — sufficient for lab use.
For production, use a registered key (free at api.nal.usda.gov).

---

## Decision 3 — Image Upload Approach

**Question**: How should the API accept meal photo uploads?

**Decision**: **`multipart/form-data` with `IFormFile`** (ASP.NET Core standard)

**Rationale**:
- Native streaming — image bytes are never fully loaded into memory at once for large files.
- Familiar pattern for client applications (mobile, Postman, curl).
- Enables validation of MIME type and content-length before invoking the AI service.
- Base64 JSON encoding would inflate payload size by ~33% with no benefit.

**Validation rules** (enforced by FluentValidation before handler execution):
- Allowed MIME types: `image/jpeg`, `image/png`
- Maximum file size: 10 MB (10,485,760 bytes)
- File must not be empty (length > 0)

---

## Decision 4 — Resilience Strategy for External HTTP Calls

**Question**: How do we handle transient failures in Azure OpenAI and USDA calls?

**Decision**: **HttpClient with timeout only — no retry in v1**

**Rationale**:
- Azure OpenAI calls are expensive (tokens billed per request); retrying failed vision
  calls could double costs without user awareness.
- USDA FoodData Central is a stable government API; transient failures are rare.
- For v1/lab scope, a clear error response (503 Service Unavailable via
  `Error.Failure("Vision.Unavailable", "...")`) is more transparent than silent retries.
- Retry policies can be added in v2 if monitoring shows transient failure frequency.

**Timeout configuration**:
- Azure OpenAI client: 30 seconds (vision requests are slower)
- USDA HttpClient: 10 seconds

---

## Decision 5 — No-Food Detected Handling

**Question**: What HTTP status code should be returned when no food is found in the image?

**Decision**: **422 Unprocessable Entity** (not 400)

**Rationale**:
- The request itself is valid (correct format, correct content type, within size limit).
- The semantic problem is that the content cannot be processed for the intended purpose.
- 422 communicates "valid request, unprocessable content" — the correct RFC 7807 semantics
  for this scenario. 400 would incorrectly imply a malformed request.

---

## Decision 6 — `userId` Trust Model

**Question**: How is user identity established without authentication?

**Decision**: **Client-supplied GUID, trusted without verification**

**Rationale**: Per spec assumptions — no auth server in v1. The `userId` is validated
only for format (must be a non-empty GUID); it is not verified against any user store.
This is a known v1 limitation; authentication can be layered in v2 without changing the
data model (userId column is already present on the MealAnalysis entity).

**Security note**: The security reviewer (`@security`) will document this as a known
accepted risk for v1 scope.
