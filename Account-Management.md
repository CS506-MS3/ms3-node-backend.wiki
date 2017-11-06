# Account Sign-up / Activate / Request Activation Link / Deactivate
## Sign-up

### URL
```/api/users```

### URL Params
```None```

### Method
```POST```

### Header
```None```

### Request Body

| Key                | Type     | Required | Description               | 
| ------------------ | -------- | -------- | ------------------------- |
| ```email```        | String   | Yes      | Account Email             |
| ```password```     | String   | Yes      | Account Password          |
| ```marketing```    | Boolean  | Yes      | Receive Marketing Emails? |
| ```phone```        | Integer  | No       | User Phone Number         |

###### Example
```
{
    "email": "foobar@wisc.edu",
    "password": "foobar",
    "notification": {
        "marketing": true
    },
    "phone": 123456
}
```

### Response On Success
###### Code
```201 Created```

###### Content Example
```
{
    "message": "Created"
}
```
### Response On Error
###### Code
```400 Bad Request```

###### Content Example
```
{
    "message": "Malformed Request"
}
```

###### Code
```409 Conflict```

###### Content Example
```
{
    "message": "Account Already Exists"
}
```

###### Code
```500 Internal Server Error```

###### Content Example
```
{
    "message": "Internal Server Error"
}
```

## Activate

### URL
```/api/activate?token=${token}```

### URL Params
```None```

### Method
```GET```

### Header
```None```

### Request Body
```None```

### Response On Success
###### Code
```200 OK```

###### Content Example
```
{
    "token": "foo123bar.foobar123.123foobar",
    "user": {
         "email": "foobar@wisc.edu",
         "id": "123456789",
         "wishlist": [
              {
                   "id": "123",
                   "start_date": "2013-05-14T00:01:00.234Z",
                   "city": "Madison",
                   "duration": "6 month",
                   "price": "1234.5",
                   "title": "Sample Title",
                   "photo_link": "http://link-to-photo"
              },
              {
                   "id": "124",
                   "start_date": "2013-05-14T00:01:00.234Z",
                   "city": "Madison",
                   "duration": "1 year",
                   "price": "1234.5",
                   "title": "Sample Title 2",
                   "photo_link": "http://link-to-photo"
              }   
         ]
    }
}
```

### Response On Error
###### Code
```401 Unauthorized```

###### Content Example
```
{
    "message": "Invalid Auth Token"
}
```

###### Code
```409 Conflict```

###### Content Example
```
{
    "message": "Account Already Active"
}
```

###### Code
```500 Internal Server Error```

###### Content Example
```
{
    "message": "Internal Server Error"
}
```

## Request Activation Link

### URL
```/api/reactivate```

### URL Params
```None```

### Method
```POST```

### Header
```None```

### Request Body

| Key                | Type     | Required | Description               | 
| ------------------ | -------- | -------- | ------------------------- |
| ```email```        | String   | Yes      | Account Email             |

###### Example
```
{
    "email": "foobar@wisc.edu"
}
```

### Response On Success
###### Code
```200 OK```

###### Content Example
```
{
    "message": "Activation Email Sent"
}
```

### Response On Error
###### Code
```400 Bad Request```

###### Content Example
```
{
    "message": "Malformed Request"
}
```

###### Code
```404 Not Found```

###### Content Example
```
{
    "message": "User Resource Does Not Exist"
}
```

###### Code
```409 Conflict```

###### Content Example
```
{
    "message": "Account Already Active"
}
```

###### Code
```500 Internal Server Error```

###### Content Example
```
{
    "message": "Internal Server Error"
}
```

## Deactivate

### URL
```/api/users/${id}/deactivate```

### URL Params
| Param      | Description         | 
| ---------- | ------------------- |
| ```id```   | User Entity id      |

### Method
```PUT```

### Header

| Key            | Required | Description         | 
| -------------- | -------- | ------------------- |
| ```token```    | Yes      | Authorization Token |

### Request Body

| Key            | Type     | Required | Description      | 
| -------------- | -------- | -------- | ---------------- |
| ```password``` | String   | Yes      | Account Password |

###### Example
```
{
    "password": "foobar"
}
```

### Response On Success
###### Code
```200 OK```

###### Content Example
```
{
    "active": false
}
```
### Response On Error
###### Code
```400 Bad Request```

###### Content Example
```
{
    "message": "Malformed Request"
}
```

###### Code
```401 Unauthorized```

###### Content Example
```
{
    "message": "Invalid Auth Token"
}
```
```
{
    "message": "Invalid Email/Password Combo"
}
```

###### Code
```404 Not Found```

###### Content Example
```
{
    "message": "User Resource Does Not Exist"
}
```

###### Code
```409 Conflict```

###### Content Example
```
{
    "message": "Account Already Inactive"
}
```

###### Code
```500 Internal Server Error```

###### Content Example
```
{
    "message": "Internal Server Error"
}
```