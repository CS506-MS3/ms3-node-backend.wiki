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
| 401  | E-mail/Password Pair Does Not Exist  |
| 403  | Account Inactive / Account In Blacklist  |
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