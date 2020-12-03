## Frontend Routes

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/recipes/:recipeId`
  * `RecipeComponent`
  * `IngredientsIndex`
      * `IngredientsIndexItem`
  * `DirectionsIndex`
      * `DirectionsIndexItem`
  * `CommentsIndex`
    * `CommentsIndexItem`
  * `TagsComponent`
* `/user/:userId/recipeBox`
  * `RecipeBoxIndex`
    * `RecipeBoxIndexItem`
* `/recipes/new`
  * `RecipeForm`
* `/recipes/:recipeId/edit`
  * `RecipeForm`