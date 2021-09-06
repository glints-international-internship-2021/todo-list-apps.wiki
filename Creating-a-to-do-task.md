
## Customer - Create Task/To-do
This endpoint is for customer to create a new to-do, using to-do task, by doing a POST request via endpoint /api/v1/todo/add using a string parameter title and the authorization token generated in the login process as the Authentication header.

### Flow API


### Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Create Task|POST|`/api/v1/todo/add`| to input a new task data as a new task in the list |

### Authorization
this endpoint uses token generated in verification process be it registration or login

### CUrl
````
curl --location --request GET 'localhost:8081/api/user/login'
````

### Request 
````
{
	"email":"email_1@gmail.com",
	"password" : "password"
}
````

### Response

#### code 201
````
{
    "response": {
        "status": "Success",
        "message": "Data berhasil disimpan"
    },
}
````

#### code 400
````
{
    "status": "failed",
    "message": "gagal melakukan input task",
    "code": 400
}
````