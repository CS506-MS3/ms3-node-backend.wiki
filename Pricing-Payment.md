# Pricing / Payment
## Get Pricing Info
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/pricing```  |
| method  | GET  |
| headers  | Authorization  |

### Request Body
none

### Response Body
#### 200
```
Pricing[]
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 403  | Account Already Active  |
| 404  | Account Not Found  |

## Get Payment
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/access```  |
| method  | POST  |
| headers  | Authorization  |

### Request Body
```
{
  stripeToken: string;
  id: number;
  count: number;
}
```

### Response Body
#### 200
```{}```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 403  | Stripe Token Invalid / Access Exists  |