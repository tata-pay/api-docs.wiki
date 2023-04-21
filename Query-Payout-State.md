##### Request URL
- `/payout/state`

##### Request Method
- POST form

##### Parameters

|Parameter Name|Required|Type|Description|
|:---|:---|:---|---|
|merchantid   |Yes  |string |Merchant ID|
|out_trade_no |Yes  |string |Merchant Order Number|
|timestamp    |Yes  |string |Timestamp|
|sign         |Yes  |string |Signature|

##### Tips
- Due to third-party and other reasons, the order status may change. Please take the asynchronous callback as the final result of the order status. Otherwise, we will not be responsible for any problems.

#### ⚠️⚠️⚠️⚠️⚠️ warning ⚠️⚠️⚠️⚠️⚠️
Due to the unique nature of the banking system in India, there is a possibility that payment orders may experience a callback notification indicating successful payment, followed by another callback indicating payment failure. In such cases, the platform will refund the amount back to the merchant's payment account balance. Merchants are advised to prepare for this scenario and any resulting financial disputes arising from such issues will not be the responsibility of the platform.

##### Response Example 

``` 
{
    "code": 200,
    "message": "success",
    "data": {
        "order_number": "1l6PP7vGO6yV",
        "status": "payout_ing",
        "merchantid": "NJ5e4oOj42Bq",
        "out_trade_no": "0000001",
        "total_fee": "12.10",
        "poundage": "2.45",
        "account_fee": “14.55”,
	"fail_info":"no info"
	"utr":"130434343343"
        “sign”:“dbb6a225dc08879821aadcfd7878fa2e”
    }
}
```

##### Response Parameter Description 

|Parameter Name | Type | Description|
| :------------ |--|--|
| order_number  | string | System order number |
| status        | string | Status (In transaction: payout_ing, Transaction successful: payout_success, Transaction failed: payout_fail) |
| merchantid    | string | Merchant ID |
| out_trade_no  | string | Merchant order number |
| total_fee     | string | Transaction amount |
| poundage      | string | Transaction fee |
| account_fee   | string | Amount credited |
| fail_info     | string | Failure information |
| utr           | string | UTR payment voucher |
| sign          | string | Signature |