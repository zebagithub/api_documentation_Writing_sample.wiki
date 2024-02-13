This is the Technical Writing portfolio of Zeba Rizvi


# Sample Stripe API Documentation
## Introduction
 -> What is Stripe; What is this API all about; use this API for ... Broadband management of online stores...
## How to connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com to be able to get full access. 

## How to authenticate to the stripe API
go there... do that... Obtain the API Key.
Stripe API supports the following types of authentication:

- bearer token...
give an example how it may look like 
"Authentication: bearer sk_test_51OjJnYSGefMy6pCv6PMk6mvp1Xl5humL0l4Disxb4xOmDrt40Xx97N9GnWyAI7R8htrYl4cwjb7ry2ef2BQisWgo00TVtWaqm5

## Requests and Responses of the Stripe API

What are the requests you can use...
What can you expect in response...
200 OK...
400 BAD Request...

## Functionality
What can one do using the Stripe API?

As a developer using the Stripe API you can 
- Check Balance on a Credit Card
- ...

### Balance
You can use the balance request to find out what's the amount available on the Credit Card...

`GET` operation is possible only for this request!
End-point for this operation 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return the standard codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}`



#### Parameters: 
`parameter1` - This is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...









