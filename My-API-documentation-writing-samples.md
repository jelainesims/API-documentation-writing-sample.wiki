This is the technical writing portfolio of Jacquelynn Sims.

# Samples Stripe API Documentation
## Introduction
 - > what is Stripe; what's this API all about; Use this API for ... financial management of online stores...
## How to connect to the Stripe API
... to connect to the Stripe API, you need to use the https://api.stripe.com base url.
You also need to register for an account on stripe.com to get full access

## How to Authenticate to the Stripe API
go there...do that...obtain the API key.
Stripe API support the following types of authentication:
- bearer token
e.g. it will begin with "Authorization: Bearer sk_test..."

## Requests and Responses of the Stripe API

what are the requests you can use...
what can you expect as a response...
200 OK...
400 Bad Request...

## Functionality
What can one do using the Stripe API?

As a dev using the Stripe API, you can:
- check credit card balance 
- check balance transactions
- work with customers
- view disputes
- create files

### Disputes
You can use the Disputes Request to view disputes on the Stripe account...

`GET` operation is possible for this request.
End-point for this operation: 

`{{baseUrl}}/v1/disputes`

### Responses
Responses will return standard codes.

Response Code `200 OK`

`{`
    `"object": "list",`
    `"count": 0,`
    `"data": [],`
    `"has_more": false,`
    `"url": "/v1/disputes"`
`}`


#### Parameters:

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed value; enter an example...