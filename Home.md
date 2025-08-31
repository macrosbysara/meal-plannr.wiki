# Meal Plannr Plugin Wiki

## Overview
Meal Plannr is a WordPress plugin for creating, managing, and sharing recipes across households.  
It includes:

- A custom post type (`recipe`) for recipes.
- Custom Gutenberg blocks for recipe content and ingredients.
- Custom tables for optimized querying of ingredients, macros, and user/household usage.
- REST API endpoints for synchronizing blocks with the database.

## Architecture
High-level flow: Gutenberg Blocks → React Hooks → REST API → Table Handlers / Services → Database
- Blocks: `recipe-block`, `ingredient-block`, `recipe-meta-block`
- Hooks: `useIngredientSync`, `useMacroSync`
- Tables: `mp_recipes`, `mp_ingredients`, `recipe_usage`
- Services: `Recipe_Service` orchestrates multi-table operations

## Links
- [Tables](https://github.com/macrosbysara/meal-plannr/wiki/Blocks)
- [Blocks](https://github.com/macrosbysara/meal-plannr/wiki/Gutenberg-Blocks)
- [REST API](https://github.com/macrosbysara/meal-plannr/wiki/REST_API)
- [Hooks](Hooks.md)
- [Architecture](Architecture.md)