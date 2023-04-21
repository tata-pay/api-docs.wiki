##### The general steps for generating a signature are as follows:

- Step 1: Consider all the data sent or received as a set M. Sort the non-empty parameter values in set M according to their ASCII code in ascending order (lexicographically), and concatenate them into a string called stringA using URL key-value pair format (i.e., key1=value1&key2=value2…).
```
  Please note the following important rules:
  ◆ Remove spaces on both sides of parameters;
  ◆ Sort parameter names in lexicographic order of ASCII codes;
  ◆ Do not include empty parameter values when signing;
  ◆ Distinguish between uppercase and lowercase letters in parameter names;
  ◆ When verifying signatures, do not include the sign parameter transmitted during API calls or active notifications. Instead, verify the generated signature against this sign value.
  ◆ Additional fields may be added to interfaces. Therefore, support for additional extended fields must be provided when verifying signatures.
```
- Step 2: Append key to stringA (i.e., stringA&key=value) to obtain a new string called stringSignTemp. Then perform an MD5 operation on this new string and convert all characters of the resulting hash value to lowercase letters. This will give you your final signature value called signValue.



#### PHP DEMO
```php
<?php
function generateSign($params, $key) {
    // 第一步，将参数按照字典序排序
    ksort($params);

    // 第二步，拼接参数
    $stringA = '';
    foreach ($params as $key => $value) {
        if ($value !== '' && $value !== null) {
            $stringA .= $key . '=' . $value . '&';
        }
    }
    $stringA .= 'key=' . $key;

    // 第三步，计算签名
    $signValue = strtoupper(md5($stringA));

    return $signValue;
}

// 示例参数
$params = array(
    'order_number' => '123456789',
    'status' => 'payout_success',
    'merchantid' => 'M123456',
    'out_trade_no' => '202201010001',
    'total_fee' => '100.00',
    'poundage' => '2.00',
    'account_fee' => '98.00'
);
$key = '1234567890';

// 生成签名
$sign = generateSign($params, $key);

echo $sign;
?>
```

#### GO DEMO
```go
package main

import (
    "crypto/md5"
    "encoding/hex"
    "fmt"
    "sort"
    "strings"
)

func generateSign(params map[string]string, key string) string {
    // 第一步，将参数按照字典序排序
    keys := make([]string, 0, len(params))
    for k := range params {
        keys = append(keys, k)
    }
    sort.Strings(keys)

    // 第二步，拼接参数
    var stringA strings.Builder
    for _, k := range keys {
        if params[k] != "" {
            stringA.WriteString(k)
            stringA.WriteString("=")
            stringA.WriteString(params[k])
            stringA.WriteString("&")
        }
    }
    stringA.WriteString("key=")
    stringA.WriteString(key)

    // 第三步，计算签名
    h := md5.New()
    h.Write([]byte(stringA.String()))
    signValue := hex.EncodeToString(h.Sum(nil))
    return strings.ToUpper(signValue)
}

func main() {
    // 示例参数
    params := map[string]string{
        "order_number": "123456789",
        "status": "payout_success",
        "merchantid": "M123456",
        "out_trade_no": "202201010001",
        "total_fee": "100.00",
        "poundage": "2.00",
        "account_fee": "98.00",
    }
    key := "1234567890"

    // 生成签名
    sign := generateSign(params, key)

    fmt.Println(sign)
}
```

#### JAVA DEMO
```java
package main

import (
    "crypto/md5"
    "encoding/hex"
    "fmt"
    "sort"
    "strings"
)

func generateSign(params map[string]string, key string) string {
    // 第一步，将参数按照字典序排序
    keys := make([]string, 0, len(params))
    for k := range params {
        keys = append(keys, k)
    }
    sort.Strings(keys)

    // 第二步，拼接参数
    var stringA strings.Builder
    for _, k := range keys {
        if params[k] != "" {
            stringA.WriteString(k)
            stringA.WriteString("=")
            stringA.WriteString(params[k])
            stringA.WriteString("&")
        }
    }
    stringA.WriteString("key=")
    stringA.WriteString(key)

    // 第三步，计算签名
    h := md5.New()
    h.Write([]byte(stringA.String()))
    signValue := hex.EncodeToString(h.Sum(nil))
    return strings.ToUpper(signValue)
}

func main() {
    // 示例参数
    params := map[string]string{
        "order_number": "123456789",
        "status": "payout_success",
        "merchantid": "M123456",
        "out_trade_no": "202201010001",
        "total_fee": "100.00",
        "poundage": "2.00",
        "account_fee": "98.00",
    }
    key := "1234567890"

    // 生成签名
    sign := generateSign(params, key)

    fmt.Println(sign)
}
```

#### NODEJS DEMO
```nodejs
const crypto = require('crypto');

function generateSign(params, key) {
    // 第一步，将参数按照字典序排序
    const keys = Object.keys(params).sort();

    // 第二步，拼接参数
    let stringA = '';
    for (const key of keys) {
        const value = params[key];
        if (value !== '' && value !== null) {
            stringA += `${key}=${value}&`;
        }
    }
    stringA += `key=${key}`;

    // 第三步，计算签名
    const md5 = crypto.createHash('md5');
    md5.update(stringA, 'utf8');
    const signValue = md5.digest('hex').toUpperCase();
    return signValue;
}

// 示例参数
const params = {
    order_number: '123456789',
    status: 'payout_success',
    merchantid: 'M123456',
    out_trade_no: '202201010001',
    total_fee: '100.00',
    poundage: '2.00',
    account_fee: '98.00'
};
const key = '1234567890';

// 生成签名
const sign = generateSign(params, key);

console.log(sign);
```
