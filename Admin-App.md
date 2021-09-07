# Admin Login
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