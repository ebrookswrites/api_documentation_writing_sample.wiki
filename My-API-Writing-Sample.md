This is the technical writing portfolio sample for E. Brooks

# Sample Stripe API Documentation

## Introduction to the Stripe API
The Stripe API is a payment processing platform that enables businesses to handle online transactions securely and efficiently. It provides a seamless way to integrate payment services into websites and applications.

### Key Features
* RESTful Architecture – Built on REST principles, ensuring a predictable and consistent API experience.
* Resource-Oriented URLs – Uses structured, intuitive endpoints to represent objects like payments, customers, and invoices.
* Form-Encoded Requests – Accepts input in form-encoded format for seamless data transmission.
* JSON Responses – Returns structured responses in JSON format for easy parsing and integration.
* Standard HTTP Methods & Status Codes – Supports GET, POST, DELETE, and other HTTP verbs, along with standard response codes.
* Test Mode for Safe Development – Provides a Test Mode to simulate transactions without affecting live data or financial networks.
* Secure Authentication – Uses API keys for authentication in both Live and Test modes, ensuring secure access.

## How to Connect to the Stripe API
1. Create an Account
* Register for an account on www.stripe.com 
* Login to your Stripe Dashboard
2. Base URL 
* Connect to the Stripe API using https://api.stripe.com 

### Authentication
Stripe API uses Bearer Token Authentication to authorize requests. You must include your API key in the request header.

API Key Location:
1. Log in to the Stripe Dashboard.
2. Navigate to Developers > API Keys.
3. Copy either:
* Publishable Key (used in frontend implementations)
* Secret Key (used for backend requests in Test or Live mode)

Example API Request:
To authenticate your request, include your Secret Key as a Bearer Token in the Authorization header.

`curl https://api.stripe.com/v1/charges \`
  `-u sk_test_51QxdoS06PvgbHcFL8HMIajoJVgbI3OjGXJ2qmHubdEvI8mRzmhaaONDqnIpafeXOVIyr1fJGtwPJAc2mkxYJ1mhF00UWRjxLMH:`
`#` 

_The colon prevents curl from asking for a password._


## Error Handling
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

The Stripe client libraries include information on errors, and they will be referenced in the return code.

Example:
`# Select a client library to see examples of`
`# handling different kinds of errors.`

## Functionality

Stripe has many functionalities, including checking the available balance of a card used for a transaction.

### Check the Balance of a Credit Card 

Use the Balance request to find the available credit card balance.

* `Get` operation is available only for this request.
* End point for this operation:

`{{baseUrl}}/v1/balance`

Responses will return standard code.

#### Example Response Code `200: Ok`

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

## Next Steps 

With a basic understanding of how to connect to the Stripe API, authenticate requests, and handle errors, here are some recommended next steps:  

- **Explore Additional Endpoints** – Try using other API functions such as creating a charge, retrieving customer details, or handling refunds.  
- **Test in a Development Environment** – Use Stripe's **Test Mode** before deploying live transactions.  
- **Read the Official Documentation** – For more details, check the [Stripe API Documentation](https://stripe.com/docs/api).    

## Additional Resources

For further questions, refer to Stripe’s developer resources or API reference:  

- [Stripe API Reference](https://stripe.com/docs/api) – Full API documentation  
- [Stripe Developer Quickstart](https://stripe.com/docs/quickstart) – Get started with API integration  
- [Testing with Postman](https://stripe.com/docs/api/postman) – Simulate API requests  
- [Stripe Developer Community](https://support.stripe.com/) – Ask questions and find support  




