# Backend Routes
### HTML

* `"GET"   /   StaticPagesController#root`

### API Endpoints

`Users`
* `"POST"   /api/users   API::UsersController#new`
  * Sign-up

`Session`
* `"POST"   /api/session   API::SessionsController#create`
  * Log-in
* `"DELETE"   /api/session   API::SessionsController#destroy`
  * Log-out

`Stories`
* `"GET"   /api/stories   API::StoriesController#index`
  * Retrieve all stories
* `"GET"   /api/stories/:id   API::StoriesController#show`
  * Retrieve single story based on story id
* `"POST"   /api/stories   API::StoriesController#create`
  * Create a new story
* `"PATCH"   /api/stories/:id   API::StoriesController#update`
  * Update an existing story based on story id
* `"DELETE"   /api/stories/:id   API::StoriesController#destroy`
  * Remove a story based on story id