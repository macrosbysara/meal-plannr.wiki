Meal Plannr uses custom React hooks to synchronize Gutenberg block data with custom tables via the REST API.

---

## `useIngredientSync`

### Purpose
- Collects all `ingredient-block`s from a `recipe-block` and batches them to `/ingredients/batch` on post save.

### Usage
```js
import { useIngredientSync } from '../hooks/useIngredientSync';

export default function RecipeEditor({ recipeId }) {
    useIngredientSync(recipeId);

    return (
        <div>
            {/* Your recipe-block content */}
        </div>
    );
}

### Behavior
- Runs on post save (isSavingPost && !isAutosavingPost).
- Traverses nested blocks to collect all ingredient attributes.
- Posts JSON array of ingredients to REST endpoint.

⸻

## `useMacroSync` (planned)

### Purpose
- Syncs recipe macros (protein, carbs, fat) to /recipes/{id}/macros on post save.

### Example Usage
```js
import { useMacroSync } from '../hooks/useMacroSync';

export default function RecipeMetaEditor({ recipeId, macros }) {
    useMacroSync(recipeId, macros);

    return (
        <div>
            {/* Macro input fields */}
        </div>
    );
}
```

Behavior
- POSTs macros on save; optionally DELETEs if cleared.
- Ensures DB and block editor stay in sync.

⸻

## Notes
- Hooks are non-visual components — they do not render any HTML.
- They allow the block editor to stay declarative and prevent partial writes during block manipulation.