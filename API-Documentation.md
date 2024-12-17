# Backend Routes
## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/session
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "about": null
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "about": null
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/users/:id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "about": null
      }
    }
    ```

* Error response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
### Update about

Allows user to update their about section

* Require Authentication: false
* Request
  * Method: PUT
  * Route path: /api/users/:id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "about": "I love basketball! My favorite team is the Lakers!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully updated"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "about": "message required"
      }
    }
    ```

## POSTS

### Get all about a specified player

Returns all posts for player by id.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/posts/:playerId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "title": "Post title",
          "body": "Post body",
          "playerId": 234
        }
      ]
    }
    ```
* Error response: Couldn't find a player with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Player couldn't be found"
    }
    ```

### Get all Posts from the Current User

Returns all the posts created by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/posts/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "title": "Post title",
          "body": "Post body",
          "playerId": 234
        }
      ]
    }
    ```

### Create a Post

Creates and returns a new post.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/posts/:playerId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
          "title": "Post title",
          "body": "Post body",
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "id": 1,
          "userId": 1,
          "title": "Post title",
          "body": "Post body",
          "playerId": 234
       }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required",
        "body": "Body is required",
      }
    }
    ```
### Edit a Post 

Updates an existing post.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: /api/posts/:postId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
          "title": "Post title",
          "body": "Post body",
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "id": 1,
          "userId": 1,
          "title": "Post title",
          "body": "Post body",
          "playerId": 234
       }
    ```
* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required",
        "body": "Body is required",
      }
    }
    ```
* Error Response: User not authorized
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Delete a Post

Delete an existing post.

* Require Authentication: true
* Request
  * Method: Delete
  * Route path: /api/posts/:postId
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "message": "Successfully Deleted"
       }
    ```

* Error Response: User not authorized
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

## LISTS

### Get Top 5 List of the Current User

Returns user top 5 list.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/lists/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "player1": 234,
      "player2": 123,
      "player3": 345,
      "player4": 456,
      "player5": null
    }
    ```
* Error response: Couldn't find a user with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found"
    }
    ```
### Add a player to your list 

Updates an existing list.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: /api/lists/:listid
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
          "player": 678,
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "id": 1,
          "userId": 1,
          "player1": 234,
          "player2": 123,
          "player3": 345,
          "player4": 456,
          "player5": 678, 
       }
    ```
* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
           "player": "Player not found"
      }
    }
    ```

* Error Response: User already has 5 players on list
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Can only have 5 players, must delete one first",
    }
    ```
* Error Response: User not authorized
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Delete a Player from a list

Delete an existing player from a top 5 list.

* Require Authentication: true
* Request
  * Method: Delete
  * Route path: /api/lists/:listId/:playerId
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
         "id": 1,
         "userId": 1,
         "player1": 234,
         "player2": 123,
         "player3": 345,
         "player4": 456,
         "player5": null
       }
    ```

* Error Response: User not authorized
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

## LIKES

### Get all Likes for a player

Returns all the likes for a player by id.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/likes/:playerId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": [
        {
          "userId": 1,
        },
        {
          "userId": 2,
        },
        {
          "userId": 3,
        }
      ]
    }
    ```

### Add a like

Add a like for a player.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/likes/:playerId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
          "userId": 1,
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "userId": 1,
          "playerId": 234
       }
    ```
* Error Response: User has already liked player 
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Player already liked",
    }
    ```
### Remove a like

Remove an existing like.

* Require Authentication: true
* Request
  * Method: Delete
  * Route path: /api/likes/:playerId
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
         "message": "successfully deleted",
       }
    ```
* Error Response: User not authorized
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```