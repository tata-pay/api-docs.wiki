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
| sign         | string | Signature |

##### Note
**HTTP Response status code must be 200**

**Return lowercase success upon receiving the callback message**

**Failed callbacks will send corresponding information to Telegram group**

**Remember to follow the specifications, otherwise there will be a large number of alarm messages in the Telegram group**

If the response is not success or code is not equal to 200, the callback will try up to nine times (including the first time, a total of ten callbacks).
The interval time is as follows:
First attempt: push immediately after success;
Second attempt: try after 15 seconds
Third attempt: try after 30 seconds
Fourth attempt: try after 3 minutes
Fifth attempt: try after 10 minutes
Sixth attempt: try after 20 minutes
Seventh attempt: try again in one hour
Eighth attempt: try again in three hours.
Ninth Attempt : Try again in six hours.

After all attempts fail, no more pushes will be made.