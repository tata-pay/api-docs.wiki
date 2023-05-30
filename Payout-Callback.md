##### Request Method
- POST   application/x-www-form-urlencoded

##### Response Example 

``` 
{
  "order_number": "test123456",
  "status": "payout_ing",
  "merchantid": "M160829282036674",
  "out_trade_no": "test1608384625",
  "total_fee": "12.10",
  "poundage": "2.45",
  "account_fee": "14.55",
  "fail_info":"no info", 
  "utr":"13024543254232", 
  "is_reverse": "0",
  "sign":"dbb6a225dc08879821aadcfd7878fa2e"
}
```

##### Explanation of Returned Parameters 

|Parameter Name|Type|Explanation|
|:-------------|:---|---|
| order_number | string | System order number|
| status       | string | Status (in transaction: payout_ing, transaction successful: payout_success, transaction failed: payout_fail)|
| merchantid   | string | Merchant ID|
| out_trade_no | string | Merchant order number|
| total_fee    | string | Transaction amount|
| poundage     | string | Transaction fee |
| account_fee  | string | To account amount |
| fail_info    | string | Failure information |
| utr          | string | UTR callback certificate |
| is_reverse   | string | reverse:1; unreverse:0 |
| sign         | string | Signature |

##### Note 

**HTTP response status code must be 200**

**Return lowercase success upon receiving callback information**

**Failed callbacks will send corresponding information to Telegram group**

**Remember to follow the specifications, otherwise there will be a large number of alarm messages in the Telegram group**

If the response is not success or the code is not 200, up to nine attempts will be made for callbacks (including the first time, a total of ten callbacks).
The interval times are as follows:
1. push immediately after successful;
1. try after 15 seconds
1. try after 30 seconds
1. try after three minutes
1. try again after ten minutes
1. try again after twenty minutes
1. try again after one hour
1. try again after three hours
1. try again after six hours

After all attempts fail, no more pushes will be made.