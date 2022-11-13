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

## Get all Restaurants by LOCATION ID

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
## Create a demo restaurant

Creates and returns a new instance of a restaurant (simple form) 

* Require Authentication: true
* Require Authorization: false

* Request
  * Method: POST
  * URL: /api/restaurants
  * Body:
    ```json
    {
      "id": 1,
      "name": "Besame",
      "type": "Latin American",
      "price_range": "$$",
      "about": "Besame serves up tapas from all of latin america",
      "phone_num": "123-456-7891",
      "website_url": "https://besame-nola.com/",
      "address_line": "",
      "city": "New Orleans",
      "state": "LA",
      "timezone": "",
      "preview_img_url": "",
    }

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "Besame",
      "url_slug": "besame-new-orleans",
      "type": "Latin American",
      "price_range": "$$",
      "about": "Besame serves up tapas from all of Latin America",
      "phone_num": "123-456-7891",
      "website_url": "https://besame-nola.com/",
      "address_line": "",
      "city": "New Orleans",
      "state": "LA",
      "timezone": "",
      "preview_image_url": "image.jpg"
    }
  ```
* Error Response: Body Validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "name": "Name is required",
        "type":"Choose a type",
        "city": "Choose a city",
      }
    }



## Delete a Demo Restaurant  
Deletes demo restaurant from database

* Require Authorization: false
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json      
        {
          "message": "Successfully removed restaurant",
          "status_code": 200
        }
       ```
* Error Response: Restaurant does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Restaurant could not be found",
      "status_code": 404,
    }
  ```

# Reservations

## Get User's Reservations

Returns all reservations created by User

* Require Authentication: true
* Require Authorization: true

* Request
  * Method: GET
  * URL: api/reservations/user
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reservations": [
        {
          "id": 1,
          "restaurant_id": 1,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-13",
          "guest_count": "3",
        },
        {
          "id": 2,
          "restaurant_id": 2,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-20",
          "guest_count": "2",
        },
      ],
    }
    ```

## Post a Reservation

Creates and returns a new reservation

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/reservations
  * Body:
  
    ```json      
        {
          "restaurant_id": 1,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-13",
          "guest_count": "3",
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
          "restaurant_id": 1,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-13",
          "guest_count": "3",
        }
       ```

* Error Response: Body Validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  
  * Body:
    ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "guest_count": "There must be at least 1 guest",
        "day": "Date must be in the future",
        "timeslot":  "Time must be in the future"
      }
    }
    ```

## Edit a Reservation
Edit's a reservation and returns edited reservation

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: PUT
  * URL: api/reservations/:reservationId
  * Body:
  
    ```json      
        {
          "restaurant_id": 1,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-13",
          "guest_count": "3",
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
          "restaurant_id": 1,
          "user_id": 2,
          "timeslot": "14:30:00",
          "day": "2022-11-13",
          "guest_count": "3",
        }
       ```

* Error Response: Body Validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  
  * Body:
    ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "guest_count": "There must be at least 1 guest",
        "day": "Date must be in the future",
        "timeslot":  "Time must be in the future"
      }
    }
    ```

## Delete a Reservation
Deletes a reservation by id

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/reservations/:reservationId
  * Body:  none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json      
        {
          "message": "Successfully deleted reservation",
          "status_code": 200
        }
       ```
* Error Response: Reservation id does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Reservation id does not exist",
      "status_code": 404,
    }
    ```
# Reviews + Ratings

## Get User's Reviews and Ratings

Returns User's Reviews + Ratings

* Require Authentication: true
* Require Authorization: true

* Request
  * Method: GET
  * URL: api/reviews/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reviews": [
        {
          "id": 1,
          "user_id": 2,
          "restaurant": {
            "id": 1,
            "name": "Besame",
            "url_slug": "",
            "type": "Latin American",
          },
          "star_rating": 5,
          "review": "Had a wonderful time!",
        },
        {
          "id": 2,
          "user_id": 2,
           "restaurant": {
            "id": 1,
            "name": "Le Chat Noir",
            "url_slug": "",
            "type": "New American",
          },
          "star_rating": 5,
          "review": "Food was yummy!",
        },
      ],
    }
    ```


## Get Restaurant's Reviews and Ratings

Returns Reviews + Ratings of a Restaurant by id

* Require Authentication: true
* Require Authorization: false

* Request
  * Method: GET
  * URL: api/reviews/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reviews": [
        {
          "id": 1,
          "user": {
            "id": 1,
            "first_name": "Jane",
            "last_name": "Smith",
          },
          "restaurant_id":  1,
          "star_rating": 5,
          "review": "Had a wonderful time!",
        },
        {
          "id": 1,
          "user": {
            "id": 2,
            "first_name": "John",
            "last_name": "Demo",
          },
          "restaurant_id":  1,
          "star_rating": 5,
          "review": "Had a wonderful time!",
        },
      ],
    }
    ```

## Post a new Review and Rating

Creates and returns a new review and rating

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: `POST`
  * URL: `api/reviews`
  * Headers: application/json

  * Body:
    ```json      
        {
          "restaurant_id": 1,
          "star_rating": 4,
          "review": "Delightful!",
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
          "restaurant_id": 1,
          "user_id": 2,
          "star_rating": 4,
          "review": "Delightful!",
        }
       ```

* Error Response: Body Validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "restaurant_id": "Restaurant does not exist",
        "star_rating": "A star rating is required",
        "review":  "Review text is required"
      }
    }
   ```

## Edit a Review and Rating
Edit's an R and R and returns edited R and R

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: PUT
  * URL: api/reviews/:reviewId
  * Body:
  
    ```json      
        {
          "restaurant_id": 1,
          "star_rating": 4,
          "review": "Delightful!",
        }
       ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json      
        {
          "id": 1,
          "restaurant_id": 1,
          "user_id": 2,
          "star_rating": 5,
          "review": "Food and service were delightful!",
        }
       ```

## Delete a Review and Rating
Deletes an R and R by id

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json      
        {
          "message": "Successfully deleted review",
          "status_code": 200
        }
       ```
* Error Response: Review does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Review could not be found",
      "status_code": 404,
    }
    ```

# Favorites

## Get User's Favorite Restaurants

Returns a list of User's favorite restaurants 

* Require Authentication: true
* Require Authorization: true

* Request
  * Method: GET
  * URL: /api/favorites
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
          "url_slug": "",
          "type": "Latin American",
          "rating": 4.5,
          "price_range": "$$",
          "preview_image_url": "image.jpg"
        },
        {
          "id": 2,
          "name": "Cure",
          "url_slug": "",
          "type": "Craft Cocktails",
          "rating": 4.5,
          "price_range": "$$$",
          "preview_image_url": "image.jpg"
        },
      ],
    }
  ```


## Favorite a Restaurant 

User can favorite a restaurant and it will be added to their favorite list

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/favorites/:userId
  * Headers: application/json

  * Body:
  
    ```json      
        {
          "restaurant_id": 1,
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
          "restaurant_id": 1,
          "user_id": 2,
        }
      ```


## Remove (DELETE/PUT) restaurant from Favorites 
Removes a restaurant from a User's favorite list

* Require Authorization: true
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/favorites/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json      
        {
          "message": "Successfully removed restaurant",
          "status_code": 200
        }
       ```
* Error Response: Restaurant does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  
  * Body:
  ```json
    {
      "message": "Restaurant could not be found",
      "status_code": 404,
    }
  ```