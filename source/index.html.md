---
title: Bank Frick webAPI Documentation

language_tabs: # must be one of https://git.io/vQNgJ
  - shell--test: test 
  - shell--production: production

toc_footers:
  - <a href='https://developers.bankfrick.li' target='_blank' rel='noopener noreferrer'>Visit Bank Frick Developers</a>
  - <a href='https://developers.bankfrick.li/get_started' target='_blank' rel='noopener noreferrer'>Get started</a>

includes:
  - authorize
  - accounts
  - custodyaccounts
  - info
  - requesttan
  - signtxwithtan
  - signtxwithouttan
  - trading
  - transactions
  - instanttransactions
  - vban
  - namedvban
  - camt052
  - camt053
  - pain001
  - errors
  - datatypes

search: true

code_clipboard: true

meta:
  - name: description
    content: Documentation for the Kittn API
---

# Introduction

```nginx
  _   _      _ _        __        __         _     _ _ 
 | | | | ___| | | ___   \ \      / /__  _ __| | __| | |
 | |_| |/ _ \ | |/ _ \   \ \ /\ / / _ \| '__| |/ _` | |
 |  _  |  __/ | | (_) |   \ V  V / (_) | |  | | (_| |_|
 |_| |_|\___|_|_|\___/     \_/\_/ \___/|_|  |_|\__,_(_)                  
```

This is the Bank Frick online banking webAPI documentation. In this documentation the client can see what requirements must be fulfilled, which functionalities Bank Frick's online banking webAPI must have and how it must be set up in order to be used.

The online banking webAPI enables to create and approve payment orders and receive account information in a simplified JSON format or standardized camt report without the requirement of logging in into the online banking frontend.

We have examples for the sandbox as well as for the production environment. You can view code examples in the dark area to the right, and you can switch the environment of the examples with the tabs in the top right.

# Getting Started

In order to use the online banking WebAPI, the client requires having an active account which allows him to access one or multiple customers depending on the user privileges and contact to customer assignments. The user account is identified by a contact number which also enables him to login into the online banking. In general, the privileges to access accounts and create payment orders are the same for the online banking and the WebAPI.

The client user must create an API-Key (Personal Access Token) which will later be used to identify a client application which uses the WebAPI. The API-Key can be created in the online banking under **Hub > API-Keys**. The client user can define permissions that refer exclusively to the API-Key and set an expiration date. With the API-Key the client application will authenticate on the WebAPI interface.

The client application logs in by sending his API-Key and current password. The API-Key must be created in beforehand by the client user in the online banking (requires TAN).

The server verifies the key, it retrieves the client information, generates a JWT (JSON Web Token) containing user details and permissions that will be used to access the services, and the server also sets the expiration on the JWT. The expiration date of the JWT can be before the expiration date of the API-Key, but can never exceed it. At default it is unlimited.

The server signs and sends the JWT to the client as a response to the initial request with the API-Key. Note that the communication itself is stateless, meaning that once a JWT is acquired, the client application can use the token indefinitely respectively as long as stated in the token or the API-Key is revoked. The JWT is not stored on the server.

The client sends the stored JWT in the authorization header for every following request to the server.

For each request, the server takes the JWT from the authorization header and validates the signature, extracts the user data and permissions. If the JWT cannot be validated or is no longer accepted, the server will send a 401 HTTP code (unauthorized) as response.

If you subsequently have an active Bank Frick account, you can start webAPI with the Online Banking setup.

Currently 3 environments are available

  * Production: <a href="https://onlinebanking.bankfrick.li/" target="_blank" rel="noopener noreferrer">https://onlinebanking.bankfrick.li</a>
  * Test: <a href="https://onlinebankingtest.bankfrick.li/" target="_blank" rel="noopener noreferrer">https://onlinebankingtest.bankfrick.li</a>
  * Sandbox: <a href="https://onlinebankingsandbox.bankfrick.li/" target="_blank" rel="noopener noreferrer">https://onlinebankingsandbox.bankfrick.li</a> (*Note: The data in the sandbox environment is anonymized.*)

The API is available under the following base URLs:

  * Production: `https://olb.bankfrick.li/webapi/v2`
  * Test: `https://olbtest.bankfrick.li/webapi/v2`
  * Sandbox: `https://olbsandbox.bankfrick.li/webapi/v2`

Schemes: https

<aside class="notice">
Between 11:00 p.m. and 4:00 a.m. (GMT+1), daily maintenance is performed in the **test** and **sandbox** environments.
During this period, interruptions of the API service may occur, but the API will not be continuously unavailable.
</aside>

## OpenAPI Specification

Download the OpenAPI specification in your preferred format:

- [OpenAPI JSON](https://raw.githubusercontent.com/bankfrick/webapi-docs/refs/heads/master/source/files/openapi/webapi-openapi.json)
- [OpenAPI YAML](https://raw.githubusercontent.com/bankfrick/webapi-docs/refs/heads/master/source/files/openapi/webapi-openapi.yaml)

## Signatures

Message payloads must be signed by the sender of the message and be verified by the receiver. The signature will be transmitted in the ‘Signature’ header field of the HTTP Request/Response. The signature is a Base64-encoded binary SHA signature of the content of the message-body. The 'algorithm' header parameter is used to specify the digital signature algorithm to use when generating the signature. Valid values for this parameter are [rsa-sha512, rsa-sha384, rsa-sha256]. If ‘algorithm’ is not provided by the client the server will assume rsa-sha512.

**Note:** The server accepts only RSA signatures with PKCS#1 v1.5 Padding. Other padding schemes, such as RSA-PSS, are not supported.

### RSA-Key-Management

The public key of the client must be uploaded in the online banking under **Hub > API-Keys** and assigned to an API-Key. Click "Add RSA-Key", give the public key a unique name, paste the public key into the field "Public Key" and click "Add Key". All uploaded keys are listed under "Your RSA-Keys". The following formats for the public key are accepted:

  * X.509 SubjectPublicKeyInfo (PEM header: BEGIN PUBLIC KEY)

A public/private key pair can be created using various tools, e.g. via openssl command line

`$ openssl genrsa -out private.key 4096`<br>`$ openssl rsa -in private.key -outform PEM -pubout -out public.pem`

Or via Java:

`KeyPairGenerator instance = KeyPairGenerator.getInstance("RSA");`<br>`instance.initialize(4096, secureRandom);`<br>`KeyPair generateKeyPair = instance.generateKeyPair();`

**Note:** Private keys must be stored safely and never shared.

### Sample signing with openssl

`$ openssl dgst –sha512 –sign private.key –out request.body.sha512 request.body`<br>`$ openssl base64 -A –in request.body.sha512 -out request.signature`

### Sample signature verification using openssl

`$ openssl base64 -A –d –in response.signature -out response.body.sha512`<br>`$ openssl dgst –sha512 –verify public.pem –signature response.body.sha512 response.body`

### Sample signing with Java

 `public String getSignature(byte[] body, PrivateKey privateKey) throws Exception {`<br>`Signature privateSignature = Signature.getInstance("SHA512withRSA");`<br>`privateSignature.initSign(privateKey);`<br>`privateSignature.update(body);`<br>`byte[] signature = privateSignature.sign();`<br>`return Base64.getEncoder().encodeToString(signature);`<br>`}`

### Sample signature verification using Java

`public boolean isValid(byte[] body, String signature, PublicKey publicKey) throws Exception {`<br>`Signature publicSignature = Signature.getInstance("SHA512withRSA");`<br>`publicSignature.initVerify(publicKey);`<br>`publicSignature.update(body);`<br>`byte[] signatureBytes = Base64.getDecoder().decode(signature);`<br>`return publicSignature.verify(signatureBytes);`<br>`}`

## Manage API Keys

Now, you are able to generate a personal API-Key for an application which uses the webAPI in the online banking under **Hub > API-Keys**. The API-Key replaces the user contact number for requesting a JWT from the authorization server, however for each further request it is still required that the user account is still active and accessible. If the you lock the account e.g. via the “Lock Password” function or by entering false passwords at the login, all client JWTs will lose access privileges temporarily until the user is unlocked again from an advisor in the backend.

An API-Key is a personalized access token which will be generated once by the server using the settings provided by the contact. The settings describe the name, the RSA-Key, the endpoints (all or custom), the expiration date and the IP whitelist of the access token. The RSA-Key is the client public key which will be used by the server to validate the signature of the messages send by the client. Leave the expiration date empty for an unlimited API-Key. Click "Create API-Key" to generate the key.

A generated access token will be displayed after a successful entered TAN challenge for a limited amount of time. After that, the token cannot be accessed again. You are responsible to save and handle the access key securely. 
Additionally, you can limit the access to the WebAPI of your account to specific IP addresses or subnets with the IP whitelist (one entry per line). For that, the firewall must be configured accordingly so that your IP address is passed to the application server (transparent proxy) in the “X-FORWARDED-FOR” or any other suitable request header field.

The page also shows your existing API-Keys and RSA-Keys. Under "Server Public Key" you can download the public key of the server to verify the signature of the responses.

![Create API-Key](/images/documentation/bank-frick-webapi-api-keys-create.jpg "Create API-Key")

![Add RSA-Key](/images/documentation/bank-frick-webapi-api-keys-add-rsa-key.jpg "Add RSA-Key")

![API-Keys, RSA-Keys and server public key](/images/documentation/bank-frick-webapi-api-keys-overview.jpg "API-Keys, RSA-Keys and server public key")

## Webhooks for Instant Transactions

For our clients that use instant transactions, we offer a new notification mechanism which allows us to inform about
instant transaction events in near real-time.

This new feature is currently only accessible via Rest API. Instructions can be found 
[&rarr; here](#instant-transaction-notification-rules).

Please note: Only instant transaction events can be selected as triggers. 
For other types of transactions, please use the ["classic" webhooks](#getting-started-webhooks-classic) (see below).

## Webhooks Classic

Notification rules are managed in the online banking under **Hub > Notifications**. This page shows an overview of all created and active notification rules. You are able to define notification rules to be informed when a criteria matches, e.g. a charge or credit entry on an account or an executed payment order. New rules can be created with "Create Notification", and edited or deleted at any time. 

You are able to create or edit a notification rule which triggers on the defined event and notifies the user. You can define a rule for a specific customer or account or in a general case for all accounts. 
The notification rule condition is checked by the server in regular intervals and if a rule is fulfilled you are notified once via the selected method until the condition is reset and met again. To receive webhooks, select "via WebHook" under "Notification takes place".

WebHooks allows the user to develop push notifications. These push notifications are simply an HTTP POST that is triggered by the defined action. The notification does contain information about the triggered notification rule but no further critical data. Also a signature of the body is added which can be verified by the server public key. 
The server will send a JSON message containing the relevant information about the rule.

If the message cannot be delivered, e.g. because the client server is not responding, the event will be discarded and not be send again until the notification condition is triggered again. The request is asynchronous meaning the server does not wait for a client response.

![Notifications](/images/documentation/bank-frick-webapi-notifications.jpg "Notifications")

![Add notification rule](/images/documentation/bank-frick-webapi-notifications-add-rule.jpg "Add notification rule")

**Example: rule created or changed**

Creating or changing a notification rule triggers a `creating or changing the rule` notification once, listing every event currently configured on the rule.

> Example

```json
{
  "name" : "Example rule",
  "date" : "2026-09-11T08:06:37.890717500",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "All",
  "events" : [ "executed orders", "not executed orders", "amount going out > 0.00 CHF", "amount coming in > 0.00 CHF", "creating or changing the rule" ]
}
```

**Example: transaction events**

For the transaction-related events (`executed orders`, `not executed orders`, `amount going out`, `amount coming in`), one notification is sent per matching event **and** per account. A single payment order can therefore trigger several notifications, for example:

* An internal transfer between two of your own accounts triggers one `amount going out` notification for the debited account and one `amount coming in` notification for the credited account.
* Once an order is booked, an additional `executed orders` notification is sent for every account it was booked on.

The example below shows all notifications sent by a rule watching account `"All"` for `amount going out`, `amount coming in` and `executed orders`, triggered by one outgoing payment and one internal transfer between the two accounts (`orderId` `9022205`).

The internal transfer produces three notifications:

> Example

```json
{
  "name" : "Example rule",
  "date" : "2026-09-11T08:12:09.700404600",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.840",
  "iban" : "LI03088110012345K000U",
  "transactionNr" : "15138859",
  "orderId" : "9022205",
  "customId" : "mpwW1gp2p3",
  "events" : [ "amount going out > 0.00 CHF" ]
}
```

```json
{
  "name" : "Example rule",
  "date" : "2026-09-11T08:12:09.829228500",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.978",
  "iban" : "LI47088110012345K000E",
  "transactionNr" : "15138859",
  "orderId" : "9022205",
  "customId" : "mpwW1gp2p3",
  "events" : [ "amount coming in > 0.00 CHF" ]
}
```

```json
{
  "name" : "Example rule",
  "date" : "2026-09-11T08:12:10.623681200",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.840",
  "iban" : "LI03088110012345K000U",
  "transactionNr" : "15138859",
  "orderId" : "9022205",
  "customId" : "mpwW1gp2p3",
  "events" : [ "executed orders" ]
}
```

Note that `orderId` `9022205` (the internal transfer) appears three times: once for the debit, once for the credit, and once when the order is booked.

The outgoing payment produces two notifications:

| account | transactionNr | orderId | customId | events |
| ------- | -------------- | ------- | -------- | ------ |
| 0012345/001.000.840 | 15138861 | 9022207 | WeUaYDdaeR | amount going out > 0.00 CHF |
| 0012345/001.000.840 | 15138861 | 9022207 | WeUaYDdaeR | executed orders |

**Example: not executed orders**

The `not executed orders` notification has the same structure for payments initiated in the portal and via the API. `customId` is only present if the payment was created via the API with a `customId`. The notification contains no `transactionNr`, because the payment was not booked.

Portal-initiated payment that was rejected:

> Example

```json
{
  "name" : "Example rule",
  "date" : "2026-11-11T15:37:46.716873600",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.840",
  "iban" : "LI03088110012345K000U",
  "orderId" : "9022210",
  "events" : [ "not executed orders" ]
}
```

API-initiated payment with a `customId` that was rejected:

```json
{
  "name" : "Example rule",
  "date" : "2026-11-11T15:41:12.204518300",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.840",
  "iban" : "LI03088110012345K000U",
  "orderId" : "9022211",
  "customId" : "example-reference",
  "events" : [ "not executed orders" ]
}
```

**Example: several booking entries with the same transactionNr**

One booking can contain several booking entries, for example debit interest and a commission. These entries share the same `transactionNr`. Each entry that matches the rule triggers its own notification, so several notifications can contain the same `transactionNr`. The payload does not contain the `transactionCode` or the amount of the entry.

> Example

```json
{
  "name" : "Example rule",
  "date" : "2026-05-31T13:02:07.836704600",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.978",
  "iban" : "LI47088110012345K000E",
  "transactionNr" : "15138870",
  "events" : [ "amount going out > 0.00 CHF" ]
}
```

```json
{
  "name" : "Example rule",
  "date" : "2026-05-31T13:02:08.503161800",
  "env" : "olbtest.bankfrick.li",
  "contact" : "13579 Max Muster",
  "customer" : "0012345 Max Muster",
  "account" : "0012345/001.000.978",
  "iban" : "LI47088110012345K000E",
  "transactionNr" : "15138870",
  "events" : [ "amount going out > 0.00 CHF" ]
}
```

Do not deduplicate notifications or booking entries only by `transactionNr`. To get the details of each booking entry, use [GET /v2/transactions](#transactions-get) with the `transactionNr` and `status=BOOKED`.

**Properties**

| name | data type | constraints | description |
| ---- | --------- | ----------- | ----------- |
| name | string | required | The name of the notification rule that triggered this notification |
| date | string | required | The date and time the event occurred |
| env | string | required | The environment the event occurred in |
| contact | string | required | Contact number and name of the user who owns the rule |
| customer | string | required | Customer number and name the rule applies to |
| account | string | required | The account the event relates to, in the format `<customer number>/<account number>`. `"All"` for a `creating or changing the rule` notification on a rule that applies to all accounts |
| iban | string | | The IBAN of the account the event relates to. Only present for transaction-related events |
| transactionNr | string | | Transaction number assigned by the core banking system. Several booking entries of one booking can share the same number. Only present for booked transaction-related events |
| orderId | string | | The id of the underlying payment order. Only present if the event relates to a payment order |
| customId | string | | The custom id given to the payment order by the client, if any. Only present if the event relates to a payment order |
| events | array of string | required | The event(s) that triggered this notification. For a `creating or changing the rule` notification this lists every event configured on the rule; for a transaction-related notification exactly one matching event is listed |
