##### Request URL
- `/paying/create`

##### Request Method
- POST form submission, page redirection (app uses GET method for direct external link redirection)

##### Parameters

| Parameter Name | Required | Type   | Description |
| :------------- | :------- | :----- | ----------- |
| merchantid     | Yes      | string | Merchant ID |
| out_trade_no   | Yes      | string | Merchant Order Number |
| total_fee      | Yes      | string | Transaction Amount (two decimal places reserved) |
| notify_url     | Yes      | string | Asynchronous Notification Address |
| reply_type   	 | No       | string | Execution mode: FORM or URL, default is FORM (form directly jumps to the third-party payment platform; URL returns JSON data with url, see below for data structure) |
| timestamp    	 | Yes      | string | Timestamp |
| customer_name	 | No       | string | Customer name (must be in English and without spaces) |
| customer_mobile| No       | string | Customer mobile number |
| customer_email | No       | string | Customer email address |
| return_url     | No       | string | After the user has successfully paid, they will be redirected to this page |
| sign         	 | Yes      | string | Signature |

##### Successful Response Example

```
{
  "code": 200,
  "data": {
    "deeplink_params": {
      "am": "100.00",
      "mcc": "4816",
      "mtid": "738193",
      "pa": "0512200A0233488.mab@pnb",
      "pn": "GORORE INTERNATIONAL",
      "tid": "738193",
      "tn": "738193",
      "tr": "738193"
    },
    "order_number": "S230530144901334715862230476487",
    "real_fee": "100.0000",
    "scheme": "upi://pay?am=100.00&pa=0512200A0233488.mab@pnb&pn=GORORE INTERNATIONAL&tn=738193&tr=738193&tid=738193&mtid=738193&mcc=4816",
    "url": "https://m164690605157608.tata-pay.dev/paying/1l6PPq2We6yV/payment"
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
