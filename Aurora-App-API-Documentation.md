# Aurora App API Documentation
## Introduction
The Aurora API is designed to support the Aurora full stack web application. The purpose of the site is to inform about the upcoming Aurora Mental Health AI. The API's full functionality is locked behind admin authentication, which allows the admin to post blogs, topics, subscriptions, and testimonials.

API Base URL (subject to change): http://52.23.181.75:5001/

## ENDPOINTS

## AUTH ROUTES

### API DOCS ROUTE
* Route to show all endpoints in the API as well as a brief description of their purposes
* URL: '/api/docs'
* HTTP Method: GET
* Response:
  * Status Code : 200 OK
  * Response Body: `{'endpoint url': [[METHOD], ['Description]]}`

### AUTH ROUTE
* Route to authenticate a user
* URL: '/api/auth'
* HTTP Method: GET
* Response:
  * Status Code : 200 OK
  * Response Body: 
    * if logged in: `{"user id", "username", "updated_at", "created_at"}`
    * if not logged in: `{"errors": ["Unauthorized"]}`

### LOGOUT ROUTE
* Route to log a user out
* URL: '/api/auth/logout'
* HTTP Method: GET
* Response:
  * Status Code : 200 OK
  * Response Body: `{"message": "User logged out"}`

### LOGOUT ROUTE
* Route to log a user out
* URL: '/api/auth/logout'
* HTTP Method: GET
* Response:
  * Status Code : 200 OK
  * Response Body: `{"message": "User logged out"}`

### LOGIN ROUTE
* Route to log a user in
* URL: '/api/auth/login'
* HTTP Method: POST
* Request Body: `{"username", "password"}`
* Response:
  * Successful login:
    * Status Code: 200 OK
    * Response Body: `{"id", "username", "created_at", "updated_at"}`
  * Unsuccessful Login:
    * Status Code: 401 Unauthorized
    * Response Body: `{"errors"}`


### UPDATE CURRENT USER PASSWORD
* Route to change the password of the current user
* Requires login
* URL: '/api/auth/update-password'
* HTTP Method: PUT
* Request Body: `{"password"}`
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{"id", "username", "created_at", "updated_at"}`
  * Unsuccessful:
    * Status Code: 401 Unauthorized
    * Response Body: `{"errors"}`


## BLOG ROUTES

### GET ALL BLOGS
* Route to get all of the blogs stored in the DB
* URL: '/api/blogs'
* HTTP Method: GET
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{"blogs", [{'id', 'thumbnail', 'title', 'body', 'topic_id', 'topic': {'id', 'color'}, 'created_at', 'updated_at']}`

### GET SINGLE BLOG
* Route to get a single blog by its id
* URL: '/api/blogs/:blogId'
* HTTP Method: GET
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{'id', 'thumbnail', 'title', 'body', 'topic_id', 'topic': {'id', 'color'}, 'created_at', 'updated_at'}`

### POST BLOG
* Route to get all of the blogs stored in the DB
* Login Required
* URL: '/api/blogs/create'
* HTTP Method: POST
* Request Body: `{'title', 'body', 'topic_id', 'thumbnail'}`
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{'id', 'thumbnail', 'title', 'body', 'topic_id', 'topic': {'id', 'color'}, 'created_at', 'updated_at'}`
  * Unsuccessful:
    * Status Code: 401 Unauthorized
    * Response Body: `{"errors"}`
    
### DELETE BLOG
* Route to delete a blog post by its id
* Login Required
* URL '/api/blogs/:blogId/delete
* HTTP Method: DELETE
* Response:
   * Successful:
      * Status Code: 200 OK
      * Response Body: `{"message"}`
   * Unsuccessful:
      * Status Code: 404 Not found
      * Response Body: `{"errors":  "Blog not found"}`

### EDIT BLOG
* Route to edit a blog by its id
* Login Required
* URL: '/api/blogs/:blogId/edit'
* HTTP Method: PUT
* Request Body: `{'title', 'body', 'topic_id', 'thumbnail'}`
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{'id', 'thumbnail', 'title', 'body', 'topic_id', 'topic': {'id', 'color'}, 'created_at', 'updated_at'}`
  * Unsuccessful:
    * Status Code: 401 Unauthorized
    * Response Body: `{"errors"}`

## TOPIC ROUTES

### GET ALL TOPICS
* Route to get all of the topics stored in the DB
* URL: '/api/topics'
* HTTP Method: GET
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{"topics", [{'id', 'topic', 'color', 'blogs': [{'id', 'title', 'thumbnail', 'topic_id', 'body', 'created_at', 'updated_at'}]]}`

### GET SINGLE TOPIC
* Route to get a single blog by its id
* URL: '/api/blogs/:blogId'
* HTTP Method: GET
* Response:
  * Successful:
    * Status Code: 200 OK
    * Response Body: `{'id', 'topic', 'color', 'blogs': [{'id', 'title', 'thumbnail', 'topic_id', 'body', 'created_at', 'updated_at'}]}`
  * Unsuccessful:
    * Status Code: 404 NOT FOUND
    * Response Body: `{"errors", "Topic not found"}`

### POST TOPIC
* Route to post a topic
* Login Required
* URL: '/api/topics/create'
* HTTP Method: POST
* Request Body: `{'topic', 'color'} *color is optional and must be a hex code
* Response:
  * Successful:
     * Status Code: 200 OK
     * Response Body: `{'topic', 'color', 'blogs': []}`
  * Unsuccessful:
     * Status Code: 401 Unauthorized
     * Response Body: `{"errors"}`

### DELETE TOPIC
* Route to delete a topic by its id
* Login Required
* URL: '/api/topics/:topicId/delete'
* HTTP Method: DELETE
* Response:
  * Successful:
     * Status Code: 200
     * Response Body: `{'message'}`
  * Unsuccessful
     * Status Code: 404 NOT FOUND
     * Response Body: `{"errors": "Topic not found"}`

### EDIT TOPIC
* Route to edit a topic by its id
* Login Required
* URL: '/api/topics/:topicId/edit'
* HTTP Method: PUT
* Request Body:
   * Successful:
      * Status Code: 200 OK
      * Response Body: `{'id', 'topic', 'color', 'blogs': [{'id', 'title', 'thumbnail', 'body', 'updated_at', 'created_at'}]}`
   * Unsuccessful: 
      * Status Code: 401 Unauthorized
      * Response Body: `{"errors"}`

## TESTIMONIALS ROUTES

### GET ALL TESTIMONIALS
* Route to get all testimonials stored in the DB
* URL: '/api/testimonial'
* HTTP Method: GET
* Response:
   * Status Code: 200 OK
   * Response Body: `{'testimonials': [{'id', 'profile_pic', 'first_name', 'last_name', 'stars', 'body', 'favorited', 'created_at'}]}`

### GET TESTIMONIAL
* Route to get a single testimonial by its id
* URL: '/api/testimonial/:testimonialId'
* HTTP Method: GET
* Response:
   * Status Code: 200 OK
   * Response Body: `{'id', 'profile_pic', 'first_name', 'last_name', 'stars', 'body', 'favorited', 'created_at'}`

### POST TESTIMONIAL
* Route to post a new testimonial
* URL: '/api/testimonial/new'
* HTTP Method: POST
* Request Body: `{'first_name', 'last_name', 'body', 'stars', 'profile_pic'}` *profile_pic is optional
* Response:
   * Successful:
      * Status Code: 200 OK
      * Response Body: `{'id', 'profile_pic', 'first_name', 'last_name', 'stars', 'body', 'favorited', 'created_at'}`
   * Unsuccessful:
      * Status Code: 401 Unauthorized
      * Response Body: `{"errors"}`

### DELETE TESTIMONIAL
* Route to delete a testimonial by its id
* Login Required
* URL: '/api/testimonial/:testimonialId/delete'
* HTTP Method: DELETE
* Response:
   * Successful:
      * Status Code: 200
      * Response Body: `{"message"}`
   * UnsuccessfulL:
      * Status Code: 404 NOT FOUND
      * Response Body: `{"errors": "Testimonial not found"}`

## SUBSCRIPTION ROUTES

### GET ALL SUBSCRIBERS
* Route to get all subscribers (linked to mailchimp API)
* Login Required
* URL '/api/subs'
* HTTP Method: GET
* Response:
   * Successful:
   * Unsuccessful:
      * Status Code: 200 OK
      * Response Body: `{"Error": {"type", "title", "status", "detail", "instance"}`

### DELETE SUBSCRIBER
* Route to delete a subscriber by their id
* Login Required
* URL: '/api/subs/:subscriberId/delete'
* HTTP Method: DELETE
* Response:
   * Successful:
      * Status Code: 200 OK
      * Response Body: `{"message"}`
   * Unsuccessful:
      * Status Code: 200 OK
      * Response Body: `{'Error'}`

## SPLASH PAGE ROUTES

### GET ALL SPLASH PARAGRAPHS
* Route to get all of the paragraphs for the splash page stored in the DB
* URL: '/api/splash'
* HTTP Method: GET
* Response: 
   * Status Code: 200 OK
   * Response Body: `{"paragraphs": [{'id', 'title', 'header', 'paragraph', 'created_at'}]}`

### GET A SPLASH SECTION BY ID
* Route to get a splash paragraph by its id
* URL: '/api/splash/:splashId'
* HTTP Method: GET
* Response:
   * Successful:
      * Status Code: 200 OK
      * Response Body: 
   * Unsuccessful:
      * Status Code: 404 NOT FOUND
      * Response Body: `{"errors": "splash paragraph not found"}`