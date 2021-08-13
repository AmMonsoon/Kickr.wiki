## User Navigation
GET `/`  
> Navigates user to the home page of the application  

GET `/signup`  
> Navigates user to the registration page and renders a form  

GET `/login`  
> Navigates user to the login page and renders a form  

GET `/users/:id`  
> Navigates user to specific user's page to view any albums and images they've posted 

GET `/profile`  
> Navigates user to their own user page  

## Images
GET `/images`
> Navigates user to the images page

GET `/images/:id`
> Navigates user to a specific image page with associated comments
> Redirected to this page upon submission of an image

GET `/images/new`
> Navigates user to a page with a form to add an image
