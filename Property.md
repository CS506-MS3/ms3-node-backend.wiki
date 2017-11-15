# Property
## Get Property Info
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/property```  |
| method  | GET, POST, DELETE  |
| headers  | none  |

### Header

| Key            | Required | Description         | 
| -------------- | -------- | ------------------- |
| ```token```    | Yes      | Authorization Token |

### Response On Error
###### Code
```400 Bad Request```

###### Content Example
```
{
    "message": "Malformed Request"
}
```

### Response On Error
###### Code
```401 Invalid Token```

###### Content Example
```
{
    "message": "Invalid Auth Token"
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