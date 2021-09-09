
# Customer - Create Task/To-do
This endpoint is for customer to create a new to-do, using to-do task, by doing a POST request via endpoint /api/v1/todo/add using a string parameter title and the authorization token generated in the login process as the Authentication header.

## Flow API
![create-todo flow](https://i.ibb.co/Z2jhrC3/create-todo-1.jpg)
## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Create Task|POST|`/api/v1/todo/add`| to input a new task data as a new task in the list |

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|title|Yes|String|1-255|
|image|No|String|1-255|

## Authorization
this endpoint uses token generated in verification process be it registration or login

## CUrl
````
curl --location --request POST 'http://127.0.0.1:8000/api/v1/todo/add?title=saya akan melakukan tugas hari ini' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvdXNlclwvbG9naW4iLCJpYXQiOjE2MzA5NzY0NjUsImV4cCI6MTYzMDk4MDA2NSwibmJmIjoxNjMwOTc2NDY1LCJqdGkiOiIxN3FYa21sbzNwR2E1M3NVIiwic3ViIjo0LCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.4qnDpDLW_fMfmTp27-eX3IMOzFh-1lXeLJTbCN1nQmU'
````

## Request 
````
{
	"title" : "New To-Do Task",
	"Image" : "../image path"
}
````
## Header
````
{
	"Authorization" : "Bearer generated-token123"
}
````
## Response

### code 201
````
{
    "response": {
        "status": "Success",
        "message": "Data berhasil disimpan"
    },
}
````

### code 400
````
{
    "status": "failed",
    "message": "gagal melakukan input task",
    "code": 400
}
````

# Customer - View Task/To-do
This endpoint is for customer to view their to-do tasks list. This feature includes pagination. The Customer only looks at their data and the data hasn't been deleted.



## Flow API
![create-todo flow](https://i.ibb.co/Z2jhrC3/create-todo-1.jpg)
## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|View Task|Get|`/api/v1/todo/list?page=1`| to view customers tasks list |

## Attributes Info
|Attributes|Required|Data Type|
|----------|----------|----------|
|Page|Yes|int|


## Authorization
this endpoint uses token generated in verification process be it registration or login

## CUrl
````
curl --location --request GET 'http://127.0.0.1:8000/api/v1/todo/list' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvdXNlclwvbG9naW4iLCJpYXQiOjE2MzExNzQ4OTMsImV4cCI6MTYzMTIwMzY5MywibmJmIjoxNjMxMTc0ODkzLCJqdGkiOiIzZzkyYTJwMXJvcXM4MzB3Iiwic3ViIjoyLCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.kVCt3pVrjTZmSCLcnwxUXDxQ75HpMrswOTL2my71c8Y''
````

## Request 
````
{
	"page" : "1",
}
````
## Header
````
{
	"Authorization" : "Bearer generated-token123"
}
````
## Response

### code 200
````
{
    "response": {
        "status": "Success",
        "message": "Data berhasil didapatkan"
    },
}
````

### code 404
````
{
    "status": "failed",
    "message": "Customer tidak ditemukan",
    "code": 404
}
````