This is Marina's API documentation portfolio.

# Example of Algorithma API documentation

## Introduction
 (-> What is Algorithma; what is API related to? What can developer expect to read? What is API used for?)

Algorithma is a software company specialised in developing software solutions for banking industry. This API is used for checking the balance on the user's credit card. The API contains information for the developers containing list of request and possible responses for any possible use case.

## Connecting to the API
*  -> To connect to the API, navigate to www.aalgoritma.com/docs/apis 
*  -> To get full access to the API, create an account on www.aalgoritma.com/register/
 
## Authentication to aalgoritma API
*  -> Navigate to the aalgoritma site
*  -> Select an option to get the authentication key
*  -> Copy the key
*  -> Create a new variable in Postman and paste the key as token value 
*  -> Select a type of authentication that requires token
*  -> Assign token a variable name

Aalgorithma's API supports the following authentication types:

*  -> Bearer Token ...

The examples of available authorisation methods:

Bearer Token: cmdocmdlvds-dspde345z-FVer0ziwkksDRW-dsdsp-WVDFS!123
...

## Requests and Responses of the aalgorithma APIs

(What are the requests that you can use?)
(What are the expected response?)

200 OK - 
This code indicates that the request was sent and the response is received.

400 Bad request - 
This code indicates that the syntax is incorrect. Please refer to  www.aalgoritma.com/docs/apis/syntax for correct syntax.

## Functionality
(What can you achieve by using this API?)

This API is used to check the balance on the credit cards to approve or reject the purchase.

As a developer you can use this API to:
* - Check balance
* - Create a charge

### Balance
Use the Balance request to get the balance available on the credit card.

Only `GET` operation is possible for this operation.
The end-point: 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard code.

Response code `200: OK`

`"object": "balance",`


`"available":  [`
	`{`
	`"amount": 0,`
	`"currency": „euro",`
	`"source_types": {`
		`"card": 0`
		`}`
	`}`
 `],`


`"livemode": false,`


`"pending":  [`
	`{`
	`"amount": 0,`
	`"currency": „euro",`
	`"source_types": {`
		`"card": 0`
		`}`
	`}`
 `]`


#### Parameters

`Parameter_location` - This parameter is used when the location is different than the location in our system. The type of the parameter is: string. The parameter is: required. The parameter has a prefix: ZG. For example: ZGTrnje.

`Parameter_phone` - This parameter is used when the telephone number is different than the one in our system. The type of the parameter is: integer.  The parameter is: optional. The parameter has a prefix: 00385. For example: 003859211001100.


### Create a charge
Use the Create a charge request to create a charge on the credit card.

Only `POST` operation is possible for this operation.
The end-point: 

`{{baseUrl}}/v1/charges`



