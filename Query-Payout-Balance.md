##### Request URL
- `/payout/balance`

##### Request Method
- POST

##### Parameters

|Parameter Name|Required|Type|Description|
|:---|:---|:---|---|
|merchantid   |Yes  |string |Merchant ID|
|timestamp    |Yes  |string |Timestamp|
|sign         |Yes  |string |Signature|

##### Response Example 

``` 
{
  "code": 200,
  "data": {
    "balance": "9945060.2800"
  },
  "message": "successful"
}
```

##### Response Parameter Description 

|Parameter Name| Type |Description|
|:-------------|-------|----------|
|balance       | string| Balance  |

#### Note
- Balance inquiry frequency is once per minute, returning an error message if exceeded.