## List supported banks

Return list of bank name with supported names, every names will be support in request of each bank.

```
https://richanchor.com/messageClassify/?f=listbank&callback=func
```

Example:
```
func([
  [
    "acb",
    "asiacommercialbank",
    "acb.com.vn"
  ],
  [
    "vietcombank",
    "vcb",
    "vietcombank.com.vn"
  ],
  ...
])
```

## ACB bank message classify

Let's specific some needed params: **bank=acb**, **message=input_bank_message**, **amount=amount**

```
https://richanchor.com/messageClassify/?f=json&message=TO%20THI%20DIEM%20W22648325&amount=1501100&currency=VND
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
https://richanchor.com/messageClassify/?f=json&bank=vietinbank&message=1620210300706205-CHUYEN%20TIEN%20TU:TRUONG%20QUOC%20KHOI173-57%20THANH%20THAI-PHUONG%2014-QU-;995216030100828%20-%20TI&amount=-5001100&currency=VND
```

(By default, amount will be zero. Some category which based on amount will not to be detected. In the example above if you don't use param amount, we don't detect it could be an income money)

## Vietcombank

Let's specific some needed params: **bank=vietcombank**, **message=input_bank_message**, **amount=amount**
```
https://richanchor.com/messageClassify/?f=json&bank=vietcombank&message=IBVCB.VNMB.%20VNMB20160205120563.%20TOPUP.%20Smartlink%20Topup.%200933719969.%200451000241003&amount=5001100&currency=VND
```

(By default, amount will be zero. Some category which based on amount will not to be detected. In the example above if you don't use param amount, we don't detect it could be an income money)

## Other banks

Similar to request to banks above, now we support more banks:

AGRIBANK, BIDV, DONGA, EXIMBANK, MBBANK, BANK_SACOMBANK, TECHCOMBANK, VIB, PAYPAL

To see banks' name to assign to request's bank param, check [here](https://github.com/richanchor/APIs/wiki/Bank-message-classify-APIs#get-list-supported-banks).

## Finsify

This API is not bank message, it serves short message only, so we don't have to use **amount param**

Let's specific some needed params: **bank=finsify**, **message=input_bank_message**
```
https://richanchor.com/messageClassify/?f=json&bank=finsify&message=s%E1%BB%AFa
```

NOTE: API above works with correct Vietnamese only (with correct tones). For notone message, let's use **bank=finsifyNotone**
```
https://richanchor.com/messageClassify/?f=json&bank=finsifyNotone&message=mua%20rau%20muong
```

# Batch process

We support post method for batch request for all banks above

### Get categories of message array

Use POST request to url: https://richanchor.com/messageClassify/

Post request body as text json arrays, example:
```
{"bank":"vcb","messages":[{"id":"0","message":"chuyen khoan","amount":1000000.0,"currency":"VND"},{"id":"1","message":"mua quan ao","amount":1000000.0,"currency":"VND"},{"id":"2","message":"khong co gi","amount":-1000000.0,"currency":"VND"}]}
```

Result
```
{
  "labels": [
    {
      "id": "0",
      "label": "transfer"
    },
    {
      "id": "1",
      "label": "shopping"
    }
  ]
}
```

### Get list supported banks

Set message array empty
```
{"messages":[]}
```

Result (any name of each bank's names would be accepted):
```
{
  "labels": [],
  "banks": [
    [
      "acb",
      "asiacommercialbank",
      "acb.com.vn"
    ],
    [
      "vietinbank",
      "ctg",
      "vietinbank.vn"
    ],
    [
      "vietcombank",
      "vcb",
      "vietcombank.com.vn"
    ],
    [
      "finsify",
      "moneylover"
    ],
    [
      "finsifyNotone",
      "finsifynotone",
      "moneyloverNotone",
      "moneylovernotone"
    ],
    [
      "agribank",
      "agri",
      "agribank.com.vn"
    ],
    [
      "bidv",
      "bidv.com.vn",
      "bankforinvestmentanddevelopmentofvietnam"
    ],
    [
      "dongabank",
      "donga",
      "dongabank.com.vn"
    ],
    [
      "eximbank",
      "exim",
      "eximbank.com.vn"
    ],
    [
      "mbbank",
      "mb",
      "mbbank.com.vn"
    ],
    [
      "sacombank",
      "sacom",
      "scb",
      "sacombank.com.vn"
    ],
    [
      "techcombank",
      "techcom",
      "techcombank.com.vn"
    ],
    [
      "vib",
      "vietnaminternationalbank",
      "vib.com.vn"
    ],
    [
      "paypal",
      "pp"
    ]
  ]
}
```

### Batch request for finsify or finsifyNotone

The same request format and don't have to use amount and currency param

### Check service statistic
```
https://richanchor.com/messageClassify/?f=statistic
```
## TODO & FUTURE WORK

OAuth2 protocol should be built for these APIs.