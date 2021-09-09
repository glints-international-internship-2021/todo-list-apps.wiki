
# Customer - Register
This endpoint is used for customer to **register for new credentials**. <br>
Email should be **unique**, which means it is **not registered** yet in the system.

## Flow API
![Customer Register](https://i.imgur.com/8T8ar1U.png)

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Register|POST|`/api/v1/user/register`| This endpoint is used to create for new accounts/credentials in order to access authorized endpoints

## Attributes Info
|Attributes|Required|Data Type|Length|Constraints
|----------|----------|----------|----------|----------|
|Email|Yes|String|1-255|Unique, not recorded yet in the database|
|Password|Yes|String|at least 8|Should contain both letters and numbers|

## Authorization
No need for authorization.

## CUrl
````
curl --location --request POST 'localhost:8000/api/v1/user/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Customer",
    "email": "customer@gmail.com",
    "password": "pass1234",
    "password_confirmation": "pass1234"
}'
````

## Request 
````
{
    "name": "Customer",
    "email": "customer@gmail.com",
    "password": "pass1234",
    "password_confirmation": "pass1234"
}
````

## Response

### code 201 - Registration Success
````
{
    "code": 201,
    "status": "success",
    "message": "registration process completed",
    "user": {
        "name": "Sam",
        "email": "youremail@gmail.com",
        "updated_at": "2021-09-07T08:03:00.000000Z",
        "created_at": "2021-09-07T08:03:00.000000Z",
        "id": 1
    },
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC92MVwvdXNlclwvcmVnaXN0ZXIiLCJpYXQiOjE2MzEwMDE3ODAsImV4cCI6MTYzMTAwNTM4MCwibmJmIjoxNjMxMDAxNzgwLCJqdGkiOiJlaGpPcmZ0dXY2RGx0cjQ3Iiwic3ViIjo2LCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.FTHWp1LvsShOmYDmE3qSXo9hb4TtIuziylX87Zqiiag"
}
````

### code 400 - Email/Password Validation Error
````
{
    "code": 400,
    "status": "failed",
    "message": "failed to validate the email or password",
    "error": {
        "email": [
            "The email has already been taken."
        ]
    }
}
````

# Customer - Login
This endpoint is used for customer to log in. <br>
Email and password has to be exist (already registered) and valid.

## Flow API
![Customer  Login](https://i.imgur.com/rHlAL3P.png)

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/login`| This endpoint is used to get credential's token and to access other endpoints that needed credentials/authorization

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|Email|Yes|String|1-255|
|Password|Yes|String|at least 8|

## Authorization
No need for authorization.

## CUrl
````
curl --location --request POST 'localhost:8000/api/v1/user/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "customer@gmail.com",
    "password": "pass1234"
}'
````

## Request 
````
{
	"email":"youremail@gmail.com",
	"password" : "yourpassword"
}
````

## Response

### code 200 - Login Success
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

### code 400 - Email and Password do not Match
````
{
    "code": 400,
    "status": "failed",
    "message": "login failed, email and password do not match"
}
````

### code 500 - Unexpected Error
````
{
    "code": 500
    "status": "failed",
    "message": "server could not process the request and create token",
}
````

# Customer - Forgot Password
This endpoint is used for customer to request forgot password. <br>
Email has to be exist (already registered) and valid.

## Flow API
-

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/forgot-password`| This endpoint is used to request for forgot password

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|Email|Yes|String|1-255|

## Authorization
No need for authorization.

## CUrl
````
curl --location --request POST 'localhost:8000/api/v1/user/forgot-password' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "will@gmail.com"
}'
````

## Request 
````
{
    "email": "will@gmail.com"
}
````

## Response

### code 200 - Reset Password Link Sent
````
{
    "code": 200,
    "status": "success",
    "message": "We have sent the reset password link to your email"
}
````

### code 404 - Email does not Exist
````
{
    "code": 404,
    "status": "failed",
    "message": "Email does not exist in our database"
}
````

# Customer - Forgot Password Verification
This endpoint is used for customer to verify their forgot password request (using a link with a token on an email). <br>
Token has to be included in the URL.

## Flow API
-

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/verification?token={token}`| This endpoint is used to verify customer's forgot password request using a link with a token as a parameter

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|token|No|String|1-255|

## Authorization
Token as a parameter in endpoint.

## CUrl
````
curl --location --request POST 'http://localhost:8000/api/v1/user/verification?token=Y3VzdG9tZXJAZ21haWwuY29tMVRFUXRTR0VZaFlLNEoxcEtZc2htMGs2QjFaM1IxQ0s2OVUxRHdLSmJUUTNIcUhaTktManhqT084OEtVVDlPdjEyM2dHWFNDeVR3bGZLeGFFWlJWcDBydzJ0SlVRRFVpNVllNEZQczBma2Y5OU01ekVFRlFHclEwQ0FBU1kyUzRB'
````

## Request 
````
-
````

## Response

### code 200 - Verification Success
````
{
    "code": 200,
    "status": "success",
    "message": "verification success"
}
````

### code 401 - Token Expired
````
{
    "code": 401,
    "status": "failed",
    "message": "verification failed, token is already expired or used."
}
````

### code 404 - Invalid Token
````
{
    "code": 404
    "status": "failed",
    "message": "verification failed, invalid token.",
}
````

# Customer - Reset Password
This endpoint is used for the customer to reset their password (after forgot password request has been verified). <br>
This endpoint will need old_password, new_password, and new_password_confirmation as keys in json data.

## Flow API
-

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/reset-password?token={token}`| This endpoint is used to reset customer's password after the request (forgot password) has been verified using a link with a token as a paremeter.

## Attributes Info
|Attributes|Required|Data Type|Length|Constraints
|----------|----------|----------|----------|----------|
|old_password|Yes|String|at least 8|-|
|new_password|Yes|String|at least 8|Should contain both alphabet letters and numbers|
|new_password_confirmation|Yes|String|at least 8|Should contain both alphabet letters and numbers|
|token|No|String|1-255|-|

## Authorization
Token as a parameter in endpoint.

## CUrl
````
curl --location --request POST 'http://localhost:8000/api/v1/user/reset-password?token=d2lsbEBnbWFpbC5jb20yQlJwaXh0MVZnVzFqV1owcUZ6eHplcWhGRkhYb0d1VmdRN1VzczBNTnFIeDR5VnZDTjl0WTlsSXZRc0ZDaktXM09lYldldUlpSnQyOUNwMzZqYlpUblVJUjJnTTRNS2xrQ0Z4MFJidDhTbmM3RVRTeHp2VTdPOFJRODRaOU5hUUk=' \
--header 'Content-Type: application/json' \
--data-raw '{
    "old_password": "pass1234",
    "new_password": "pass12342",
    "new_password_confirmation": "pass12342"
}'
````

## Request 
````
{
    "old_password": "pass1234",
    "new_password": "pass12342",
    "new_password_confirmation": "pass12342"
}
````

## Response

### code 200 - Password Reset Success
````
{
    "code": 200,
    "status": "success",
    "message": "password has been reset"
}
````

### code 400 - Password Validation Error
````
{
    "code": 400,
    "status": "failed",
    "message": "failed to validate new password",
    "error": {
        "new_password": [
            "The new password confirmation does not match."
        ]
    }
}
````

### code 401 - Token Already Expired
````
{
    "code": 401,
    "status": "failed",
    "message": "reset password failed, token is already expired."
}
````

### code 401 - Token Already Used
````
{
    "code": 401,
    "status": "failed",
    "message": "reset password failed, token is already used."
}
````

### code 401 - Old Password Invalid
````
{
    "code": 401,
    "status": "failed",
    "message": "old password does not match with our database"
}
````

### code 404 - Invalid Token
````
{
    "code": 404
    "status": "failed",
    "message": "reset password failed, invalid token.",
}
````

# Customer - Sign Out
This endpoint is used for customer to sign out. <br>
This endpoint will need token from Authorization Header (Bearer) in order to invalidate customer's token.

## Flow API
-

## Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8000 |
| Staging | - |
| Production | https://todolist-nofshanwill.herokuapp.com/ |

## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Customer Login|POST|`/api/v1/user/sign-out`| This endpoint is used to sign out by invalidating token (Bearer) in Authorization header

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|token|No|String|1-255|

## Authorization
Using Bearer token.

## CUrl
````
curl --location --request POST 'localhost:8000/api/v1/user/sign-out' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC92MVwvdXNlclwvbG9naW4iLCJpYXQiOjE2MzExODc0MDcsImV4cCI6MTYzMTIxNjIwNywibmJmIjoxNjMxMTg3NDA3LCJqdGkiOiJGSlVqNTEzZEJXUWZOSjZEIiwic3ViIjoyLCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.3A4ze4bzpR6tUSkhcPwBVRtbI2e4X_KSd92IlzLSQiY'
````

## Request 
````
-
````

## Response

### code 200 - Sign Out Success
````
{
    "code": 200,
    "status": "success",
    "message": "you have successfully signed out"
}
````

### code 400 - Token Missing (in Authorization Header)
````
{
    "status": "Authorization Token not Found",
}
````

### code 401 - Token Expired
````
{
    "status": "Token is Expired",
}
````

### code 404 - Invalid Token
````
{
    "status": "Token is Invalid",
}
````
