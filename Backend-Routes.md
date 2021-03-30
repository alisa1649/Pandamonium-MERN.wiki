# Users
* GET api/users/userId
* POST api/users/
* DELETE api/users/userId


# Session
* POST api/session/
* DELETE api/session/

# Forums
* GET api/forums/:forumName

# Posts
* POST api/forums/:forumId/posts
* POST api/forums/:forumId/:postId (this route is for comments-postId is the parent post)
* DELETE api/forums/:forumId/:postId
* GET api/forums/:forumId/:postId
* GET api/forums/:forumId/posts

* BONUS: Upvotes and Downvotes

