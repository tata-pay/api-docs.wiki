##### Brief description

Method: POST application/x-www-form-urlencoded
##### Response parameters

``` 
  {
    "status" : "payin_ing",
	"merchantid" : "NJ5e4oOj42Bq",
	"out_trade_no" : "000000001",
	"total_fee" : "100.00",
	"poundage" : "2.20",
	"account_fee": "7.80",
	"sign": "1l6PP7vGO6yV"
  }
  

```

##### Response parameter explanation 

|Parameter name|Type|Description|
|:------------|:-----|-----|
| status      | string | Status (payin_ing: transaction in progress; payin_success: transaction completed; payin_fail: transaction failed) |
| merchantid  | string | Merchant ID |
| out_trade_no| string | Merchant order number |
| total_fee   | string | Transaction amount (actual recharge amount for the user) |
| poundage    | string | Transaction fee |
| account_fee | string | Amount credited to account |
| sign        | string | Signature |

##### Note 

**HTTP response status code must be 200**
**Return lowercase success upon receiving callback information**
**Failed callbacks will send corresponding information to Telegram group**
**Remember to follow the specifications, otherwise there will be a large number of alarm messages in the Telegram group**

If the response is not success or the code is not 200, up to nine attempts will be made for callbacks (including the first time, a total of ten callbacks).
The interval times are as follows:
First attempt: push immediately after successful;
Second attempt: try after 15 seconds
Third attempt: try after 30 seconds
Fourth attempt: try after three minutes
Fifth attempt：try again after ten minutes
Sixth attempt：try again after twenty minutes
Seventh attempt：try again after one hour
Eighth attempt：try again after three hours
Ninth attempt：try again after six hours

After all attempts fail, no more pushes will be made.