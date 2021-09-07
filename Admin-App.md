# Admin: Login
This endpoint for login admin only. Use valid username and password to login.

## Flow API
![Admin Login](https://i.ibb.co/rwqDZ9g/login-admin-api.jpg)

## Endpoint
|Command|Method|Routes|Description|
|----------|----------|----------|----------|
|Admin Login|POST|`/api/v1/admin/login`|This endpoint for attempt login and get admin token if the attempt is successful.

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|Username|Yes|String|1-255|
|Password|Yes|String|8-20|

## Authorization
This endpoint didn't have any authorization.

## CUrl
````
curl --location --request POST 'http://127.0.0.1:8000/api/v1/admin/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "admin",
    "password": "admin123"
}'
````

## Request
JSON below is only an example.
````
{
	"username": "admin",
	"password": "admin123"
}
````

## Response
### Status Code 200
````
{
    "status": "Success",
    "message": "Login success.",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvYWRtaW5cL2xvZ2luIiwiaWF0IjoxNjMwOTEyNzk5LCJleHAiOjE2MzA5MTYzOTksIm5iZiI6MTYzMDkxMjc5OSwianRpIjoieHFLbjZhU0NaQTFKenF3VyIsInN1YiI6MSwicHJ2IjoiMjNiZDVjODk0OWY2MDBhZGIzOWU3MDFjNDAwODcyZGI3YTU5NzZmNyJ9.bzjlbwapr7esQoAyKuu3yh5d1y_yGvH92A7XbWVu2Iw"
}
````

### Status Code 400
````
{
    "status": "Failed",
    "message": "Login credentials are invalid."
}
````

### Status Code 500
````
{
    "status": "Failed",
    "message": "Could not create token."
}
````

# Admin: List of Users
This endpoint for admin only. When access this endpoint, you will get a list of users.

## Flow API
![List of Users](https://i.ibb.co/LSnG7cd/admin-list-users.jpg)

## Endpoint
|Command|Method|Routes|Description|
|----------|----------|----------|----------|
|List of Users|GET|`/v1/admin/users?page={page}`|This endpoint for retrieve a list of users.

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|Page|Yes|Integer|Not specified|

## Authorization
This endpoint have an authorization. You need a bearer token to access this endpoint.

## CUrl
````
curl --location --request GET 'http://127.0.0.1:8000/api/v1/admin/users?page=2' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvYWRtaW5cL2xvZ2luIiwiaWF0IjoxNjMwOTEyNzk5LCJleHAiOjE2MzA5MTYzOTksIm5iZiI6MTYzMDkxMjc5OSwianRpIjoieHFLbjZhU0NaQTFKenF3VyIsInN1YiI6MSwicHJ2IjoiMjNiZDVjODk0OWY2MDBhZGIzOWU3MDFjNDAwODcyZGI3YTU5NzZmNyJ9.bzjlbwapr7esQoAyKuu3yh5d1y_yGvH92A7XbWVu2Iw'
````

## Request
````
http://127.0.0.1:8000/api/v1/admin/users?page=2
````

## Response
### Status Code 200
````
{
    "status": "Success",
    "message": "Data successfully retrieved.",
    "customers": [
        {
            "id": 1,
            "name": "Andi"
        },
        {
            "id": 2,
            "name": "Yosi"
        }
    ]
}
````

### Status Code 400
If the data didn't exist:
````
{
    "status": "Failed",
    "message": "Data not found."
}
````
If the attribute "page" is null or 0 or not a numeric:
````
{
    "status": "Failed",
    "message": "Attribute \"page\" must be numeric and can't be null or zero."
}
````