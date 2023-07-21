# Users
## All endpoints that require **authentication**
Response for all endpoints that require a current user to be logged in
* Request: endpoints that require authentication
    * Error Response: Require authentication
        * Status Code: 401
        * Headers:
            * Content-Type: application/json
            * Body:
 ```json
{
  "message": "Authentication required",
  "statusCode": 401
}
```
## All endpoints that require proper **authorization**
Response for all endpoints that require authentication _and_ the current user does not have the correct role(s) or permission(s).
* Request: endpoints that require proper authorization
    * Error Response: Require proper authorization
        * Status Code: 403
        * Headers:
            * Content-Type: application/json
            * Body:
 ```json
{
  "message": "Forbidden",
  "statusCode": 403
}
```
## Get User by :id 
Returns the information about the user that is searched for.
* Require Authentication: true
* Request
    * Method: GET
    * URL: /api/user/:userId
    * Body: none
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
    "owner": "False",
    "phoneNumber": 1234567891
  }
}
```
## Log In a User
Logs in a current user with valid credentials and returns the current user's information.
* Require Authentication: false
* Request
    * Method: POST
    * URL: /api/auth/login
    * Headers:
            * Content-Type: application/json
            * Body:
```json
{
  "email": "john.smith@gmail.com",
  "password": "secret password"
}
```

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
        * Body:
``` json
{
  "user": {
      "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "owner": "False",
    "phoneNumber": 1234567891
  }
}
```
* Error Response: Invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
        * Body:
``` json
{
  "message": "Invalid credentials",
  "statusCode": 401
}
```
* Error response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
        * Body:
``` json
{
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "credential": "Email or username is required",
    "password": "Password is required"
  }
}
```

## Sign Up a User
Creates a new user, logs them in as the current user, and returns the current user's information.
* Require Authentication: false
* Request
    * Method: POST
    * URL: /api/auth/signup
    * Headers:
        * Content-Type: application/json
        * Body:

``` json
{
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "owner": "False",
      "phoneNumber": 1234567891,
      "password": "secret password"
}
```
* Successful Response
    * Status Code: 200
    * Headers:
       * Content-Type: application/json
       * Body:
``` json
{
    "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "owner": "False"
    "phoneNumber”: 1234567891,
}  
```

* Error response: User already exists with the specified email or phone number
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
        * Body:
``` json
{
  "message": "User already exists",
  "statusCode": 403,
  "errors": {
    "email": "User with that email already exists"
    "phoneNumber": "User with that number already exists"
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
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "email": "Invalid email",
    "phoneNumber": "Phone is required",
    "firstName": "First Name is required",
    "lastName": "Last Name is required"
  }
}
```