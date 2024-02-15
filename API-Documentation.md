##### Table of Contents

1. [User Authentication/Authorization](#user-authenticationauthorization)
   - [Authentication Endpoints](#all-endpoints-that-require-authentication)
   - [Authorization Endpoints](#all-endpoints-that-require-proper-authorization)
   - [Get Current User](#get-the-current-user)
   - [Log-In User](#log-in-a-user)
   - [Sign-Up User](#sign-up-a-user)
2. [Steps](#steps)
   - [Get all Steps]
   - [Get a Step]
   - [Create a Step] (TBD)
   - [Update a Step] (TBD)
   - [Delete a Step] (TBD)
3. [Step Quizzes](#step-quizzes)
   - [Get all Quiz Attempts of a User]
   - [Get a Quiz Attempt of a User]
   - [Create Quiz Attempt]
   - [Update Quiz Attempt]
   - [Delete Quiz Attempt]
4. [Step Quiz Questions](#step-quiz-questions)
   - [Create Step Quiz Question] (TBD)
   - [Update Step Quiz Question] (TBD)
   - [Delete Step Quiz Question] (TBD)
5. [Step Quiz Questions](#step-quiz-questions)
6. [Action Items](#action-items)
   - [Get all Action Items of a User](#get-all-action-items-of-a-user)
   - [Get all Action Items of a User by Step Number](#get-all-action-items-of-a-user-by-step-number)
   - [Update Action Item of a User](#update-action-item-of-a-user)
   - [Create Action Item (Description)] (TBD)
   - [Update Action Item (Description)] (TBD)
   - [Delete Action Item (Description)] (TBD)

---

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 403
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: "GET"
  - URL: "/current"
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Successful Response when there is no logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: "POST"
  - URL: "/current"
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 403
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": ["Email or username is required", "Password is required"]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: "POST"
  - URL: "/users"
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": ["User with that email already exists"]
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": ["User with that username already exists"]
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Invalid email",
        "Username is required",
        "First Name is required",
        "Last Name is required"
      ]
    }
    ```

---

## STEP QUIZZES

TODO:

```
Get All Step Quizzes of a User
Get All Quiz Attempts of a User
Get an Attempt by ID for a User
If we are not hardcoding the quizzes:
Create Step Quiz
Update Step Quiz
Delete Step Quiz
Create Step Quiz Question
Update Step Quiz Question
Delete Step Quiz Question
```

---

## ACTION ITEMS

### Get all Action Items of a User

Returns all the action items for a user

- Require Authentication: true
- Request

  - Method: "GET"
  - URL: "/action-items/user/:userID"
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "userActionItems": [
       {
        "id": 1,
        "is_done": true,
        "description_id": 1,
        "user_id": 1,
        "step_id": 1
       },
       ...
       ...
       {
        "id": 25,
        "is_done": true,
        "description_id": 25,
        "user_id": 1,
        "step_id": 5
       },
       ...
       ...
       {
        "id": 50,
        "is_done": true,
        "description_id": 50,
        "user_id": 1,
        "step_id": 10
       },
      ]
    }
    ```

- Error response: Couldn't find user with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get all Action Items of a User by Step Number

Returns all the action items for a user by step number

- Require Authentication: true
- Request

  - Method: "GET"
  - URL: "/action-items/step/:stepNum/user/:userID"
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "userActionItems": [
        {
          "id": 1,
          "is_done": true,
          "description_id": 1,
          "user_id": 1,
          "step_id": 1
        },
        {
          "id": 2,
          "is_done": false,
          "description_id": 2,
          "user_id": 1,
          "step_id": 1
        },
        {
          "id": 3,
          "is_done": false,
          "description_id": 3,
          "user_id": 1,
          "step_id": 1
        },
        {
          "id": 4,
          "is_done": false,
          "description_id": 4,
          "user_id": 1,
          "step_id": 1
        },
        {
          "id": 5,
          "is_done": false,
          "description_id": 5,
          "user_id": 1,
          "step_id": 1
        }
      ]
    }
    ```

- Error response: Couldn't find step number

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Step couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Couldn't find user

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Update Action Item of a User

### Create a Spot

Creates and returns a new spot.

- Require Authentication: true
- Request

  - Method: "POST"
  - URL: "/spots"
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "OBJECT_NAME": {
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
        "KEY": VALUE,
      }
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Street address is required",
        "City is required",
        "State is required",
        "Country is required",
        "Latitude is not valid",
        "Longitude is not valid",
        "Name must be less than 50 characters",
        "Description is required",
        "Price per day is required"
      ]
    }
    ```

```
Future Admin Endpoints:
 - Create Action Item (Description)
 - Update Action Item (Description)
 - Delete Action Item (Description)
```

---
