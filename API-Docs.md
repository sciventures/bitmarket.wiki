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
  
_Heads up! ???? Any URL parameters appended to the endpoint will be sent back to your callback URL. Useful for your internal tracking._  

CURL example POST:
`echo "Hello World"`

PHP example POST:
`echo "Hello world";`

Python example POST:
`printf("Hello World")`


Callback URL
Your callback URL (passed in the invoice creation) will be hit with the following POST request:
> * `timestamp` -  Timestamp formatted in 
> * `invoice_id` - Invoice ID
> * `payment_id` - Payment ID

***  
  
### Paylink Endpoint
This endpoint allows you to build a Bitmarket.ph Paylink.
> `GET https://api.bitmarket.ph/invoice/{id}/paylink`
> * `{id}` - Invoice ID.

Our server will respond with a JSON object with the `code` key. This code should be built like this:
`https://pay.bitmarket.ph/{code}`
Optionally, you can append `?iframe=true` to the Paylink if you want to insert the invoice page inside an iframe.   > `https://pay.bitmarket.ph/{code}?iframe`
'success' => 'invoice created', 'id' => $invoice->id)