##### Request URL
- `/paying/state`

##### Request Method
- POST form

##### Parameters

|Parameter Name|Required|Type|Description|
|:---|:---|:---|---|
|merchantid   |Yes  |string |Merchant ID|
|out_trade_no |Yes  |string |Merchant Order Number|
|timestamp    |Yes  |string |Timestamp|
|sign         |Yes  |string |Signature|

##### Response Example 

``` 
{
    "code": 200,
    "message": "Successful",
    "data": {
        "status": "payin_ing",
        "merchantid": "NJ5e4oOj42Bq",
        "order_number": "1l6PP7vGO6yV",
        "out_trade_no": "000001",
        "total_fee": "10.00",
        "poundage": "2.20",
        "account_fee":7.80 ",
        "sign ":"cda83523c9741902a96103b2d28f0688"
    }
}
```