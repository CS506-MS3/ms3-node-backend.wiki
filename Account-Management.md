# Account Sign-up / Activate / Request Activation Link / Deactivate
## Sign Up
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/users```  |
| method  | POST  |
| headers  | none  |

### Request Body
```
{
  email: string;
  password: string;
  phone?: string;
  notification: boolean;
}
```
### Response Body
#### 201
```
{
  message: "Created"
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 400  | Malformed Request  |
| 409  | Account Already Exists  |
| 500  | Internal Server Error  |

## Activate
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/activate?token=${token}```  |
| method  | GET  |
| headers  | none  |

### Request Body
none

### Response Body
#### 200
```
{
  token: string;
  user: {
    email: string;
    wishlist: PropertySummary[];
  }
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 401  | Invalid Activate Token  |
| 409  | Account Already Activated  |
| 500  | Internal Server Error  |

## Request Activation Link
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/reactivate```  |
| method  | POST  |
| headers  | none  |

### Request Body
```
{
  email: string;
}
```

### Response Body
#### 200
```
{
  message: "E-mail Sent"
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 400  | Malformed Request  |
| 404  | Account Not Found  |
| 409  | Account Already Active  |
| 500  | Internal Server Error  |

## Deactivate
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/users/${id}/deactivate``` |
| method  | PUT  |
| headers  | Authorization  |

### Request Body
```
{
  password: string;
}
```

### Response Body
#### 200
```
{
  active: false
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 400  | Malformed Request  |
| 401  | Invalid Auth Token  |
| 404  | User Resource Does Not Exist  |
| 409  | Account Already Inactive  |
| 500  | Internal Server Error  |
