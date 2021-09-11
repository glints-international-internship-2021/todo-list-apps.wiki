
# Customer - Create Task/To-do
This endpoint is for customer to create a new to-do, using to-do task, by doing a POST request via endpoint /api/v1/todo/add using a string parameter title and the authorization token generated in the login process as the Authentication header.

## Flow API
![create-todo flow](https://i.ibb.co/KbmNP0D/create-todo-2.jpg)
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
curl --location --request POST 'http://127.0.0.1:8000/api/v1/todo/add?title=New To-Do Task' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvdXNlclwvbG9naW4iLCJpYXQiOjE2MzEzNjMxNjksImV4cCI6MTYzMTM5MTk2OSwibmJmIjoxNjMxMzYzMTY5LCJqdGkiOiJjeUI2Rm1TQUFqN051QnM5Iiwic3ViIjo5LCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.4cSjO2uS2AcD9p7ouXymj5C-aqxieAhRMnuw4SmFdak' \
--form 'image=@"/C:/image-path/image.jpg"'
````

## Request 
````
{
	"title" : "New To-Do Task",
	"Image" : "../image path"
}
````
## Body
````
{
	"Image" : "image=@"/C:/image-path/image.jpg"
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
![view-todo flow](https://i.ibb.co/MkpzYKy/view-todo.jpg)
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
# Customer - Edit Task/To-do
This endpoint is for customer to edit a to-do task, by doing a POST request via endpoint /api/v1/edit/delete/{id_todolist} This feature will update the updated_atattribute in tasks table. The Customer has to give the new title in title parameter

## Flow API
![edit-todo flow](https://i.ibb.co/0CZk0Yj/edit.jpg)
## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Edit Task|POST|`/api/v1/edit/delete/{id_todolist}`| to a task in the list |

## Attributes Info
|Attributes|Required|Data Type|Length|
|----------|----------|----------|----------|
|title|Yes|String|1-255|
|image|No|String|1-255|

## Authorization
this endpoint uses token generated in verification process be it registration or login

## CUrl
````
curl --location --request POST 'http://127.0.0.1:8000/api/v1/todo/edit/70?title=New To-Do Task' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC8xMjcuMC4wLjE6ODAwMFwvYXBpXC92MVwvdXNlclwvbG9naW4iLCJpYXQiOjE2MzEzNjMxNjksImV4cCI6MTYzMTM5MTk2OSwibmJmIjoxNjMxMzYzMTY5LCJqdGkiOiJjeUI2Rm1TQUFqN051QnM5Iiwic3ViIjo5LCJwcnYiOiIxNzYyMmIzZDJjZGQ4MmJhOTEzMjAzYjBiYjA5OWJkYWYwMjRkZjZkIn0.4cSjO2uS2AcD9p7ouXymj5C-aqxieAhRMnuw4SmFdak' \
--form 'image=@"/C:/image-path/image.jpg"'
````

## Request 
````
{
	"title" : "New To-Do Task",
}
````
## Body
````
{
	"Image" : "image=@"/C:/image-path/image.jpg"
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
        "message": "Data berhasil diupdate"
    },
}
````
### code 400
````
{
    "status": "failed",
    "message": "failed to upload image",
    "error": "error message"
}
````
### code 403
````
{
    "status": "failed",
    "message": "Anda tidak memiliki task tersebut",
}
````

### code 404
````
{
    "status": "failed",
    "message": "Data tidak ditemukan",
}
````

# Customer - Delete Task/To-do
This endpoint is for customer to delete a to-do task. This feature is a soft delete, only update the is_deleted and deleted_at value

## Flow API
![delete-todo flow](https://i.ibb.co/12YdtgJ/delete.jpg)
## Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Delete Task|POST|`/api/v1/todo/delete/{id_todolist}`| to delete a task |

## Authorization
this endpoint uses token generated in verification process be it registration or login

## CUrl
````
curl --location --request POST 'https://todolist-nofshanwill.herokuapp.com/api/v1/todo/delete/3' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC90b2RvbGlzdC1ub2ZzaGFud2lsbC5oZXJva3VhcHAuY29tXC9hcGlcL3YxXC91c2VyXC9sb2dpbiIsImlhdCI6MTYzMTI1NjA1NCwiZXhwIjoxNjMxMjg0ODU0LCJuYmYiOjE2MzEyNTYwNTQsImp0aSI6IkdzR2U5cGVlems3eWN5RHAiLCJzdWIiOjMsInBydiI6IjE3NjIyYjNkMmNkZDgyYmE5MTMyMDNiMGJiMDk5YmRhZjAyNGRmNmQifQ.bOMJOZv6JLPvMm2yqIIO2eDWNyE7jUiTezKKEAJMq-A'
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
        "message": "Data berhasil dihapus"
    },
}
````

### code 403
````
{
    "status": "failed",
    "message": "Anda tidak memiliki task tersebut",
}
````

### code 404
````
{
    "status": "failed",
    "message": "Data tidak ditemukan",
}
````