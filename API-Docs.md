### Authentication
All requests should include your [generated API token](https://merchants.bitmarket.ph/token) in its header content the following key-pair:
> `'authorization' : 'bitmarket-sec <generated token>'`

***

### Invoice Endpoint
This endpoint allows you to create a Bitcoin invoice.
> `POST https://api.bitmarket.ph/invoice`

Send a POST request with the following payload:
> * Peso amount - Value in Philippine Pesos you want to invoice.
> * Callback URL - Your URL where we will be sending payment confirmations.
> * Success URL
> * Error URL


Our server would send the following response:
> * Paylink URL - 
> * Invoice ID - 
  
> _Heads up! Any URL parameters appended to the endpoint will be sent back to your callback URL. Useful for your internal tracking._
?iFrame - Optional. set to `TRUE` if you want an iFrame version of the Paylink returned.

CURL example POST:
`echo "Hello World"`

PHP example POST:
`echo "Hello world";`

Python example POST:
`printf("Hello World")`

***

### Callback URL
Your callback URL (passed in the invoice creation) will be hit with the following requests:
> ``