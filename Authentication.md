# Authentication
## Sign In
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/auth```  |
| method  | POST  |
| headers  | none  |

### Request Body
```
{
  email: string;
  password: string;
}
```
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
| 400  | Malformed Request  |
| 401  | Invalid Email/Password Combo  |
| 403  | Account Inactive  |
| 500  | Internal Server Error  |

## Sign Out
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/auth```  |
| method  | DELETE  |
| headers  | Authorization  |

### Request Body
none

### Response Body
#### 200
```
{
  message: 'Success'
}
```

## Get Employee Auth Token For Testing
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/auth```  |
| method  | GET  |
| headers  | none  |

### Request Body
none

### Response Body
#### 200
```
{
  message : "This is an employee auth token for testing only.";
  token : string;
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 500  | Internal Server Error  |