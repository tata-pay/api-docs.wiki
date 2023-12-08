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
        "utr": "345678987654",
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
| utr | string | UPI transaction refno |
| sign        | string | Signature |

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