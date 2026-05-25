# Feature Specification: Meal Photo Nutrition Analysis

**Feature Branch**: `001-meal-photo-nutrition`

**Created**: 2026-05-25

**Status**: Draft

**Input**: User description: "Create a Meal Nutrition API that allows users to take picture of meal and calculate calories and nutritional value."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Analyze Meal Photo (Priority: P1)

A user submits a photo of their meal to the API and receives a breakdown of the identified
foods along with their calorie count and macronutrient values (protein, fat, carbohydrates).

**Why this priority**: This is the entire purpose of the feature. Every other story depends
on this working first. Without it, the product has zero value.

**Independent Test**: Can be fully tested by uploading a photo of a recognizable meal and
confirming the response contains at least one identified food item with calories, protein,
fat, and carbohydrate values.

**Acceptance Scenarios**:

1. **Given** a valid JPEG or PNG image of a meal, **When** a POST request is submitted with
   the image, **Then** the API returns the names of recognized foods, total calories,
   protein (g), fat (g), and carbohydrates (g).

2. **Given** a valid image containing multiple food items (e.g., plate with rice, chicken,
   and salad), **When** the request is submitted, **Then** the API returns a per-food
   breakdown as well as aggregated nutritional totals.

3. **Given** an image that does not contain recognizable food (e.g., a blank wall),
   **When** the request is submitted, **Then** the API returns a 422 response explaining
   that no food was identified in the image.

4. **Given** a corrupted or unreadable image file, **When** the request is submitted,
   **Then** the API returns a 400 response with a clear error message.

5. **Given** an image file larger than 10 MB, **When** the request is submitted, **Then**
   the API returns a 400 response indicating the file exceeds the size limit.

6. **Given** a file in an unsupported format (e.g., PDF, BMP), **When** the request is
   submitted, **Then** the API returns a 400 response indicating the format is not accepted.

---

### User Story 2 - Retrieve Meal Analysis History (Priority: P2)

A user can retrieve a list of their previously analyzed meals, allowing them to track
cumulative nutritional intake and review past results without re-submitting photos.

**Why this priority**: Without history, users must re-analyze every meal they want to
reference. History is what transforms a one-shot tool into a daily nutrition companion.

**Independent Test**: Can be tested independently by analyzing one or more meals (US1),
then calling the history endpoint and confirming the results appear in the list ordered
by date.

**Acceptance Scenarios**:

1. **Given** a user has analyzed at least one meal, **When** they request their meal
   history, **Then** the API returns a list of past analyses ordered by date descending,
   each including the identified foods and nutritional totals.

2. **Given** a user has no analyzed meals, **When** they request their meal history,
   **Then** the API returns an empty list with a 200 status.

3. **Given** a user requests history filtered by a specific date (YYYY-MM-DD),
   **When** the request includes the date parameter, **Then** only analyses from that
   calendar day are returned.

---

### User Story 3 - Delete a Meal Analysis Record (Priority: P3)

A user can delete a specific meal analysis record from their history.

**Why this priority**: Users may accidentally submit non-food images or want to remove
incorrect analyses. Deletion is a basic data control expectation.

**Independent Test**: Can be tested by analyzing a meal, deleting the resulting record by
its ID, then confirming it no longer appears in the history.

**Acceptance Scenarios**:

1. **Given** a meal analysis record exists and belongs to the requesting user, **When**
   a DELETE request is sent with the record's ID, **Then** the record is removed and a
   204 No Content response is returned.

2. **Given** a meal analysis ID that does not exist, **When** a DELETE request is sent,
   **Then** the API returns a 404 response.

---

### Edge Cases

- What happens when the AI vision service is temporarily unavailable?
- What if the image contains food but none of the identified items can be matched in the
  nutritional database?
- What if the image is valid and contains food, but the AI returns very low confidence
  for all identified items?
- What is the behaviour when a user submits the exact same image twice in quick succession?
- What happens if the `userId` value is empty or whitespace?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST accept a meal photo (JPEG or PNG, maximum 10 MB) via a POST
  endpoint and return a nutritional analysis of the identified food items.

- **FR-002**: System MUST identify one or more food items present in the submitted image
  using an AI image recognition service.

- **FR-003**: For each identified food item, the system MUST return the food name,
  estimated calories, protein (g), fat (g), and carbohydrates (g) based on a standard
  serving size.

- **FR-004**: System MUST return aggregated nutritional totals (total calories, total
  protein, total fat, total carbs) across all identified food items in the same response.

- **FR-005**: System MUST persist each completed meal analysis (food items + totals +
  timestamp) associated with a user-supplied identifier for later retrieval.

- **FR-006**: System MUST provide an endpoint to retrieve a user's meal analysis history,
  returning results ordered by most recent first, with optional filtering by date.

- **FR-007**: System MUST provide an endpoint to delete a specific meal analysis record
  by its unique identifier.

- **FR-008**: System MUST return a 422 response with a descriptive message when no food
  items are detected in the submitted image.

- **FR-009**: System MUST validate image size and format before invoking the AI service,
  returning a 400 response for invalid inputs.

- **FR-010**: System MUST NOT store the raw image bytes — only the analysis result
  (identified foods and nutritional values) is persisted.

### Key Entities

- **MealAnalysis**: The result of a single meal photo submission. Attributes: unique ID,
  userId, analyzedAt (UTC timestamp), list of identified foods, aggregated totals.

- **IdentifiedFood**: A single food item detected in the image. Attributes: name,
  estimatedCalories, proteinGrams, fatGrams, carbGrams. Belongs to one MealAnalysis.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users receive a complete nutritional analysis response in under 10 seconds
  for a standard meal photo (under 5 MB) under normal load.

- **SC-002**: The API correctly identifies at least one food item in 85% of submitted
  photos that clearly show food.

- **SC-003**: Users can retrieve their full meal analysis history with a single API call
  and see all past results without re-submitting photos.

- **SC-004**: All invalid input scenarios (wrong format, oversized file, no food detected)
  return structured error messages that a client application can display directly to users
  without modification.

- **SC-005**: The API returns no 500 errors for invalid or unexpected user inputs — all
  foreseeable input errors are handled gracefully.

## Out of Scope

- Frontend or mobile application UI (client is responsible for capturing the photo)
- Automatic portion size estimation from the image (standard serving sizes are used in v1)
- Meal recommendations, diet planning, or goal tracking
- Social features, sharing, or multi-user collaboration
- Real-time streaming of analysis progress
- Support for video or multiple-image submissions
- Calorie goal setting (separate feature)

## Assumptions

- Users identify themselves via a client-supplied `userId` (GUID). No authentication
  server or login flow is required in v1; the `userId` is trusted as provided.
- Nutritional data (calories, macros) is sourced from the USDA FoodData Central API,
  consistent with the existing project approach. The AI service identifies food names;
  those names are then looked up in the nutrition reference database.
- The AI vision service identifies food items by name and confidence score. Items below
  a minimum confidence threshold are excluded from the response.
- Images are processed in memory only — raw image bytes are not written to disk or
  stored in any database.
- Standard serving sizes from the nutrition database are used when portion size cannot
  be inferred from the image.
- JPEG and PNG are the only supported image formats in v1.
- Maximum accepted image size is 10 MB.
