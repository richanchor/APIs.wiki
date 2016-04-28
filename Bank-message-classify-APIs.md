## ACB bank message classify

Let's specific some needed params: **bank=acb**, **message=input_bank_message**, **amount=amount**

```
https://richanchor.com/bankMessageClassify/?f=json&message=TO%20THI%20DIEM%20W22648325&amount=1501100&currency=VND
```

We give possible categories for the message, for example:
```
{
  "input": {
    "message": "TO THI DIEM W22648325",
    "amount": 1501100.0,
    "currency": "VND"
  },
  "labels": [
    "income",
    "transfer"
  ]
}
```

(By default, amount will be zero. Some category which based on amount will not to be detected. In the example above if you don't use param amount, we don't detect it could be an income money)

## Vietinbank

Let's specific some needed params: **bank=vietinbank**, **message=input_bank_message**, **amount=amount**

```
https://richanchor.com/bankMessageClassify/?f=json&bank=vietinbank&message=1620210300706205-CHUYEN%20TIEN%20TU:TRUONG%20QUOC%20KHOI173-57%20THANH%20THAI-PHUONG%2014-QU-;995216030100828%20-%20TI&amount=-5001100&currency=VND
```

(By default, amount will be zero. Some category which based on amount will not to be detected. In the example above if you don't use param amount, we don't detect it could be an income money)

## Vietcombank

Let's specific some needed params: **bank=vietcombank**, **message=input_bank_message**, **amount=amount**
```
https://richanchor.com/bankMessageClassify/?f=json&bank=vietcombank&message=IBVCB.VNMB.%20VNMB20160205120563.%20TOPUP.%20Smartlink%20Topup.%200933719969.%200451000241003&amount=5001100&currency=VND
```

(By default, amount will be zero. Some category which based on amount will not to be detected. In the example above if you don't use param amount, we don't detect it could be an income money)




# Batch process

### Get categories of message array

Use POST request to url: https://richanchor.com/messageClassify/

Post request body as text json arrays, example:
```
{"requestId":"abc","messages":[{"bank":"vcb","message":"chuyen khoan","amount":1000000.0,"currency":"VND"},{"bank":"vietinbank","message":"mua quan ao","amount":1000000.0,"currency":"VND"},{"bank":"acb","message":"nop tien bao ke","amount":-1000000.0,"currency":"VND"}]}
```

Result
```
{
  "size": 3,
  "requestId": "abc",
  "labels": [
    [
      "transfer",
      "income"
    ],
    [
      "shopping",
      "income"
    ],
    [
      "transfer"
    ]
  ]
}
```

### Get list supported bank

Set message array empty
```
{"requestId":"abc","messages":[]}
```

Result:
```
{
  "size": 0,
  "requestId": "abc",
  "labels": [],
  "banks": [
    "acb",
    "vietinbank",
    "cvb"
  ]
}
```


## TODO & FUTURE WORK

OAuth2 protocol should be built for these APIs.