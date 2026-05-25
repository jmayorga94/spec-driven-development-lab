# Data Model: Meal Photo Nutrition Analysis

**Phase**: 1 — Design
**Date**: 2026-05-25
**Feature**: [spec.md](./spec.md) | [research.md](./research.md)

---

## Entities

### MealAnalysis

Represents the result of a single meal photo submission. One record per API call to
`POST /api/v1/analyses`.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `Id` | `Guid` | PK, NOT NULL | Client-visible record identifier |
| `UserId` | `Guid` | NOT NULL, indexed | Client-supplied user identifier — not a FK |
| `AnalyzedAt` | `DateTime` | NOT NULL | UTC timestamp of when analysis was performed |
| `TotalCalories` | `int` | NOT NULL | Sum of calories across all identified foods |
| `TotalProteinGrams` | `decimal(6,2)` | NOT NULL | Aggregated protein total |
| `TotalFatGrams` | `decimal(6,2)` | NOT NULL | Aggregated fat total |
| `TotalCarbGrams` | `decimal(6,2)` | NOT NULL | Aggregated carbohydrate total |

**Navigation**: `ICollection<IdentifiedFood> Foods` (owned collection, cascade delete)

---

### IdentifiedFood

Represents a single food item detected in the meal photo. Many-to-one with `MealAnalysis`.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `Id` | `Guid` | PK, NOT NULL | Internal identifier |
| `MealAnalysisId` | `Guid` | FK → MealAnalysis.Id, NOT NULL | Cascade delete |
| `Name` | `nvarchar(200)` | NOT NULL | Food name as returned by Azure OpenAI |
| `EstimatedCalories` | `int` | NOT NULL | From USDA FoodData Central (nutrient ID 1008) |
| `ProteinGrams` | `decimal(6,2)` | NOT NULL | From USDA (nutrient ID 1003) |
| `FatGrams` | `decimal(6,2)` | NOT NULL | From USDA (nutrient ID 1004) |
| `CarbGrams` | `decimal(6,2)` | NOT NULL | From USDA (nutrient ID 1005) |

---

## Relationships

```
MealAnalysis (1) ──────< IdentifiedFood (many)
                   FK: IdentifiedFood.MealAnalysisId → MealAnalysis.Id
                   Cascade: DELETE MealAnalysis → DELETE all its IdentifiedFoods
```

---

## Indexes

| Entity | Column(s) | Type | Purpose |
|---|---|---|---|
| `MealAnalysis` | `UserId` | Non-unique | History queries filter by UserId |
| `MealAnalysis` | `UserId, AnalyzedAt` | Non-unique composite | History queries with date filter |
| `IdentifiedFood` | `MealAnalysisId` | Non-unique | EF navigation load |

---

## EF Core Configuration Notes

- `IdentifiedFood.Name` → `HasMaxLength(200)`
- `MealAnalysis.TotalProteinGrams`, `.TotalFatGrams`, `.TotalCarbGrams` → `HasColumnType("decimal(6,2)")`
- `IdentifiedFood.ProteinGrams`, `.FatGrams`, `.CarbGrams` → `HasColumnType("decimal(6,2)")`
- Cascade delete on `IdentifiedFood` when `MealAnalysis` is deleted → `OnDelete(DeleteBehavior.Cascade)`

---

## Validation Rules

### AnalyzeMealCommand (image upload)
- `Image` (IFormFile): required, MIME type must be `image/jpeg` or `image/png`,
  size must be > 0 and ≤ 10,485,760 bytes (10 MB)
- `UserId` (Guid): required, must not be `Guid.Empty`

### GetMealHistoryQuery
- `UserId` (Guid): required, must not be `Guid.Empty`
- `Date` (DateOnly?): optional; if provided, must be a valid calendar date

### DeleteAnalysisCommand
- `Id` (Guid): required, must not be `Guid.Empty`
- `UserId` (Guid): required, must not be `Guid.Empty` (used to scope the delete to the requesting user)

---

## State Transitions

No state machine. `MealAnalysis` records are immutable after creation — they can only
be deleted (no update endpoint in v1).

---

## Not Stored

- Raw image bytes (FR-010)
- Azure OpenAI prompt or response text
- USDA fdcId references (nutritional values are copied at analysis time; not linked live)
- Confidence scores (used during processing only, not persisted)
