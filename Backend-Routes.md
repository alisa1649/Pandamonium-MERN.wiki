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
* POST api/forums/forumName/posts
* POST api/forums/forumName/:postId (this route is for comments-postId is the parent post)
* DELETE api/forums/forumName/:postId
* GET api/forums/forumName/:postId
* GET api/forums/forumName/posts

* BONUS: Upvotes and Downvotes

