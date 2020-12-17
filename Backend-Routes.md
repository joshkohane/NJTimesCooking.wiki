## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `recipes`
* `GET /api/recipes` - returns appropriate recipes (from search)
* `GET /api/recipes/:id` - returns recipe
* `POST /api/recipes` - creates a recipe
* `PATCH /api/recipes/:id` - edit a recipe - only user can edit their own
* `DELETE /api/recipes/:id` - remove a recipe - only user can remove their own

## `comments`
* `POST /api/recipes/:recipe_id/comments` - user can comment on recipe
* `DELETE /api/comments/:id` - user can delete their own comment

## `saves`
* `POST /api/recipes/:recipe_id/saves` - save a recipe
* `DELETE /api/saves/:id` - unsave a recipe