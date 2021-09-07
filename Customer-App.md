
## Customer - Login Customer
This endpoint is used for customer to log in. <br>
Email and password has to be exist (already registered) and valid.

### Flow API
in progress

### Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | - |

### Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/login`| This endpoint is used to get credential's token and to access other endpoints that needed credentials/authorization

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|Email|Yes|String|1-255|
|Password|Yes|String|at least 8|

### Authorization
No need for authorization.

### CUrl
````
curl --location --request POST 'localhost:8000/api/v1/user/login' \
--form 'email="{email}"' \
--form 'password="{password}"'
````

### Request 
````
{
	"email":"youremail@gmail.com",
	"password" : "yourpassword"
}
````

### Response

#### code 200
````
{
    "code": 200,
    "status": "success",
    "message": "login success",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJlbWFpbCI6ImVtYWlsXzFAZ21haWwuY29tIiwidGltZV9leHAiOiIyMDIwLTAxLTI4VDIxOjU4OjE4LjQ1NDY4NiswNzowMCJ9.5oq86lryMSxRpmjBswApGR5XIzWtyCyRg8if7XLr-z4"
    }
}
````

#### code 400
````
{
    "code": 400,
    "status": "failed",
    "message": "login failed, email and password do not match"
}
````

#### code 500
````
{
    "code": 500
    "status": "failed",
    "message": "server could not process the request and create token",
}
````