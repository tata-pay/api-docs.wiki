##### Request URL
- `/paying/create`

##### Note
Channels launched by UPI require app products to be redirected to an external browser for opening. The following protocols need to be opened for internal redirection:
🌟 mobikwik://
🌟 PhonePe://
🌟 paytm://
🌟 paytmmp://
🌟 gpay://
🌟 upi://

##### Request Method 
- POST form submission, page redirection (app uses GET method for direct external link redirection)

##### Parameters

| Parameter Name | Required | Type   | Description |
| :------------- | :------- | :----- | ----------- |
| merchantid     | Yes      | string | Merchant ID |
| out_trade_no   | Yes      | string | Merchant Order Number |
| total_fee      | Yes      | string | Transaction Amount (two decimal places reserved)|
| notify_url     | Yes      |string  |  Asynchronous Notification Address|
reply_type   	 |No        |string  | Execution mode: FORM or URL, default is FORM (form directly jumps to the third-party payment platform; URL returns JSON data with url, see below for data structure)
timestamp    	 |Yes       |string  |Timestamp|
customer_name	 |No        |string  |Customer name (must be in English and without spaces)|
customer_mobile  |No        |string  |Customer mobile number|
customer_email   |No        |string  |Customer email address|
sign         	 |Yes       |string  |Signature|

#### Remarks 
- The payment successful jump address is bound to the technology and merchant ID.

#### Return JSON Format 

```
{
    "code" : 0,
    "message" : "success",
    "data": {
        "url": "https://api.xxx.com/payin/payment?code=xxx",
        "real_fee": "100.00" // Actual payment amount
    },
    "errno": 0
}
```