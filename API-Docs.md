### Authentication
All requests should include your [generated API token](https://merchants.bitmarket.ph/token) in its header content the in the following key-pair format:
> `'authorization' : 'bitmarket-sec <generated token>'`

***

### Invoice Endpoint
This endpoint allows you to create a Bitcoin invoice.
> `POST https://api.bitmarket.ph/invoice`

Send a POST request with the following payload:
> * `amount` - Value in Philippine Pesos you want to invoice.
> * `callback` - Your URL where we will be sending payment confirmations.
> * `redirectURL` - Your URL where we will be sending the user after a successful transaction.

Our server will respond with a JSON object with the following keys:
'success' => 'invoice created', 'id' => $invoice->id)

> *  `success` - This key will have a value of "invoice created".
> * `id` - ID of the invoice generated.

_Heads up! If there was an error in the generation of an invoice, the response will be a JSON object with an `error` key and the error message as its value._  
  
_Heads up! Any URL parameters appended to the endpoint will be sent back to your callback URL. Useful for your internal tracking._  
?iFrame - Optional. set to `TRUE` if you want an iFrame version of the Paylink returned.

CURL example POST:
`echo "Hello World"`

PHP example POST:
`echo "Hello world";`

Python example POST:
`printf("Hello World")`

***

### Callback URL
Your callback URL (passed in the invoice creation) will be hit with the following POST request:
> * `id` - Invoice ID.
> * `amount` - Value in Philippine Pesos you want to invoice.
> * `confirmation` - Your URL where we will be sending payment confirmations. 0 to 6;

_Plus any additional URL parameters sent on the invoice endpoint will sent here._  
**We will be sending a total of 6 confirmations plus a "payment seen" notice (confirmation=0) to your callback URL. Please make sure to respond with an HTTP status of 200. If your response's body is equal to 1, our server will not send the succeeding confirmations, if any.**