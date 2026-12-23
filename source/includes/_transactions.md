# Transactions

Get the list of payment orders based on the search parameters. The user also requires corresponding read privileges for the customer account.
If a combination of filter parameters are applied, only orders that match all of the conditions are returned.

Here is a brief overview of the transaction state lifecycle:

![Transaction state lifecycle](/images/documentation/bank-frick-transaction-lifecycle.jpg "Transaction state lifecycle")

* **PREPARED**: After a transaction is created via the API, it enters the `PREPARED` state, indicating it is ready for further processing.
* **IN_PROGRESS**: When the transaction is signed, it moves to the `IN_PROGRESS` state, meaning it is being processed.
* **EXECUTED**: If the transaction is successfully processed, it moves to the `EXECUTED` state.
* **BOOKED**: After the transaction is fully processed and finalized by the core banking system, it reaches the `BOOKED` state. `BOOKED` is the final state and it cannot change afterwards.
* **REJECTED**: A transaction can be marked as `REJECTED` if it is deleted by the user or rejected by the bank.
* **EXPIRED**: If the transaction is not signed within seven days, it automatically expires and enters the `EXPIRED` state.
* **DELETED**: If a planned future transaction is deleted by the user before execution, it moves to the `DELETED` state.

## DELETE

`DELETE /v2/transactions`

> Request

```shell--test
DELETE https://olbtest.bankfrick.li/webapi/v2/deleteTransaction
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

                
{
  "orderIds" : [ 20771 ]
}
```

```shell--production
DELETE https://olb.bankfrick.li/webapi/v2/deleteTransaction
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

                
{
  "orderIds" : [ 20771 ]
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...

                
{
  "moreResults" : false,
  "resultSetSize" : 1,
  "transactions" : [ {
    "orderId" : 20771,
    "customId" : "4711",
    "type" : "SEPA",
    "state" : "DELETED",
    "amount" : 1000.00,
    "currency" : "EUR",
    "valuta" : "2018-08-02",
    "valutaIsExecutionDate" : true,
    "express" : false,
    "reference" : "Invoice number 123",
    "purposeOfPayment" : "POGD",
    "debitor" : {
      "accountNumber" : "00012345/001.000.001",
      "iban" : "LI6808811000000001234"
    },
    "creditor" : {
      "name" : "Satoshi Nakamoto",
      "iban" : "DE12500105170648489890",
      "bic" : "INGDDEFFXXX",
      "creditInstitution" : "ING-DiBa GERMANY"
    },
    "creator" : "6789 Max Muster",
    "right" : "Bevollmächtigter kollektiv zu 2",
    "groupPolicy" : "Group intern",
    "approvals" : [ {
      "contact" : "6789 Max Muster"
    } ]
  } ]
}
```

Service to reject or delete not yet executed payment orders. Payment orders that are not yet fully approved and in state PREPARED can be rejected with a tan. Reject payment orders that are not yet fully approved, only payment orders in the PREPARED state and are created by the user can be rejected.

**Request Parameters**

| name | type | description |
| ---- | ---- | ----------- |
| Authorization | header | Bearer \<**token**\> |
| Signature | header | \<**signature**\> |
| algorithm | header | The used signing algorithm, e.g. rsa-sha512 |

**Request Body**

| media type | data type | description |
| ---------- | --------- | ----------- |
| application/json | [DeleteTransaction](#data-types-deletetransaction) (JSON) | The request TAN delete body |

**Response Codes**

| code | condition | type |
| ---- | --------- | ---- |
| 200 | Request successful | [Transactions](#data-types-transactions) (JSON) |

**Response Body**

| media type | data type | description |
| ---------- | --------- | ----------- |
| application/json | [Transactions](#data-types-transactions) (JSON) | No content |

**Response Headers**

| name | description |
| ---- | ----------- |
| signature | \<**signature**\> |
| algorithm | The used signing algorithm, e.g. rsa-sha512 |


## GET

`GET /v2/transactions`

`GET /v2/transactions/{orderId}`

> Request

```shell--test
GET https://olbtest.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
      
...
```

```shell--production
GET https://olb.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
      
...
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...

                
{
  "moreResults" : false,
  "resultSetSize" : 1,
  "transactions" : [ 
    {
      "orderId": 12345,
      "transactionNr": "1234567",
      "serviceType": "SIC",
      "transactionCode": "100 - Transfer account to account",
      "state": "BOOKED",
      "amount": 10060.00,
      "totalAmount": 10060.00,
      "currency": "CHF",
      "valuta": "2020-04-01",
      "bookingDate": "2020-04-01",
      "reference": "Payment to Satoshi Nakamoto",
      "direction": "incoming",
      "purposeOfPayment" : "POGD",
      "debitor": {
        "name": "Michael Tester",
        "iban": "LI6808811000000001234",
        "bic": "BFRILI22XXX",
        "creditInstitution": "Bank Frick and Co. AG"
      },
      "creditor": {
        "name": "Satoshi Nakamoto",
        "iban": "LI6808811000000004321",
        "vban": "LI4608811V0SQYF98VWJU",
        "bic": "BFRILI22XXX",
        "creditInstitution": "Bank Frick and Co. AG"
      }
    }
  ]
}
```

> Response for a SWIFT payment (GET /v2/transactions/{orderId})

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "moreResults" : false,
  "resultSetSize" : 1,
  "transactions" : [
    {
      "orderId" : 123456,
      "customId" : "4711",
      "transactionNr" : "3307350",
      "serviceType" : "SWIFT",
      "transactionCode" : "157 - USD Vergütung - Express",
      "state" : "BOOKED",
      "amount" : -1000.00,
      "totalAmount" : -1000.00,
      "currency" : "USD",
      "valuta" : "2026-07-13",
      "bookingDate" : "2026-07-10",
      "express" : true,
      "reference" : "Some Individual Text",
      "direction" : "outgoing",
      "swiftGpiE2eId" : "19301b09-37d7-4ecb-9fff-7fdfc88482a7",
      "debitor" : {
        "name" : "Max Muster",
        "iban" : "LI08088110102720K000E",
        "bic" : "BFRILI22XXX",
        "creditInstitution" : "Bank Frick AG"
      },
      "creditor" : {
        "name" : "Satoshi Nakamoto",
        "iban" : "LT100101101010010101",
        "bic" : "REVOLT21XXX",
        "creditInstitution" : "REVOLUT PAYMENTS UAB"
      }
    }
  ]
}
```

Get the list of payment orders based on the search parameters. The user also requires corresponding read privileges for the customer account.

If a combination of filter parameters are applied, only orders that match all of the conditions are returned.

Use `GET /v2/transactions/{orderId}` to get one payment order by its orderId.

**Swift GPI reference**

For SWIFT payments, the response contains `swiftGpiE2eId`. This is the Swift GPI end-to-end reference (UETR). Use it to track the payment with the Swift GPI tracker. Both `GET /v2/transactions` and `GET /v2/transactions/{orderId}` return this field.

**Request Parameters**

| name | type | description | default | constraints |
| ---- | ---- | ----------- | ------- | ----------- |
| Authorization | header | Bearer \<**token**\>
| customId | query | (optional) Filter for custom id as it was assigned by the client on transaction creation. When searching for BOOKED transactions, the fromDate filter must be set accordingly, otherwise the query might not return the expected result.
| transactionNr | query | (optional) Filter for transaction number. Only relevant for booked transaction. If a payment order should be addressed, use orderId of the coresponding account path instead.
| firstPosition | query | (optional) Set the position of the first result to retrieve (offset), defaults to 0 | 0 | int |
| fromDate | query | (optional) Starting date of the timespan for which to retrieve the data. The date should be provided in ISO 8601 format: YYYY-MM-DD, defaults to current day minus 30 days.
| iban | query | (optional) Filter for transactions only related to account iban. This iban must relate to an account the user has access to, otherwise the query will return no result.
| maxAmount | query | (optional) Maximum amount for a transaction to appear in the report, this parameter should be URL-Encoded.
| maxResults | query | (optional) Set the maximum number of results to retrieve (row_count), defaults to 100, max. 2500 | 100 | int |
| minAmount | query | (optional) Minimum amount for a transaction to appear in the report, this parameter should be URL-Encoded.
| order | query | (optional) Defines the ordering (by orderId) of the result where order is one of (desc, asc), defaults to asc | asc
| reference | query | (optional) Filter for the reference (transaction information), this parameter should be URL-Encoded.
| searchIban | query | (optional) Filter for the beneficiary account iban.
| searchName | query | (optional) Filter for the beneficiary name, this parameter should be URL-Encoded.
| status | query | (optional) Filter for for transaction status. The status of transactions that where created in the context of online banking can be one of (PREPARED, IN_PROGRESS, DELETED, EXPIRED, EXECUTED, REJECTED, DELETION_REQUESTED). **The status of booked transactions on the account is BOOKED. Note: BOOKED transactions (as known from the camt053 export) can only be queried by setting this filter to BOOKED otherwise only transactions that were created in the context of online banking are returned.**
| toDate | query | (optional) Ending date of the timespan for which to retrieve the data. The date should be provided in ISO 8601 format: YYYY-MM-DD.
| type | query | (optional) Filter for transaction type, expected one of (INTERNAL, BANK_INTERNAL, SEPA, SEPA_INSTANT, FOREIGN, QR_BILL). Only relevant for transactions that were created in the context of online banking. **SEPA_INSTANT** enables near real-time SEPA transfers.

**Several booking entries with the same transactionNr**

One booking can contain several booking entries, for example debit interest and a commission. These entries share the same `transactionNr`. `GET /v2/transactions?transactionNr=...&status=BOOKED` returns each booking entry as a separate object with its own `transactionCode`, `amount` and `totalAmount`. The API does not combine the entries into one object.

> Example: several booking entries with the same transactionNr (shortened)

```json
{
  "moreResults" : false,
  "resultSetSize" : 2,
  "transactions" : [
    {
      "transactionNr": "15138870",
      "transactionCode": "924 - Debit interest",
      "state": "BOOKED",
      "amount": -10.00,
      "totalAmount": -10.00,
      "currency": "EUR",
      "direction": "outgoing"
    },
    {
      "transactionNr": "15138870",
      "transactionCode": "921 - Commission",
      "state": "BOOKED",
      "amount": -2.00,
      "totalAmount": -2.00,
      "currency": "EUR",
      "direction": "outgoing"
    }
  ]
}
```

Do not deduplicate booking entries only by `transactionNr`.

**Response Codes**

| code | condition | type |
| ---- | --------- | ---- |
| 200 | Request successful | [Transactions](#data-types-transactions) (JSON) |

**Response Body**

| media type | data type | description |
| ---------- | --------- | ----------- |
| application/json | [Transactions](#data-types-transactions) (JSON) | No content |

**Response Headers**

| name | description |
| ---- | ----------- |
| signature | \<**signature**\> |
| algorithm | The used signing algorithm, e.g. rsa-sha512 |

## PUT

`PUT /v2/transactions`

> Request

```shell--test 
PUT https://olbtest.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

                
{
  "transactions" : [ {
    "customId" : "A4711",
    "type" : "SEPA",
    "amount" : 1000.00,
    "currency" : "EUR",
    "express" : true,
    "valuta" : "2020-01-03",
    "valutaIsExecutionDate" : true,
    "reference" : "some individual text",
    "purposeOfPayment" : "POGD",
    "charge" : "SHA",
    "debitor" : {
      "iban" : "LI6808811000000001234"
    },
    "creditor" : {
      "name" : "Satoshi Nakamoto",
      "address" : "Street",
      "buildingNumber" : "100",
      "floor" : "3",
      "room" : "12A",
      "postalcode" : "150004",
      "city" : "Berlin",
      "country" : "DE",
      "iban" : "DE12500105170648489890"
    }
  } ]
}
```

```shell--production
PUT https://olb.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

                
{
  "transactions" : [ {
    "customId" : "A4711",
    "type" : "SEPA",
    "amount" : 1000.00,
    "currency" : "EUR",
    "express" : true,
    "valuta" : "2020-01-03",
    "valutaIsExecutionDate" : true,
    "reference" : "some individual text",
    "purposeOfPayment" : "POGD",
    "charge" : "SHA",
    "debitor" : {
      "iban" : "LI6808811000000001234"
    },
    "creditor" : {
      "name" : "Satoshi Nakamoto",
      "address" : "Street",
      "buildingNumber" : "100",
      "floor" : "3",
      "room" : "12A",
      "postalcode" : "150004",
      "city" : "Berlin",
      "country" : "DE",
      "iban" : "DE12500105170648489890"
    }
  } ]
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...

                
{
  "moreResults" : false,
  "resultSetSize" : 1,
  "transactions" : [ {
    "orderId" : 20771,
    "customId" : "A4711",
    "type" : "SEPA",
    "state" : "PREPARED",
    "amount" : 1000.00,
    "currency" : "EUR",
    "valuta" : "2020-01-03",
    "valutaIsExecutionDate" : true,
    "express" : false,
    "reference" : "some individual text",
    "purposeOfPayment" : "POGD",
    "debitor" : {
      "accountNumber" : "00012345/001.000.001",
      "iban" : "LI6808811000000001234"
    },
    "creditor" : {
      "name" : "Satoshi Nakamoto",
      "address" : "Street",
      "buildingNumber" : "100",
      "floor" : "3",
      "room" : "12A",
      "postalcode" : "150004",
      "city" : "Berlin",
      "country" : "DE",
      "iban" : "DE12500105170648489890",
      "bic" : "INGDDEFFXXX",
      "creditInstitution" : "ING-DiBa GERMANY"
    },
    "creator" : "6789 Max Muster",
    "createDate" : "2020-01-03T08:00:22",
    "right" : "Bevollmächtigter kollektiv zu 2",
    "groupPolicy" : "No constraint",
    "quorum" : 1
  } ]
}
```

Create new payment orders similar to the create payment order dialogs within the online banking frontend. The required fields and field validation for each payment order depends on the order type. The frontend dialog and pain001 mapping rules apply for field validation. New payment orders can only be created for accounts with proper write privileges for the customers account. Created payment orders will be added to the system in the PREPARED state and can be approved using the “signTransaction” methods. The application must assign an idempotent customId to allow the system to identify duplicate requests. The server will then assign a unique orderId which is used to identify the transaction later for approval or deletion.

<aside class="notice">For external payments (all types except <code>INTERNAL</code>, <code>BANK_INTERNAL</code> and <code>QR_BILL</code>), the creditor address fields <code>name</code>, <code>address</code>, <code>postalcode</code>, <code>city</code> and <code>country</code> are mandatory. Optional structured address fields: <code>buildingNumber</code>, <code>floor</code>, <code>room</code>. The field <code>country</code> must be provided as <strong>ISO 3166-1 alpha-2</strong> country code (e.g. <code>DE</code>). See <a href="#data-types-transactioncreditoraccount">TransactionCreditorAccount</a>.</aside>

**Request Parameters**

| name | type | description | default | constraints |
| ---- | ---- | ----------- | ------- | ----------- |
| Authorization | header | Bearer \<**token**\>
| Signature | header | \<**signature**\> |
| algorithm | header | The used signing algorithm, e.g. rsa-sha512
| test | query | (optional) When given as true, the system validates the input and tries to process it but does not perform the final creation of the orders. Does not check for unique customIds. | false | boolean |

**Request Body**

| media type | data type | description |
| ---------- | --------- | ----------- |
| application/json | [CreateTransaction](#data-types-createtransaction) (JSON) | The request TAN delete body |

**Response Codes**

| code | condition | type |
| ---- | --------- | ---- |
| 200 | Request successful | [Transactions](#data-types-transactions) (JSON) |
| 201 | Transactions created successfully | [Transactions](#data-types-transactions) (JSON) |

**Response Body**

| media type | data type | description |
| ---------- | --------- | ----------- |
| application/json | [Transactions](#data-types-transactions) (JSON) | No content |

**Response Headers**

| name | description |
| ---- | ----------- |
| signature | \<**signature**\> |
| algorithm | The used signing algorithm, e.g. rsa-sha512 |

## SEPA Instant

The transaction type **SEPA_INSTANT** enables near real-time SEPA transfers. The behaviour and validation are largely aligned with type [SEPA](#data-types-type); the following differences apply.

**Request (PUT) – differences from SEPA**

The following keys must **not** be sent for `type: "SEPA_INSTANT"` and are treated as unknown (validation error if sent):

- `express`
- `valuta`
- `valutaIsExecutionDate`
- `charge`
- `purposeOfPayment`

The server sets `valutaIsExecutionDate` to `true` and `charge` to `SHA` automatically.

> Request

```shell--test
PUT https://olbtest.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

{
    "transactions" : [ {
        "customId" : "A4711",
        "type" : "SEPA_INSTANT",
        "amount" : 1000.00,
        "currency" : "EUR",
        "reference" : "some individual text",
        "correspondence": true,
        "orderingCustomer": {
            "name": "Max Muster",
            "address": "Street 100",
            "postalcode": "101000",
            "city": "Berlin",
            "country": "DE"
        },
        "debitor" : {
            "iban" : "LI680881100000000123E"
        },
        "creditor" : {
            "name" : "Satoshi Nakamoto",
            "address": "Bahnhofstrasse",
            "buildingNumber": "1",
            "floor": "2",
            "room": "14",
            "postalcode": "39576",
            "city": "Stendal",
            "country": "DE",
            "iban" : "DE12500105170648489890"
        }
    } ]
}
```

```shell--production
PUT https://olb.bankfrick.li/webapi/v2/transactions
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...

{
    "transactions" : [ {
        "customId" : "A4711",
        "type" : "SEPA_INSTANT",
        "amount" : 1000.00,
        "currency" : "EUR",
        "reference" : "some individual text",
        "correspondence": true,
        "orderingCustomer": {
            "name": "Max Muster",
            "address": "Street 100",
            "postalcode": "101000",
            "city": "Berlin",
            "country": "DE"
        },
        "debitor" : {
            "iban" : "LI680881100000000123E"
        },
        "creditor" : {
            "name" : "Satoshi Nakamoto",
            "address": "Bahnhofstrasse",
            "buildingNumber": "1",
            "floor": "2",
            "room": "14",
            "postalcode": "39576",
            "city": "Stendal",
            "country": "DE",
            "iban" : "DE12500105170648489890"
        }
    } ]
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...

{
    "moreResults": false,
    "resultSetSize": 1,
    "transactions": [
        {
            "orderId": 53567,
            "customId": "A4711",
            "type": "SEPA_INSTANT",
            "state": "PREPARED",
            "amount": 1000.00,
            "currency": "EUR",
            "valuta": "2025-09-11",
            "valutaIsExecutionDate": true,
            "express": false,
            "reference": "some individual text",
            "charge": "SHA",
            "correspondence": true,
            "direction": "outgoing",
            "orderingCustomer": {
                "name": "Max Muster",
                "address": "Street 100",
                "postalcode": "101000",
                "city": "Berlin",
                "country": "DE"
            },
            "debitor": {
                "accountNumber": "0123456/001.000.978",
                "name": "Max Mustermann",
                "iban": "LI680881100000000123E"
            },
            "creditor": {
                "name" : "Satoshi Nakamoto",
                "address": "Bahnhofstrasse",
                "buildingNumber": "1",
                "floor": "2",
                "room": "14",
                "postalcode": "39576",
                "city": "Stendal",
                "country": "DE",
                "iban" : "DE12500105170648489890",
                "bic": "DRESDEFF200",
                "creditInstitution": "COMMERZBANK AG (FORMERLY DRESDNER BANK AG)"
            },
            "creator": "10751 Max Mustermann",
            "createDate": "2025-09-11T11:52:13",
            "right": "73 - Bevollmächtigter einzeln",
            "groupPolicy": "No constraint",
            "quorum": 1
        }
    ]
}
```

**Validations for type SEPA_INSTANT**

| name | data type | constraints | comment |
| ---- | --------- | ----------- | ------- |
| customId | string | required, max size: 50, min size: 0 | As type SEPA |
| type | string | required | `"SEPA_INSTANT"` |
| amount | number | required, min: 0.01, max digits: 12 (integer), 2 (fraction) | As type SEPA |
| currency | string | required, max size: 3, min size: 0 | **Only `"EUR"` allowed** |
| reference | string | max size: 140, min size: 0 | As type SEPA |
| correspondence | boolean | | As type SEPA |
| orderingCustomer | object | | As type SEPA |
| debitor | object | required | As type SEPA; **only EUR accounts** allowed |
| creditor | object | required | As type SEPA; **IBAN only - Bank Frick IBANs are not allowed**. Creditor address fields follow the same mandate as [TransactionCreditorAccount](#data-types-transactioncreditoraccount). |
