##### Request URL
- `/payout/create`

##### Request Method
- POST

##### Notes
- There should be no spaces around the parameters.

##### Parameters

|Parameter Name |Required |Type   |Description|
|:--------------|:--------|:------|-----------|
| merchantid    | Yes      | string |Merchant ID |
| out_trade_no  | Yes      | string | Merchant Order Number |
| total_fee     | Yes      | string | Transaction Amount (with two decimal places) |
| notify_url    | Yes      | string | Asynchronous Notification Address |
| timestamp     | Yes      | string | Timestamp |
| payment_mode  | Yes      | string | Payout Mode (UPI) |
| upi_handle    | Yes　　　 | string | UPI Account Number |
| customer_name | Yes      | string | Customer Name (must be in English, without spaces) |
| customer_mobile| Yes     | string | Customer Mobile Phone Number |
| customer_email| Yes      | string | Customer Email Address |
| sign          | Yes      | string | Signature.| 