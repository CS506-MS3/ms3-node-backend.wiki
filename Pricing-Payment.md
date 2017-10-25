# Pricing / Payment
## Get Pricing Info
### Protocol

| Element  | Data |
| ------------- | ------------- |
| url  | ```/pricing```  |
| method  | GET  |
| headers  | none  |

### Request Body
none

### Response Body
#### 200
```
{
    Pricing[]
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 500  | Internal Server Error  |

## Make Payment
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
  type: string;
  count: number;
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
    ...
  }
}
```

### Errors

| Status Code  | Type |
| ------------- | ------------- |
| 400  | Malformed Request  |
| 401  | Invalid Auth Token  |
| 403  | Invalid Stripe Token  |
| 409  | Requested Access Type Already Active  |
| 500  | Internal Server Error  |