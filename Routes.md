# Routes

## 1. Mentor Signup

### Request URL
 >  /api/mentors/signup <br/>

### Response
```
{
    "success": true,
    "newMentor": {
        "todosCreated": [],
        "_id": "5ea2e8a9c80e842dc4f93dbf",
        "name": "Ankit",
        "email": "ankit@gmail.com",
        "createdAt": "2020-04-24T13:24:57.111Z",
        "updatedAt": "2020-04-24T13:24:57.111Z",
        "__v": 0
}
```

## 2. Mentor Login

### Request URL
 >  /api/mentors/login <br/>

### Response
```
{
    "success": true,
    "token": "random_string",
    "mentor": {
        "mentorid": "5ea2c76f37fd0b20bcfc1ab9",
        "email": "mentor@mentor.com",
        "name": "mentor1"
}
```
## 3. Student Signup

### Request URL
 >  /api/students/signup <br/>

### Response
```
{
    "success": true,
    "newStudent": {
        "_id": "5ea2cb1c891de619400c60f4",
        "name": "Bhavishya",
        "email": "s1@gmail.com",
        "batch": 12,
        "createdAt": "2020-04-24T11:18:52.172Z",
        "updatedAt": "2020-04-24T11:18:52.172Z",
        "__v": 0
    }
}
```
## 4. Student Login

### Request URL
 >  /api/students/login <br/>

### Response
```
{
    "success": true,
    "token": "random_gen token",
    "student": {
        "studentid": "5ea2cb1c891de619400c60f4",
        "email": "s1@gmail.com",
        "name": "Bhavishya",
        "batch": 12
    }
}
```
## 5. Get All Todos

### Request URL
 >  /api/todos <br/>

### Response
```
{
    "success": "true",
    "todos": [
        {
            "isCompleted": false,
            "_id": "5ea2f044f97c51565cffca1d",
            "name": "todo 11",
            "createdAt": "2020-04-24T13:57:24.665Z",
            "updatedAt": "2020-04-24T13:57:24.665Z",
            "__v": 0
        },
        {
            "isCompleted": false,
            "_id": "5ea2f067f97c51565cffca1e",
            "name": "todo 21",
            "createdAt": "2020-04-24T13:57:59.862Z",
            "updatedAt": "2020-04-24T13:57:59.862Z",
            "__v": 0
        }
    ]
}
```
## 6. Create Todo

### Request URL
 >  /api/todos/addTodo <br/>

### Response
```
{
    "success": true,
    "msg": "todo created successfully"
}
```




