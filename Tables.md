# Meal Plannr Custom Tables

## 1. Recipes Table (`mp_recipes`)
Stores recipe metadata and static macros.

| Column       | Type       | Description                         |
|--------------|-----------|-------------------------------------|
| recipe_id    | BIGINT PK | Foreign key to `wp_posts.ID`        |
| protein      | FLOAT     | Protein in grams                     |
| carbs        | FLOAT     | Carbohydrates in grams               |
| fat          | FLOAT     | Fat in grams                         |
| created_at   | DATETIME  | Recipe creation timestamp            |
| updated_at   | DATETIME  | Last update timestamp                |

Notes:
- Macros stored here for easy querying/filtering.
- Static per-recipe; not per-user.

## 2. Ingredients Table (`mp_ingredients`)
Stores ingredients for each recipe.

| Column        | Type       | Description                         |
|---------------|-----------|-------------------------------------|
| ingredient_id | BIGINT PK | Auto-increment ID                    |
| recipe_id     | BIGINT FK | References `mp_recipes.recipe_id`   |
| name          | VARCHAR   | Ingredient name                      |
| qty_volume    | FLOAT     | Quantity by volume                   |
| unit_volume   | VARCHAR   | Unit for volume                      |
| qty_weight    | FLOAT     | Quantity by weight                   |
| unit_weight   | VARCHAR   | Unit for weight                      |

Notes:
- Ingredients are stored as rows for batch syncing and programmatic shopping list generation.

## 3. Recipe Usage Table (`recipe_usage`)
Tracks user/household-specific usage metrics.

| Column        | Type       | Description                          |
|---------------|-----------|--------------------------------------|
| id            | BIGINT PK | Auto-increment                        |
| recipe_id     | BIGINT FK | References `wp_posts.ID`             |
| user_id       | BIGINT FK | References `wp_users.ID`             |
| household_id  | BIGINT FK | Optional, references households      |
| times_used    | INT       | Number of times used                  |
| last_used     | DATETIME  | Last usage timestamp                  |

Notes:
- Avoids storing per-user data in recipe tables.
- Can be joined with recipes for per-user analytics.