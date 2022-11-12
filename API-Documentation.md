# API Documentation

# Error Handling
## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication

* Error Response: Require authentication
  * Status Code: `401`
  * Headers:
    * Content-Type: `application/json`
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization

* Error Response: Require proper authorization
  * Status Code: `403`
  * Headers:
    * Content-Type: `application/json`
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## When page does not exist
If a user navigates to a non-existing page:
* Error Response: Page not Found
  * Status Code:` 404`

  (implement this on the frontend)


# Session
## Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: `GET`
  * URL: `/api/auth/session`
  * Body: none

* Successful Response
  * Status Code:` 200`
  * Headers:
    * Content-Type: `application/json`
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "phone_num": "123-456-7891"
    }
    ```

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: `false`
* Request
  * Method: `POST`
  * URL: `/api/auth/login`
  * Headers:
    * Content-Type: `application/json`

  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: `200`
  * Headers:
    * Content-Type: `application/json`
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: `401`
  * Headers:
    * Content-Type: `application/json`
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: `400`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: `false`
* Request
  * Method: `POST`
  * URL: `/api/auth/signup`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "phone_num": "452-345-8976",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: `200`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: `403`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: `400`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First Name is required",
        "last_name": "Last Name is required"
      }
    }
    ```

## Logout User

Successfully logs out a user

* Require Authentication: `false`
* Request
  * Method: `POST`
  * URL: `/api/auth/logout`
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: `200`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully logged out",
    }
    ```

# Restaurants

## GET all Restaurants

Returns all restaurants 

* Require Authentication: false
* Request
  * Method: GET
  * URL: api/restaurants
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "restaurants": [
        {
          "id": 1,
          "name": "Besame",
          "url_slug": "besame-new-orleans",
          "type": "Latin American",
          "location_id": "1",
          "rating": 4.9,
          "price_range": "$$",
          "about": "Besame serves up tapas from all of latin america",
          "phone_num": "123-456-7891",
          "website_url": "https://besame-nola.com/",
          "address_line": "",
          "city": "New Orleans",
          "state": "LA",
          "timezone": "",
          "preview_img_url": "",
        },
        {
          "id": 2,
          "name": "Toup's",
          "url_slug": "toups-new-orleans",
          "type": "Cajun",
          "location_id": "1",
          "rating": 4.9,
          "price_range": "$$$",
          "about": "Toup's bring traditional Cajun cuisine to New Orleans",
          "phone_num": "123-456-7891",
          "website_url": "https://toups.com/",
          "address_line": "",
          "city": "New Orleans",
          "state": "LA",
          "timezone": "",
          "preview_img_url": "",
        },
      ],
    }
    ```


## GET Single Restaurant by url slug

Returns details for a single restaurant specified by url_slug

* Require Authentication: false
* Request
  * Method: GET
  * URL: api/restaurants/:url_slug
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json      
        {
          "id": 1,
          "name": "Besame",
          "url_slug": "besame-new-orleans",
          "type": "Latin American",
          "location_id": "1",
          "rating": 4.9,
          "price_range": "$$",
          "about": "Besame serves up tapas from all of latin america",
          "phone_num": "123-456-7891",
          "website_url": "https://besame-nola.com/",
          "address_line": "",
          "city": "New Orleans",
          "state": "LA",
          "timezone": "",
          "preview_img_url": "",
          "images": ["/images/1234abc.png", "/images/abc7896.png"]
        },
    ```

* Error Response: Could not find restaurant with specified url slug
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Restaurant could not be found",
      "status_code": 404
    }
    ```

## GET all Restaurants by LOCATION ID

Returns all restaurants specified by location id

* Require Authentication: false
* Request
  * Method: GET
  * URL: api/restaurants?location_id=int
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "restaurants": [
        {
          "id": 1,
          "name": "Besame",
          "url_slug": "besame-new-orleans",
          "type": "Latin American",
          "location_id": "1",
          "rating": 4.9,
          "price_range": "$$",
          "about": "Besame serves up tapas from all of latin america",
          "phone_num": "123-456-7891",
          "website_url": "https://besame-nola.com/",
          "address_line": "",
          "city": "New Orleans",
          "state": "LA",
          "timezone": "",
          "preview_img_url": "",
        },
        {
          "id": 2,
          "name": "Toup's",
          "url_slug": "toups-new-orleans",
          "type": "Cajun",
          "location_id": "1",
          "rating": 4.9,
          "price_range": "$$$",
          "about": "Toup's bring traditional Cajun cuisine to New Orleans",
          "phone_num": "123-456-7891",
          "website_url": "https://toups.com/",
          "address_line": "",
          "city": "New Orleans",
          "state": "LA",
          "timezone": "",
          "preview_img_url": "",
        },
      ],
    }
    ```