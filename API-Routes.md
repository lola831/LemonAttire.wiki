
# API Documentation.

## User Authentication/Authorization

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
      "message": "Authentication required",
      "statusCode": 401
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
      "message": "Forbidden",
      "statusCode": 403
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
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
        "phoneNumber": "1234567890"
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
      "message": "Invalid credentials",
      "statusCode": 401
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
        "email": "Email is required",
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
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "phoneNumber": "1234567890",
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
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "phoneNumber": "1234567890"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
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
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "phoneNumber": "Phone number is required"
      }
    }
    ```
### Log Out a User

Logs out the current user.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/auth/logout
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "User logged out"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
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
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "phoneNumber": "Phone number is required"
      }
    }
    ```
## Favorites

### Get User's Favorites

Get and returns all of the current user's favorite items.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/favorites/current
  * Headers:
    * Content-Type: application/json
  * Body: None
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "favorites": [
      {
	      "id": 2,
	      "image": "url"
	      "product_id": 85,
	      "product_type_id": 23,
	      "user_id": 1
      ]
    }
    ```
* Error Response: An existing user with the provided “User ID” was not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body: 
```json
 {
  “Message”: “User could not be found”,
  “statusCode”: 404
 }
```

### Remove from Favorites
Removes an item from the user’s list of favorite restaurants
* Require Authentication: True
* Request
  * Method: DELETE
  * URL: /api/favorites/favorite_id
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
```json
{
  “Message”: “Your favorite has been deleted”,
  “statusCode”: 200
}
```
* Error Response: favorite id not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body: 
```json
{
  “Error”: "favorite not found”
}
```


## Order Item Routes

### Get All Order Items for an Order

Retrieves all order items for a specific order.

-   **Endpoint:** `/orders/<int:order_id>/order_items/`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order to retrieve order items for
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
            `{
              "order_items": [
                {
                  "id": 1,
                  "order_id": 123,
                  "product_id": 456,
                  "product_type_id": 789,
                  "price": 20.0,
                  "quantity": 2,
                  "total_price": 40.0,
                  "color": "Red",
                  "size": "M",
                  "image": "image_url.jpg",
                  "name": "Product Name"
                }
              ]
            }` 
            

### Add an Item to an Order

Adds a new item to the specified order.

-   **Endpoint:** `/orders/<int:order_id>/order_items/`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order to add an item to
-   **Request:**
    -   **Body:**
        

        
        `{
          "product_id": 456,
          "product_type_id": 789,
          "price": 20.0,
          "quantity": 2,
          "total_price": 40.0,
          "color": "Red",
          "size": "M",
          "image": "image_url.jpg",
          "name": "Product Name"
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
  
            
            `{
              "id": 3,
              "order_id": 123,
              "product_id": 456,
              "product_type_id": 789,
              "price": 20.0,
              "quantity": 2,
              "total_price": 40.0,
              "color": "Red",
              "size": "M",
              "image": "image_url.jpg",
              "name": "Product Name"
            }` 
            

### Edit an Order Item

Edits an existing order item.

-   **Endpoint:** `/orders/<int:order_id>/order_items/<int:order_item_id>`
-   **Method:** `PUT`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order
    -   `order_item_id` (int) - ID of the order item to edit
-   **Request:**
    -   **Body:**
        
        
        `{
          "quantity": 3,
          "total_price": 60.0
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
            
            `{
              "id": 1,
              "order_id": 123,
              "product_id": 456,
              "product_type_id": 789,
              "price": 20.0,
              "quantity": 3,
              "total_price": 60.0,
              "color": "Red",
              "size": "M",
              "image": "image_url.jpg",
              "name": "Product Name"
            }` 
            

### Delete an Order Item

Deletes an existing order item.

-   **Endpoint:** `/orders/<int:order_id>/order_items/<int:order_item_id>`
-   **Method:** `DELETE`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order
    -   `order_item_id` (int) - ID of the order item to delete
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
    
            
            `{
              "message": "Your item has been removed from your order."
            }`

## Order Routes

### Get All Orders

Retrieves all orders.

-   **Endpoint:** `/orders/`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "orders": [
                {
                  "id": 1,
                  "status": "pending",
                  "user_id": 123,
                  "created_at": "2023-09-20 15:30:00",
                  "updated_at": "2023-09-20 15:30:00"
                },
                {
                  "id": 2,
                  "status": "paid",
                  "user_id": 456,
                  "created_at": "2023-09-21 10:45:00",
                  "updated_at": "2023-09-21 10:45:00"
                }
              ]
            }` 
            

### Get User's Current Order

Retrieves the current order for the authenticated user.

-   **Endpoint:** `/orders/current/pending`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 1,
              "status": "pending",
              "user_id": 123,
              "created_at": "2023-09-20 15:30:00",
              "updated_at": "2023-09-20 15:30:00"
            }` 
            

### Get All User's Orders

Retrieves all orders for the authenticated user.

-   **Endpoint:** `/orders/current`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
           
            
            `{
              "user_orders": [
                {
                  "id": 1,
                  "status": "pending",
                  "user_id": 123,
                  "created_at": "2023-09-20 15:30:00",
                  "updated_at": "2023-09-20 15:30:00"
                },
                {
                  "id": 2,
                  "status": "paid",
                  "user_id": 123,
                  "created_at": "2023-09-21 10:45:00",
                  "updated_at": "2023-09-21 10:45:00"
                }
              ]
            }` 
            

### Create New Order

Creates a new order.

-   **Endpoint:** `/orders/`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Request:**
    -   **Body:**
        
     
        
        `{
          "status": "pending"
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 3,
              "status": "pending",
              "user_id": 123,
              "created_at": "2023-09-22 09:15:00",
              "updated_at": "2023-09-22 09:15:00"
            }` 
            

### Place Order

Updates the status of an order to "paid," indicating the order has been placed.

-   **Endpoint:** `/orders/<int:order_id>/shipping`
-   **Method:** `PUT`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order to be placed
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 1,
              "status": "paid",
              "user_id": 123,
              "created_at": "2023-09-20 15:30:00",
              "updated_at": "2023-09-22 10:00:00"
            }` 
            

### Edit an Order

Edits an existing order by adding, deleting, or modifying the total price.

-   **Endpoint:** `/orders/<int:order_id>`
-   **Method:** `PUT`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order to edit
-   **Request:**
    -   **Body:**
        

        
        `{
          "add": 10.0
        }` 
        
    -   or
        

        
        `{
          "delete": 5.0
        }` 
        
    -   or
      
        
        `{
          "minus": 3.0
        }` 
        
    -   or
        
  
        
        `{
          "total_price": 50.0
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 1,
              "status": "pending",
              "user_id": 123,
              "created_at": "2023-09-20 15:30:00",
              "updated_at": "2023-09-22 10:30:00"
            }` 
            

### Delete an Order

Deletes an existing order.

-   **Endpoint:** `/orders/<int:order_id>`
-   **Method:** `DELETE`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `order_id` (int) - ID of the order to delete
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
  
            
            `{
              "message": "Your order has been cancelled."
            }`

## Product Routes

### Get All Products of a Product Type

Retrieves all products of a specific product type.

-   **Endpoint:** `/product_types/<int:product_type_id>/products/`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Parameters:**
    -   `product_type_id` (int) - ID of the product type
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "products": [
                {
                  "id": 1,
                  "name": "Product 1",
                  "description": "Description of Product 1",
                  "price": 20.0,
                  "product_type_id": 1,
                  "created_at": "2023-09-20 15:30:00",
                  "updated_at": "2023-09-20 15:30:00"
                },
                {
                  "id": 2,
                  "name": "Product 2",
                  "description": "Description of Product 2",
                  "price": 30.0,
                  "product_type_id": 1,
                  "created_at": "2023-09-21 10:45:00",
                  "updated_at": "2023-09-21 10:45:00"
                }
              ]
            }` 
            

### Create a Review for a Product

Creates a new review for a product.

-   **Endpoint:** `/product_types/<int:product_type_id>/products/<int:product_id>/reviews`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `product_type_id` (int) - ID of the product type
    -   `product_id` (int) - ID of the product
-   **Request:**
    -   **Body:**
        
        
        `{
          "description": "This product is great!",
          "rating": 5
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
         
            
            `{
              "id": 1,
              "user_id": 123,
              "product_id": 1,
              "description": "This product is great!",
              "rating": 5,
              "created_at": "2023-09-22 09:15:00",
              "updated_at": "2023-09-22 09:15:00"
            }` 
            

### Get All Favorites for a Product

Retrieves all favorites for a specific product.

-   **Endpoint:** `/product_types/<int:product_type_id>/products/<int:product_id>/favorites`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Parameters:**
    -   `product_type_id` (int) - ID of the product type
    -   `product_id` (int) - ID of the product
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
        
            
            `{
              "favorites": [
                {
                  "id": 1,
                  "user_id": 123,
                  "product_id": 1,
                  "product_type_id": 1,
                  "image": "path/to/image1",
                  "created_at": "2023-09-22 09:15:00",
                  "updated_at": "2023-09-22 09:15:00"
                },
                {
                  "id": 2,
                  "user_id": 456,
                  "product_id": 1,
                  "product_type_id": 1,
                  "image": "path/to/image2",
                  "created_at": "2023-09-23 14:30:00",
                  "updated_at": "2023-09-23 14:30:00"
                }
              ]
            }` 
            

### Create a Favorite for a Product

Creates a new favorite for a product.

-   **Endpoint:** `/product_types/<int:product_type_id>/products/<int:product_id>/favorites`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `product_type_id` (int) - ID of the product type
    -   `product_id` (int) - ID of the product
-   **Request:**
    -   **Body:**
        

        
        `{
          "image": "path/to/image"
        }` 
        
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
          
            
            `{
              "id": 3,
              "user_id": 789,
              "product_id": 1,
              "product_type_id": 1,
              "image": "path/to/image",
              "created_at": "2023-09-24 11:00:00",
              "updated_at": "2023-09-24 11:00:00"
            }`
## Product Type Routes

### Get All Product Types

Retrieves all product types. Optionally, results can be filtered by category.

-   **Endpoint:** `/product_types/`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Parameters:**
    -   `category` (string) - Optional category filter
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
      
            
            `{
              "products": [
                {
                  "id": 1,
                  "name": "Product Type 1",
                  "category": "Category A"
                },
                {
                  "id": 2,
                  "name": "Product Type 2",
                  "category": "Category B"
                }
              ]
            }` 
            

### Get Product Type by ID

Retrieves a specific product type by its ID.

-   **Endpoint:** `/product_types/<int:product_type_id>`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Parameters:**
    -   `product_type_id` (int) - ID of the product type
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
   
            
            `{
              "productType": {
                "id": 1,
                "name": "Product Type 1",
                "category": "Category A"
              }
            }` 
            

## Style Item Routes

### Get All Items in a Style

Retrieves all style items in a specific style.

-   **Endpoint:** `/styles/<int:style_id>/style_items/`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Parameters:**
    -   `style_id` (int) - ID of the style
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
            
            `{
              "style_items": [
                {
                  "id": 1,
                  "style_id": 1,
                  "product_type_id": 1
                },
                {
                  "id": 2,
                  "style_id": 1,
                  "product_type_id": 2
                }
              ]
            }` 
            

### Add Item to Style

Adds a new item to a style.

-   **Endpoint:** `/styles/<int:style_id>/style_items/`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `style_id` (int) - ID of the style
    -   `product_type_id` (int) - ID of the product type to be added
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 3,
              "style_id": 1,
              "product_type_id": 3
            }` 
            
    -   Error (Item already exists in style):
        -   **Status Code:** 403 Forbidden
        -   **Body:**
            
       
            
            `{
              "error": "This item is already saved in your style"
            }` 
            

### Delete a Style Item

Removes an item from a style.

-   **Endpoint:** `/styles/<int:style_id>/style_items/<int:style_item_id>`
-   **Method:** `DELETE`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `style_id` (int) - ID of the style
    -   `style_item_id` (int) - ID of the style item to be deleted
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "message": "Item has been removed from your style."
            }` 
            
    -   Error (Style not found or Style item not found):
        -   **Status Code:** 404 Not Found
        -   **Body:**
            
         
            
            `{
              "error": "Style not found"
            }` 
            
            or
            
       
            
            `{
              "error": "Style item not found"
            }`

## Style Routes

### Get All Styles

Retrieves all styles.

-   **Endpoint:** `/styles/`
-   **Method:** `GET`
-   **Authentication Required:** No
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "styles": [
                {
                  "id": 1,
                  "title": "Style 1",
                  "user_id": 1,
                  "created_at": "2023-09-20T12:34:56.789Z",
                  "updated_at": "2023-09-21T10:12:34.567Z"
                },
                {
                  "id": 2,
                  "title": "Style 2",
                  "user_id": 2,
                  "created_at": "2023-09-21T08:45:12.345Z",
                  "updated_at": "2023-09-21T09:23:45.678Z"
                }
              ]
            }` 
            

### Get All User's Styles

Retrieves all styles belonging to the authenticated user.

-   **Endpoint:** `/styles/current`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
    
            
            `{
              "user_styles": [
                {
                  "id": 1,
                  "title": "Style 1",
                  "user_id": 1,
                  "created_at": "2023-09-20T12:34:56.789Z",
                  "updated_at": "2023-09-21T10:12:34.567Z"
                },
                {
                  "id": 3,
                  "title": "Style 3",
                  "user_id": 1,
                  "created_at": "2023-09-22T15:45:30.123Z",
                  "updated_at": "2023-09-22T16:09:14.567Z"
                }
              ]
            }` 
            

### Get Style by Style ID

Retrieves a specific style by its ID.

-   **Endpoint:** `/styles/current/<int:style_id>`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `style_id` (int) - ID of the style
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 1,
              "title": "Style 1",
              "user_id": 1,
              "created_at": "2023-09-20T12:34:56.789Z",
              "updated_at": "2023-09-21T10:12:34.567Z"
            }` 
            
    -   Error (Style not found or unauthorized):
        -   **Status Code:** 404 Not Found or 400 Bad Request
        -   **Body:**
            

            
            `{
              "error": "Style not found"
            }` 
            

### Create New Style

Creates a new style.

-   **Endpoint:** `/styles/`
-   **Method:** `POST`
-   **Authentication Required:** Yes
-   **Request Body:**
    
 
    
    `{
      "title": "New Style Title"
    }` 
    
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
    
            
            `{
              "id": 4,
              "title": "New Style Title",
              "user_id": 1,
              "created_at": "2023-09-23T09:12:34.567Z",
              "updated_at": "2023-09-23T09:12:34.567Z"
            }` 
            
    -   Error (Validation errors):
        -   **Status Code:** 401 Unauthorized
        -   **Body:**
            

            
            `{
              "errors": [
                {"title": "Title is required"}
              ]
            }` 
            

### Edit a Style

Edits a style.

-   **Endpoint:** `/styles/<int:style_id>`
-   **Method:** `PUT`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `style_id` (int) - ID of the style
-   **Request Body:**

    
    `{
      "title": "Updated Style Title"
    }` 
    
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
        
            
            `{
              "id": 1,
              "title": "Updated Style Title",
              "user_id": 1,
              "created_at": "2023-09-20T12:34:56.789Z",
              "updated_at": "2023-09-23T10:23:45.678Z"
            }` 
            
    -   Error (Style not found or unauthorized):
        -   **Status Code:** 404 Not Found or 400 Bad Request
        -   **Body:**
            
       
            
            `{
              "error": "Style not found"
            }` 
            

### Delete a Style

Deletes a style.

-   **Endpoint:** `/styles/<int:style_id>`
-   **Method:** `DELETE`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `style_id` (int) - ID of the style
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            
            
            `{
              "message": "Your style has been deleted."
            }` 
            
    -   Error (Style not found or unauthorized):
        -   **Status Code:** 404 Not Found or 400 Bad Request
        -   **Body:**
            
 
            
            `{
              "error": "Style not found"
            }`

## User Routes

### Get All Users

Retrieves all users.

-   **Endpoint:** `/users/`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "users": [
                {
                  "id": 1,
                  "email": "user1@example.com",
                  "first_name": "John",
                  "last_name": "Doe"
                },
                {
                  "id": 2,
                  "email": "user2@example.com",
                  "first_name": "Jane",
                  "last_name": "Smith"
                }
              ]
            }` 
            

### Get User by ID

Retrieves a specific user by their ID.

-   **Endpoint:** `/users/<int:id>`
-   **Method:** `GET`
-   **Authentication Required:** Yes
-   **Parameters:**
    -   `id` (int) - ID of the user
-   **Response:**
    -   Success:
        -   **Status Code:** 200 OK
        -   **Body:**
            

            
            `{
              "id": 1,
              "email": "user1@example.com",
              "first_name": "John",
              "last_name": "Doe"
            }` 
            
    -   Error (User not found or unauthorized):
        -   **Status Code:** 404 Not Found or 400 Bad Request
        -   **Body:**
     
            
            `{
              "error": "User not found"
            }`