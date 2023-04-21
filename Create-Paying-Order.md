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

##### Successful Response Example 

``` 
{
  "code": 200,
  "data": {
    "order_number": "1l6PP7vGO6yV",
    "real_fee": "100.0000",
    "url": "https://www.google.co.in"
  },
  "message": "successful"
}
```
#### Failed Response Example

```````
{
  "code": 400,
  "data": {},
  "message": "The selected reply type is invalid."
}
```````

##### Return Parameter Explanation 
| Parameter Name | Type   | Description |
| :------------- | :----- | ----------- |
| code 	         | String | Request status code. Value of '200' indicates success and value not '200' indicates failure. |
| message 	 | String | Message. |
| data           | Object | ```{"code":200,"message":"successful","data":{"url":"https://tata.com/paying/NJ5e4oOj42Bq/payment","real_fee":"100.0000","order_number":"1l6PP7vGO6yV"}}```|