This is the technical writing portfolio sample for E. Brooks

# Sample Stripe API Documentation

## Introduction to the Stripe API
The Stripe API is a payment processing platform that enables businesses to handle online transactions securely and efficiently. It provides a seamless way to integrate payment services into websites and applications.

### Key Features
- REST Architecture – Organized around REST principles for easy integration.
- Resource-Oriented URLs – Uses intuitive, structured endpoints.
- Form-Encoded Requests – Accepts data in form-encoded format.
- JSON Responses – Returns responses in JSON format.
- Standard HTTP Methods & Codes – Supports standard HTTP authentication, verbs, and response codes.
- Test Mode Available – Safely test API functionality without affecting live data or interacting with banking networks.
- Secure Authentication – Uses a unique API key for authentication in both live and test modes.

## How to Connect to the Stripe API
1. Create an Account
- Register for an account on www.stripe.com 
- Login to your Stripe Dashboard
2. Base URL 
- Connect to the Stripe API using https://api.stripe.com 

### Authentication
Stripe API uses Bearer Token Authentication to authorize requests. You must include your API key in the request header.

API Key Location:
1. Log in to the Stripe Dashboard.
2. Navigate to Developers > API Keys.
3. Copy either:
- Publishable Key (used in frontend implementations)
- Secret Key (used for backend requests in Test or Live mode)

Example API Request:
To authenticate your request, include your Secret Key as a Bearer Token in the Authorization header.

`curl https://api.stripe.com/v1/charges \`
  `-u sk_test_51QxdoS06PvgbHcFL8HMIajoJVgbI3OjGXJ2qmHubdEvI8mRzmhaaONDqnIpafeXOVIyr1fJGtwPJAc2mkxYJ1mhF00UWRjxLMH:`
`#` 
_The colon prevents curl from asking for a password._


## Errors
The Stripe API follows standard HTTP status codes to indicate the success or failure of a request:

* `2xx Success` – The request was successful.
* `4xx Failure` – The request was invalid (e.g., missing parameters, declined payment, authentication error).
* `5xx Server Error` – A problem occurred on Stripe's end.

In case of an error, Stripe returns a JSON response with an error message and code to help diagnose the issue.

#### HTTP Status Code Summary
* `200: OK` Process executed successfully.
* `400: Bad Request` The request failed, often due to missing a required parameter.
* `401: Unauthorized` Valid API Key is missing or incorrect.
* `402: Request Failed` The request parameters were valid, but the request failed. Look at the additional notes.
* `403: Forbidden` The API key is not permitted to perform the request.
* `404: Not Found` The requested resource doesn’t exist.
* `409: Conflict` The request conflicts with another request. Look at the additional notes.
* `429: Too Many Requests` Too many requests to the API. 
* `500, 502, 503, 504: Server Errors` Something went wrong on Stripe’s end. This is the rarest error code.

### Troubleshooting Errors
The Stripe client libraries include information on errors, and they will be referenced in the return code

Example:
`# Select a client library to see examples of`
`# handling different kinds of errors.`

## Functionality
Stripe has many functionalities, including checking the available balance of a card used for a transaction.

### Check the balance of a credit card 
Use the Balance request to find out the available balance on a credit card

* `Get` operation is available only for this request
* End point for this operation:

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




