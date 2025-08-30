# Meal Plannr Gutenberg Blocks

## Block Hierarchy
recipe-block
└─ ingredient-block (multiple)
└─ recipe-meta-block (macros)

## 1. Recipe Block (`meal-plannr/recipe-block`)
- Top-level container for a recipe.
- Attributes:
  | Attribute | Type | Default | Description |
  |-----------|------|---------|-------------|
  | recipeId  | int  | null    | WP Post ID |
- Contains multiple `ingredient-block`s and optional `recipe-meta-block`.

## 2. Ingredient Block (`meal-plannr/ingredient-block`)
- Represents one ingredient.
- Attributes:
  | Attribute       | Type   | Default | Description                |
  |-----------------|-------|---------|----------------------------|
  | name            | string | ''     | Ingredient name            |
  | quantityVolume  | float  | 0      | Quantity by volume         |
  | unitVolume      | string | ''     | Unit of volume             |
  | quantityWeight  | float  | 0      | Quantity by weight         |
  | unitWeight      | string | ''     | Unit of weight             |
  | ingredientId    | int    | null    | DB ID of ingredient row    |

- Side effect: synchronized with `mp_ingredients` table on post save using `useIngredientSync` hook.

## 3. Recipe Meta Block (`meal-plannr/recipe-meta-block`)
- Editable macros for the recipe.
- Attributes:
  | Attribute | Type  | Default | Description |
  |-----------|------|---------|-------------|
  | protein   | float | 0       | Protein in grams |
  | carbs     | float | 0       | Carbs in grams |
  | fat       | float | 0       | Fat in grams |

- Side effect: synchronized with `mp_recipes` table on post save using `useMacroSync` hook.