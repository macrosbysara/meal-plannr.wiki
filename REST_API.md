# Meal Plannr REST API

## Base Namespace
/wp-json/mealplannr/v1

---

## Ingredients Endpoints

### Batch Update Ingredients
- **URL:** `/ingredients/batch`
- **Method:** `POST`
- **Permission:** `edit_posts`
- **Payload:**

```json
{
  "recipe_id": 123,
  "ingredients": [
    {
      "name": "Chicken Breast",
      "qty_volume": 1.0,
      "unit_volume": "cup",
      "qty_weight": 200,
      "unit_weight": "grams"
    },
    {
      "name": "Salt",
      "qty_volume": 0.5,
      "unit_volume": "tsp",
      "qty_weight": 3,
      "unit_weight": "grams"
    }
  ]
}
```

- Response
```json
{
  "success": true
}
```

---

## Macros Endpoints

### Add / Update Macros
	•	URL: /recipes/{id}/macros
	•	Method: POST
	•	Permission: edit_posts
	•	Payload:
```json
{
  "protein": 30,
  "carbs": 50,
  "fat": 10
}
```
• Response:
```json
{
  "id": 123,
  "protein": 30,
  "carbs": 50,
  "fat": 10
}
```

### Delete Macros
	•	URL: /recipes/{id}/macros
	•	Method: DELETE
	•	Permission: edit_posts
	•	Response:
```json
{
  "recipe_id": 123,
  "macros_deleted": true
}
```

---

## Notes
	•	Endpoints are secured via current_user_can('edit_posts').
	•	Batch syncing ensures the database matches the latest block state.
	•	Future endpoints may include recipe_usage for per-user/household metrics.