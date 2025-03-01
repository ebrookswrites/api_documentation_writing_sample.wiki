This is the technical writing portfolio sample for E. Brooks

# Sample Stripe API Documentation

## Introduction
 -> What is Stripe; What is this API all about; Use this API for financial services in online stores

## How to Connect to the Stripe API
--- To connect to the Stripe API use the https://api.stripe.com base URL
You also need to register for an account on stripe.com to be able to have full access

## How to Connect to the Stripe API
-- Go there, do that
Stripe API supports the following types of authentication:
- Bearer Token
Example of Stripe authentication key

## Response and Request Examples of the Stripe API

What are the requests you can use...
What are the responses you can expect...

`200: Ok`
`400: Bad Request`

## Functionality

What you can expect to do with this API
As a developer using this API can
- Check the balance of a credit card 
### You can use the Balance request to find out the available balance on a credit card

`Get` operation is available only for this request
End point for this operation

`{{baseUrl}}/v1/balance`

Responses will return standard code

Response Code `200: Ok`

`{`
  `"object": "balance",`
  `"available": [`
    `{`
      `"amount": 0,`
      `"currency": "usd",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `],`
  `"livemode": false,`
  `"pending": [`
    `{`
      `"amount": 0,`
      `"currency": "usd",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `]`
`}`

#### Parameters:

Parameter1 - this is when you should use it; the type of parameter; optional/mandatory; are there preferred values; enter an example


