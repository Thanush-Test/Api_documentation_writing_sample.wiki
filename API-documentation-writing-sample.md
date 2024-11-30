Welcome to the Api_documentation_writing_sample wiki!

# sample stripe API documentation
## Introduction
-> what is stripe; what's this API all about 
### 
`GET`
`{{baseUrl}}/v1/balance`

Response code: `200 ok`

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ]
}