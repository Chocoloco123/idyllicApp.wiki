# Images

GET `/api/images`
- get all images

POST `/api/images/newImage`
- add a new image

PATCH `/api/images/:imageId(\\d+)/edit`
- update an image by image id

DELETE `/api/images/:imageId(\\d+)/delete`
- delete an image by image id

# Comments
GET `/api/comments`
- get all comments

POST `/api/comments/:imageId(\\d+)/newComment`
- add comment for a specific image

DELETE `/api/comments/:commentId(\\d+)/delete`
- delete a comment with a specific id
