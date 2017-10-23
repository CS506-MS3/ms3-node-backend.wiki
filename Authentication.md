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
| 401  | E-mail/Password Pair does not exist  |
| 403  | Account Inactive |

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
```
{
  message: 'Success'
}
```
