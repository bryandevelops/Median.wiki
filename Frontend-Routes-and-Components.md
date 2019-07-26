# Component Structure

* `Root`
  * `App`
    * `NavBar`
    * `Home`
    * `Feed`
    * `Sidebar`
    * `Footer`

# Frontend Routing

* `Route`
  * `Component`
    * Description

***

* `/`
  * `Feed`
    * The default homepage. Will render whether logged in or not
* `/login`
  * `SessionForm`
    * From this form, on Submit it will link to home page
* `/signup`
  * `SessionForm`
    * From this form, on Submit it will link to home page
* `/users/:id`
  * `Profile`
    * Will display a user profile which will be a feed of all their written stories. The profile page will also display follower count however it will only allow you to follow/unfollow users from their profile if logged in
* `/stories/:id`
  * `StoryShow`
    * The show page for a story that was clicked on. At the end of the written content, a response form will only display if logged in, but already posted responses will still be available to read if not. Clap functionality for stories and responses will only work if logged in
* `/stories/new`
  * `StoryForm`
    * This is where current users will be able to write up new stories to post to their profile feed
* `/stories/:id/update`
  * `StoryForm`
    * When a current user clicks to update a posted story they will be linked here
