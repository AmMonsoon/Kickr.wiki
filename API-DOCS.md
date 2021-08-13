## Creating

POST `/users/signup`
> Submit the user registration form to create a new user

POST `/users/login`
> Submit the user login form to log in and create a session

POST `/images/:id/comments`
> Submit an comment to a specific image which will dynamically be added to the comments list

## Reading 

GET `/images/:id/comments`
> Returns a json of all comments associated with that image


## Updating

PUT `/images/:id`
> Used to dynamically change any of the image's  with a JSON request

PUT `/comments/:id`
> Used to dynamically alter any of the comment's attributes  with a JSON request

## Deleting

DELETE `/images/:id`
> Used to delete and dynamically remove an image

DELETE `/comments/:id`
> Used to delete and dynamically remove a comment from a image