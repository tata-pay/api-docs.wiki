##### Request URL
- `/payout/create`

##### Request Method
- POST

##### Notes
- There should be no spaces around the parameters.

##### Parameters

| Parameter Name | Required | Type   | Description |
| :------------- | :------- | :----- | ----------- |
| merchantid     | Yes      | string | Merchant ID |
| out_trade_no   | Yes      | string | Merchant Order Number |
| total_fee      | Yes      | string | Transaction Amount (with two decimal places)|
| notify_url     | Yes      | string | Asynchronous Notification Address|
| timestamp      | Yes      | string | Timestamp|
| payment_mode   | Yes      | string | Payment Mode (IMPS)|
| account_number | Yes      | string | Account Number|
| ifsc           | Yes      | string | IFSC Code|
| customer_name  | Yes      | string | Customer Name (must be in English, without spaces)|
| customer_mobile| Yes      | string | Customer Mobile Number|
| customer_email | Yes      | string | Customer Email Address|
| sign           | Yes      | string | Signature|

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