# Named Virtual IBANs

<aside class="notice">Please coordinate your onboarding for Named Virtual IBANs with your Bank Frick contact.</aside>

A Named Virtual IBAN (Named VBAN) is a virtual IBAN permanently tied to one **end customer** which is a natural
person or a legal entity that your company holds the relationship with. Incoming payments to a Named VBAN can
therefore be formally addressed to that end customer (Me-to-Me deposits) and are routed to the reference account stored on the VBAN.

Named VBANs live in their own endpoint tree under `/named-virtual-ibans` and use their own end customer records
under `/end-customers`. The existing [Virtual IBAN](#virtual-iban) endpoints are unchanged and continue to serve
VBANs only.

|                       | VBAN                                                | Named VBAN                                                             |
|-----------------------|-----------------------------------------------------|------------------------------------------------------------------------|
| Identity of the party | optional free-text `name` and `address` on the VBAN | mandatory `endCustomer` record with the regulatorily required data set |
| Endpoints             | `/virtual-ibans`                                    | `/named-virtual-ibans`, `/end-customers`                               |

## Base URL and authentication

The Named VBAN API is part of the VBAN API and uses the same base URL and the same authentication as the
existing VBAN endpoints.

Users need to be authenticated using the [authorize](#authorize) endpoint of the web API with scope `account`; the
returned JWT is sent in the `Authorization` header. Request payloads must be signed and responses are signed, exactly
as described under [Signatures](#getting-started-signatures).

Creating and approving end customers and Named VBANs requires signing permissions:

* **End-customer** writes are evaluated against the signing rules of the Bank Frick customer the record is created
  under. Account restrictions do not apply, because an end customer is not bound to a single account.
* **Named VBAN** writes are evaluated against the signing rules of the reference account, exactly as for VBANs.

## Concepts

### End customer

An end customer is created once and can then be reused for several Named VBANs — for example one Named VBAN per
currency, each on the matching reference account. End customers are scoped to one Bank Frick customer number.
Creating the same end customer for two different customer numbers requires two separate end customer records.

An end customer is addressed by the `id` that Bank Frick issues on creation. The id is immutable, and it is the only
way to reference the record in write requests. In addition, you may store your own identifier in the optional
`externalReference` field; it is stored verbatim, returned on every read.

An end customer is created in state `PREPARED` and becomes `APPROVED` once your signing rules are satisfied.
This automatically triggers a screening process in the background.
Successful clearance transitions the end customer to the `ACTIVE` state with a `screeningStatus` of `VERIFIED`.
Only an `ACTIVE` end customer can be linked to a Named VBAN.
As result of the initial screening, or a later re-screening, the end customer's `screeningStatus` may change to `SUSPENDED`.
In this case, the end customer becomes `DEACTIVATED` for good, see
[Periodic screening and automatic deactivation](#named-virtual-ibans-lifecycle-periodic-screening-and-automatic-deactivation).

### Named VBAN

A Named VBAN carries no `name` and no `address` of its own, since these attributes belong to the linked
end customer.
The name that incoming payments are matched against is the end customer's `matchingName`:

* natural person: `firstName` followed by `lastName`, without `middleNames`
* legal entity: `companyName`

The Bank Frick customer number of a Named VBAN is derived from the reference account and checked against the
end customer's own customer number. A Named VBAN and its end customer must belong to the same Bank Frick customer.

States are the same as for VBANs: `PREPARED` → `ACTIVE` → `DEACTIVATION_REQUESTED` → `DEACTIVATED`.
In addition, a Named VBAN is deactivated together with its end customer, whatever state it is in.

### Every modification requires both the VBAN and the end customer as input

Each Named VBAN modification request, e.g. activation approval, deactivation, deactivation approval, carries **both**
the `vban` and the `endCustomerId`, and is rejected unless the two match the stored values.
This way, each approver confirms explicitly *which end customer* a Named VBAN should be linked to.

### The two endpoint trees are disjoint

Every VBAN appears in exactly one place:

* `GET /virtual-ibans` returns VBANs only; `GET /named-virtual-ibans` returns Named VBANs only.
* The `/virtual-ibans` write and single-read endpoints reject a Named VBAN, and the `/named-virtual-ibans` endpoints
  reject any VBAN that is not a Named VBAN.

If you need your full inventory, call both lists.
Detailed end customer information beyond the summary provided by `GET /named-virtual-ibans` needs to be queried
separately via `GET /end-customers` or `GET /end-customers/{endCustomerId}`.

## Lifecycle

### Initial creation of end customer and linked Named VBAN

1. **Create the end customer** — `POST /end-customers/natural-persons` or `POST /end-customers/legal-entities`.
   State `PREPARED`, `id` returned.
2. **Approve the end customer** — `PUT /end-customers/approvals`, once per required signature. State becomes
   `APPROVED` and the screening process is initiated.
3. **Wait for activation** — upon successful clearance, `screeningStatus` changes to `VERIFIED`, and state becomes `ACTIVE`.
   This may take a while, especially if manual review is required.
   If the screening is declined, `screeningStatus` changes to `SUSPENDED`, and state becomes `DEACTIVATED` instead.
4. **Create the Named VBAN** — `POST /named-virtual-ibans` with the reference account and the end customer id.
   State `PREPARED`, the VBAN is returned.
5. **Approve the Named VBAN** — `PUT /named-virtual-ibans/activations/approvals` with `vban` and `endCustomerId`,
   once per required signature. State becomes `ACTIVE` and the VBAN accepts incoming payments.
6. **Deactivate when no longer needed** — `PUT /named-virtual-ibans/deactivations`, followed by
   `PUT /named-virtual-ibans/deactivations/approvals` where the signing rule requires it.

An end customer whose Named VBANs are all deactivated is not automatically deactivated.
Unless otherwise deactivated, it simply remains available and can be reused for new Named VBANs.

### Periodic screening and automatic deactivation

On an ongoing basis, all active end customers are re-screened.
In case of a confirmed hit, the following steps are performed:

1. End customer is deactivated.
2. All linked Named VBANs are deactivated.

As soon as a Named VBAN or its linked end customer has state `DEACTIVATED`, incoming payments will be rejected.
New Named VBANs can no longer be created for a deactivated end customer.

Deactivations are final. Neither Named VBANs nor end customers can be reactivated.

Hint: To periodically check for deactivated end customers or deactivated Named VBANs, filter `GET /end-customers` by `state=DEACTIVATED` and `lastModifiedAfter`, see example.

> Request — end customers deactivated since the last check

```shell--test
GET https://api-test.bankfrick.li/vban/end-customers?state=DEACTIVATED&lastModifiedAfter=2026-11-01T00:00:00Z
Accept: application/json
Authorization: ...
```

```shell--production
GET https://api.bankfrick.li/vban/end-customers?state=DEACTIVATED&lastModifiedAfter=2026-11-01T00:00:00Z
Accept: application/json
Authorization: ...
```

> Response — end customers deactivated since the last check

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "endCustomers" : [
    {
      "id" : "0198f3c2-6b71-7c42-8ade-91b2c3d4e5f6",
      "type" : "LEGAL_ENTITY",
      "customerNumber" : "1234567",
      "externalReference" : "customer-5678efg",
      "matchingName" : "Muster Trading AG",
      "companyName" : "Muster Trading AG",
      "legalForm" : "Aktiengesellschaft",
      "tradeName" : "Muster Trading",
      "address" : {
        "StrtNm" : "Landstrasse",
        "BldgNb" : "14",
        "PstCd" : "9490",
        "TwnNm" : "Vaduz",
        "Ctry" : "LI"
      },
      "incorporationDate" : "2011-06-14",
      "principalPlaceOfBusiness" : "Vaduz, Liechtenstein",
      "incorporationCountry" : "LI",
      "commercialRegisterEntry" : {
        "place" : "Vaduz",
        "date" : "2011-06-20"
      },
      "registrationNumber" : "FL-0002.345.678-9",
      "taxIdentificationNumber" : "0987654321",
      "legalEntityIdentifier" : "529900MUSTER00000012",
      "legalRepresentatives" : [ {
        "type" : "NATURAL_PERSON",
        "firstName" : "Andrea",
        "middleNames" : "Sofia",
        "lastName" : "Beispiel"
      }, {
        "type" : "NATURAL_PERSON",
        "firstName" : "Jonas",
        "lastName" : "Muster"
      } ],
      "nomineeShareholders" : [ {
        "type" : "LEGAL_ENTITY",
        "companyName" : "Beispiel Treuhand AG"
      } ],
      "nomineeDirectors" : [ ],
      "state" : "DEACTIVATED",
      "screeningStatus" : "SUSPENDED",
      "activationApprovals" : [
        {
          "contactNumber" : 6789,
          "signatureType" : "INDIVIDUAL",
          "signatureGroup" : 1,
          "createdBy" : "Contact 6789",
          "createdAt" : "2026-08-27T09:22:10.336Z"
        }
      ],
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:16:05.774Z",
      "lastModifiedBy" : "Service",
      "lastModifiedAt" : "2026-11-03T14:05:19.384Z"
    }
  ],
  "pagination" : {
    "pageIndex" : 0,
    "pageSize" : 100,
    "totalCount" : 1,
    "hasMore" : false
  }
}
```

## End customer data set

The required data set differs by type.

**Natural person** — `POST /end-customers/natural-persons`

| field                   | required | description                                                                                                                                      |
|-------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| customerNumber          | yes      | The Bank Frick customer number this end customer belongs to (7 characters).                                                                      |
| firstName               | yes      | Given name(s), max. 255 characters.                                                                                                              |
| middleNames             | no       | Middle name(s), separated by spaces, max. 255 characters. Should be provided where available.                                                    |
| lastName                | yes      | Family name(s), max. 255 characters.                                                                                                             |
| preferredName           | no       | Preferred or commonly used name or alias, max. 255 characters. Should be provided where available.                                               |
| dateOfBirth             | yes      | ISO 8601 date, e.g. `1984-03-27`.                                                                                                                |
| countryOfBirth          | yes      | Country where the individual was born, as ISO 3166-1 alpha-2 country code.                                                                       |
| placeOfBirth            | no       | City, town, municipality, county, or other available information specifying the individual's place of birth. Should be provided where available. |
| address                 | yes      | Residential address, see [Address format](#named-virtual-ibans-address-format).                                                                  |
| nationalities           | yes      | All nationalities of the individual, as ISO 3166-1 alpha-2 country codes. At least one entry, max. 10.                                           |
| taxIdentificationNumber | no       | Tax identification number assigned to the individual, max. 50 characters. Should be provided where available.                                    |
| externalReference       | no       | Your own identifier, max. 255 characters.                                                                                                        |

**Legal entity** — `POST /end-customers/legal-entities`

| field                    | required | description                                                                                                                                                            |
|--------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| customerNumber           | yes      | The Bank Frick customer number this end customer belongs to (7 characters).                                                                                            |
| companyName              | yes      | Name or company name, max. 255 characters.                                                                                                                             |
| legalForm                | yes      | Legal form, max. 255 characters.                                                                                                                                       |
| tradeName                | no       | Name under which the legal entity conducts business, if different from the company name, max. 255 characters. Should be provided where available.                      |
| address                  | yes      | Registered address, see [Address format](#named-virtual-ibans-address-format).                                                                                         |
| incorporationDate        | yes      | ISO 8601 date.                                                                                                                                                         |
| principalPlaceOfBusiness | no       | Primary location where the entity conducts its business activities, if different from the registered address, max. 255 characters. Should be provided where available. |
| incorporationCountry     | no       | Country in which the business was incorporated, if different from the registered address, as ISO 3166-1 alpha-2 country code. Should be provided where available.      |
| commercialRegisterEntry  | no       | `place` and `date` of the commercial-register entry, where applicable.                                                                                                 |
| registrationNumber       | no       | Official number assigned to the entity by the relevant register, max. 50 characters. Should be provided where available.                                               |
| taxIdentificationNumber  | no       | Tax identification number assigned to the legal entity, max. 50 characters. Should be provided where available.                                                        |
| legalEntityIdentifier    | no       | Legal Entity Identifier (LEI) or any available equivalent official identifier, max. 50 characters. Should be provided where available.                                 |
| legalRepresentatives     | yes      | Legal representatives (management body), each a natural person or a legal entity, see below. At least one entry, max. 50.                                              |
| nomineeShareholders      | no       | Individuals or entities acting as nominee shareholders, see below. Max. 50 entries. Should be provided where available.                                                |
| nomineeDirectors         | no       | Individuals or entities acting as nominee directors, see below. Max. 50 entries. Should be provided where available.                                                   |
| externalReference        | no       | Your own identifier, max. 255 characters.                                                                                                                              |

**Entries of `legalRepresentatives`, `nomineeShareholders` and `nomineeDirectors`**

Each entry is either a natural person or a legal entity, told apart by `type`. An entry carries only the fields of
its type; a field of the other type is rejected.

| field       | required       | description                                                                                                        |
|-------------|----------------|--------------------------------------------------------------------------------------------------------------------|
| type        | yes            | `NATURAL_PERSON` or `LEGAL_ENTITY`.                                                                                |
| firstName   | natural person | Given name(s), max. 255 characters.                                                                                |
| middleNames | no             | Middle name(s), separated by spaces, max. 255 characters. Natural person only. Should be provided where available. |
| lastName    | natural person | Family name(s), max. 255 characters.                                                                               |
| companyName | legal entity   | Name or company name, max. 255 characters.                                                                         |

## Address format

End-customer addresses use an ISO 20022 structure. The town name (`TwnNm`) and the country (`Ctry`) are
required, every other element is optional. The most relevant elements are:

| element                       | description                                                                                                     |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------|
| StrtNm                        | Street name, max. 140 characters.                                                                               |
| BldgNb                        | Building number, max. 16 characters.                                                                            |
| BldgNm                        | Building name, max. 140 characters.                                                                             |
| Flr                           | Floor, max. 70 characters.                                                                                      |
| Room                          | Room, max. 70 characters.                                                                                       |
| PstBx                         | Post box, max. 16 characters.                                                                                   |
| PstCd                         | Postal code, max. 16 characters.                                                                                |
| TwnNm                         | Town / city name, max. 140 characters.                                                                          |
| TwnLctnNm                     | Town location name, max. 140 characters.                                                                        |
| DstrctNm                      | District name, max. 140 characters.                                                                             |
| CtrySubDvsn                   | Country subdivision, max. 35 characters.                                                                        |
| Ctry                          | ISO 3166-1 alpha-2 country code.                                                                                |
| AdrLine                       | Address lines, for data that cannot be mapped to the elements above, max. 7 entries of max. 70 characters each. |
| CareOf, Dept, SubDept, UnitNb | Further optional qualifiers.                                                                                    |

<aside class="notice">Note: postal code, street name, post box, building number and apartment number should be provided where available. End-customer data is stored exactly as you send it. We only validate formal constraints, but we do not verify the content, normalise or reformat it, since the KYC responsibility for your end customers remains with you.</aside>

## Create an end customer

Each type has its own endpoint: `POST /end-customers/natural-persons` and
`POST /end-customers/legal-entities`. Both take the data set described above, return the created record with its
`id` and `"state" : "PREPARED"`, and require an approval before the end customer can be linked to a Named VBAN.

> Request — natural person

```shell--test
POST https://api-test.bankfrick.li/vban/end-customers/natural-persons
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "customerNumber" : "1234567",
  "externalReference" : "customer-1234abc",
  "firstName" : "Nikita",
  "middleNames" : "Maria",
  "lastName" : "Muster",
  "preferredName" : "Niki",
  "dateOfBirth" : "1984-03-27",
  "countryOfBirth" : "AT",
  "placeOfBirth" : "Innsbruck",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "nationalities" : [ "AT", "LI" ],
  "taxIdentificationNumber" : "1234567890"
}
```

```shell--production
POST https://api.bankfrick.li/vban/end-customers/natural-persons
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "customerNumber" : "1234567",
  "externalReference" : "customer-1234abc",
  "firstName" : "Nikita",
  "middleNames" : "Maria",
  "lastName" : "Muster",
  "preferredName" : "Niki",
  "dateOfBirth" : "1984-03-27",
  "countryOfBirth" : "AT",
  "placeOfBirth" : "Innsbruck",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "nationalities" : [ "AT", "LI" ],
  "taxIdentificationNumber" : "1234567890"
}
```

> Response — natural person

```shell
HTTP/1.1 201 CREATED
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
  "type" : "NATURAL_PERSON",
  "customerNumber" : "1234567",
  "externalReference" : "customer-1234abc",
  "matchingName" : "Nikita Muster",
  "firstName" : "Nikita",
  "middleNames" : "Maria",
  "lastName" : "Muster",
  "preferredName" : "Niki",
  "dateOfBirth" : "1984-03-27",
  "countryOfBirth" : "AT",
  "placeOfBirth" : "Innsbruck",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "nationalities" : [ "AT", "LI" ],
  "taxIdentificationNumber" : "1234567890",
  "state" : "PREPARED",
  "screeningStatus" : "PENDING",
  "activationApprovals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:14:22.531Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T09:14:22.531Z"
}
```

> Request — legal entity

```shell--test
POST https://api-test.bankfrick.li/vban/end-customers/legal-entities
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "customerNumber" : "1234567",
  "externalReference" : "customer-5678efg",
  "companyName" : "Muster Trading AG",
  "legalForm" : "Aktiengesellschaft",
  "tradeName" : "Muster Trading",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "incorporationDate" : "2011-06-14",
  "principalPlaceOfBusiness" : "Vaduz, Liechtenstein",
  "incorporationCountry" : "LI",
  "commercialRegisterEntry" : {
    "place" : "Vaduz",
    "date" : "2011-06-20"
  },
  "registrationNumber" : "FL-0002.345.678-9",
  "taxIdentificationNumber" : "0987654321",
  "legalEntityIdentifier" : "529900MUSTER00000012",
  "legalRepresentatives" : [ {
    "type" : "NATURAL_PERSON",
    "firstName" : "Andrea",
    "middleNames" : "Sofia",
    "lastName" : "Beispiel"
  }, {
    "type" : "NATURAL_PERSON",
    "firstName" : "Jonas",
    "lastName" : "Muster"
  } ],
  "nomineeShareholders" : [ {
    "type" : "LEGAL_ENTITY",
    "companyName" : "Beispiel Treuhand AG"
  } ]
}
```

```shell--production
POST https://api.bankfrick.li/vban/end-customers/legal-entities
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "customerNumber" : "1234567",
  "externalReference" : "customer-5678efg",
  "companyName" : "Muster Trading AG",
  "legalForm" : "Aktiengesellschaft",
  "tradeName" : "Muster Trading",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "incorporationDate" : "2011-06-14",
  "principalPlaceOfBusiness" : "Vaduz, Liechtenstein",
  "incorporationCountry" : "LI",
  "commercialRegisterEntry" : {
    "place" : "Vaduz",
    "date" : "2011-06-20"
  },
  "registrationNumber" : "FL-0002.345.678-9",
  "taxIdentificationNumber" : "0987654321",
  "legalEntityIdentifier" : "529900MUSTER00000012",
  "legalRepresentatives" : [ {
    "type" : "NATURAL_PERSON",
    "firstName" : "Andrea",
    "middleNames" : "Sofia",
    "lastName" : "Beispiel"
  }, {
    "type" : "NATURAL_PERSON",
    "firstName" : "Jonas",
    "lastName" : "Muster"
  } ],
  "nomineeShareholders" : [ {
    "type" : "LEGAL_ENTITY",
    "companyName" : "Beispiel Treuhand AG"
  } ]
}
```

> Response — legal entity

```shell
HTTP/1.1 201 CREATED
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "id" : "0198f3c2-6b71-7c42-8ade-91b2c3d4e5f6",
  "type" : "LEGAL_ENTITY",
  "customerNumber" : "1234567",
  "externalReference" : "customer-5678efg",
  "matchingName" : "Muster Trading AG",
  "companyName" : "Muster Trading AG",
  "legalForm" : "Aktiengesellschaft",
  "tradeName" : "Muster Trading",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "incorporationDate" : "2011-06-14",
  "principalPlaceOfBusiness" : "Vaduz, Liechtenstein",
  "incorporationCountry" : "LI",
  "commercialRegisterEntry" : {
    "place" : "Vaduz",
    "date" : "2011-06-20"
  },
  "registrationNumber" : "FL-0002.345.678-9",
  "taxIdentificationNumber" : "0987654321",
  "legalEntityIdentifier" : "529900MUSTER00000012",
  "legalRepresentatives" : [ {
    "type" : "NATURAL_PERSON",
    "firstName" : "Andrea",
    "middleNames" : "Sofia",
    "lastName" : "Beispiel"
  }, {
    "type" : "NATURAL_PERSON",
    "firstName" : "Jonas",
    "lastName" : "Muster"
  } ],
  "nomineeShareholders" : [ {
    "type" : "LEGAL_ENTITY",
    "companyName" : "Beispiel Treuhand AG"
  } ],
  "nomineeDirectors" : [ ],
  "state" : "PREPARED",
  "screeningStatus" : "PENDING",
  "activationApprovals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:16:05.774Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T09:16:05.774Z"
}
```

## Approve an end customer

An end customer must be approved and cleared by screening before a Named VBAN can be linked to it.
Repeat the call using suitable contacts until the signing rule is satisfied.

> Request

```shell--test
PUT https://api-test.bankfrick.li/vban/end-customers/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

```shell--production
PUT https://api.bankfrick.li/vban/end-customers/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
  "type" : "NATURAL_PERSON",
  "customerNumber" : "1234567",
  "externalReference" : "customer-1234abc",
  "matchingName" : "Nikita Muster",
  "firstName" : "Nikita",
  "middleNames" : "Maria",
  "lastName" : "Muster",
  "preferredName" : "Niki",
  "dateOfBirth" : "1984-03-27",
  "countryOfBirth" : "AT",
  "placeOfBirth" : "Innsbruck",
  "address" : {
    "StrtNm" : "Landstrasse",
    "BldgNb" : "14",
    "PstCd" : "9490",
    "TwnNm" : "Vaduz",
    "Ctry" : "LI"
  },
  "nationalities" : [ "AT", "LI" ],
  "taxIdentificationNumber" : "1234567890",
  "state" : "APPROVED",
  "screeningStatus" : "PENDING",
  "activationApprovals" : [
    {
      "contactNumber" : 6789,
      "signatureType" : "INDIVIDUAL",
      "signatureGroup" : 1,
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:20:41.108Z"
    }
  ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:14:22.531Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T09:20:41.108Z"
}
```

## Read and list end customers

`GET /end-customers/{endCustomerId}` returns one full record. `GET /end-customers` returns your end customer
records, paginated with `pageIndex` and `pageSize` (default 100, maximum 1000) and the same `pagination` envelope
as, e.g., the VBAN list.

Filters: `type`, `state`, `externalReference` and `lastModifiedAfter`. Results are ordered newest first and are
limited to the Bank Frick customers you are authorised for.

> Request

```shell--test
GET https://api-test.bankfrick.li/vban/end-customers?type=NATURAL_PERSON&state=ACTIVE&pageSize=10
Accept: application/json
Authorization: ...
```

```shell--production
GET https://api.bankfrick.li/vban/end-customers?type=NATURAL_PERSON&state=ACTIVE&pageSize=10
Accept: application/json
Authorization: ...
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "endCustomers" : [
    {
      "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
      "type" : "NATURAL_PERSON",
      "customerNumber" : "1234567",
      "externalReference" : "customer-1234abc",
      "matchingName" : "Nikita Muster",
      "firstName" : "Nikita",
      "middleNames" : "Maria",
      "lastName" : "Muster",
      "preferredName" : "Niki",
      "dateOfBirth" : "1984-03-27",
      "countryOfBirth" : "AT",
      "placeOfBirth" : "Innsbruck",
      "address" : {
        "StrtNm" : "Landstrasse",
        "BldgNb" : "14",
        "PstCd" : "9490",
        "TwnNm" : "Vaduz",
        "Ctry" : "LI"
      },
      "nationalities" : [ "AT", "LI" ],
      "taxIdentificationNumber" : "1234567890",
      "state" : "ACTIVE",
      "screeningStatus" : "VERIFIED",
      "activationApprovals" : [
        {
          "contactNumber" : 6789,
          "signatureType" : "INDIVIDUAL",
          "signatureGroup" : 1,
          "createdBy" : "Contact 6789",
          "createdAt" : "2026-08-27T09:20:41.108Z"
        }
      ],
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:14:22.531Z",
      "lastModifiedBy" : "Service",
      "lastModifiedAt" : "2026-08-27T09:20:44.207Z"
    }
  ],
  "pagination" : {
    "pageIndex" : 0,
    "pageSize" : 10,
    "totalCount" : 1,
    "hasMore" : false
  }
}
```

## Create a Named VBAN

Requires an `ACTIVE` end customer and a reference account of the same Bank Frick customer. Neither `name` nor
`address` nor `customerNumber` may be sent — none of the three is the caller's to state.

> Request

```shell--test
POST https://api-test.bankfrick.li/vban/named-virtual-ibans
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "referenceAccountIban" : "LI4408811MAINACCOUNT1",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
  "description" : "EUR deposits Nikita Muster"
}
```

```shell--production
POST https://api.bankfrick.li/vban/named-virtual-ibans
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "referenceAccountIban" : "LI4408811MAINACCOUNT1",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
  "description" : "EUR deposits Nikita Muster"
}
```

> Response

```shell
HTTP/1.1 201 CREATED
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "referenceAccountIban" : "LI4408811MAINACCOUNT1",
  "customerNumber" : "1234567",
  "description" : "EUR deposits Nikita Muster",
  "state" : "PREPARED",
  "endCustomer" : {
    "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
    "type" : "NATURAL_PERSON",
    "customerNumber" : "1234567",
    "externalReference" : "customer-1234abc",
    "matchingName" : "Nikita Muster",
    "firstName" : "Nikita",
    "middleNames" : "Maria",
    "lastName" : "Muster",
    "preferredName" : "Niki",
    "dateOfBirth" : "1984-03-27",
    "countryOfBirth" : "AT",
    "placeOfBirth" : "Innsbruck",
    "address" : {
      "StrtNm" : "Landstrasse",
      "BldgNb" : "14",
      "PstCd" : "9490",
      "TwnNm" : "Vaduz",
      "Ctry" : "LI"
    },
    "nationalities" : [ "AT", "LI" ],
    "taxIdentificationNumber" : "1234567890",
    "state" : "ACTIVE",
    "screeningStatus" : "VERIFIED",
    "activationApprovals" : [
      {
        "contactNumber" : 6789,
        "signatureType" : "INDIVIDUAL",
        "signatureGroup" : 1,
        "createdBy" : "Contact 6789",
        "createdAt" : "2026-08-27T09:20:41.108Z"
      }
    ],
    "createdBy" : "Contact 6789",
    "createdAt" : "2026-08-27T09:14:22.531Z",
    "lastModifiedBy" : "Service",
    "lastModifiedAt" : "2026-08-27T09:20:44.207Z"
  },
  "activationApprovals" : [ ],
  "deactivationApprovals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:31:05.742Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T09:31:05.742Z"
}
```

## Approve a Named VBAN

Approving the activation is also what confirms the link between the VBAN and its end customer, so both
identifiers are required. A mismatch is rejected and **no** approval is recorded.
The same applies once the end customer is no longer `ACTIVE`.

> Request

```shell--test
PUT https://api-test.bankfrick.li/vban/named-virtual-ibans/activations/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

```shell--production
PUT https://api.bankfrick.li/vban/named-virtual-ibans/activations/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "referenceAccountIban" : "LI4408811MAINACCOUNT1",
  "customerNumber" : "1234567",
  "description" : "EUR deposits Nikita Muster",
  "state" : "ACTIVE",
  "endCustomer" : {
    "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
    "type" : "NATURAL_PERSON",
    "customerNumber" : "1234567",
    "externalReference" : "customer-1234abc",
    "matchingName" : "Nikita Muster",
    "firstName" : "Nikita",
    "middleNames" : "Maria",
    "lastName" : "Muster",
    "preferredName" : "Niki",
    "dateOfBirth" : "1984-03-27",
    "countryOfBirth" : "AT",
    "placeOfBirth" : "Innsbruck",
    "address" : {
      "StrtNm" : "Landstrasse",
      "BldgNb" : "14",
      "PstCd" : "9490",
      "TwnNm" : "Vaduz",
      "Ctry" : "LI"
    },
    "nationalities" : [ "AT", "LI" ],
    "taxIdentificationNumber" : "1234567890",
    "state" : "ACTIVE",
    "screeningStatus" : "VERIFIED",
    "activationApprovals" : [
      {
        "contactNumber" : 6789,
        "signatureType" : "INDIVIDUAL",
        "signatureGroup" : 1,
        "createdBy" : "Contact 6789",
        "createdAt" : "2026-08-27T09:20:41.108Z"
      }
    ],
    "createdBy" : "Contact 6789",
    "createdAt" : "2026-08-27T09:14:22.531Z",
    "lastModifiedBy" : "Service",
    "lastModifiedAt" : "2026-08-27T09:20:44.207Z"
  },
  "activationApprovals" : [
    {
      "contactNumber" : 6789,
      "signatureType" : "INDIVIDUAL",
      "signatureGroup" : 1,
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:33:12.019Z"
    }
  ],
  "deactivationApprovals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:31:05.742Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T09:33:12.019Z"
}
```

## Read and list Named VBANs

`GET /named-virtual-ibans/{vban}` returns one Named VBAN together with the **full** end customer record.

`GET /named-virtual-ibans` lists Named VBANs only. Each entry carries an end customer **summary** rather
than the full record. Use the single read when you need further details.

Filters: `account`, `state`, and `lastModifiedAfter`, plus `pageIndex` and `pageSize`.
When `state` is omitted, every state except `DEACTIVATED` is returned.

> Request

```shell--test
GET https://api-test.bankfrick.li/vban/named-virtual-ibans?account=LI4408811MAINACCOUNT1&state=ACTIVE
Accept: application/json
Authorization: ...
```

```shell--production
GET https://api.bankfrick.li/vban/named-virtual-ibans?account=LI4408811MAINACCOUNT1&state=ACTIVE
Accept: application/json
Authorization: ...
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "namedVirtualIbans" : [
    {
      "vban" : "LI1108811V07QJ4M2XB9K",
      "referenceAccountIban" : "LI4408811MAINACCOUNT1",
      "customerNumber" : "1234567",
      "description" : "EUR deposits Nikita Muster",
      "state" : "ACTIVE",
      "endCustomer" : {
        "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
        "type" : "NATURAL_PERSON",
        "matchingName" : "Nikita Muster"
      },
      "activationApprovals" : [
        {
          "contactNumber" : 6789,
          "signatureType" : "INDIVIDUAL",
          "signatureGroup" : 1,
          "createdBy" : "Contact 6789",
          "createdAt" : "2026-08-27T09:33:12.019Z"
        }
      ],
      "deactivationApprovals" : [ ],
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:31:05.742Z",
      "lastModifiedBy" : "Contact 6789",
      "lastModifiedAt" : "2026-08-27T09:33:12.019Z"
    }
  ],
  "pagination" : {
    "pageIndex" : 0,
    "pageSize" : 100,
    "totalCount" : 1,
    "hasMore" : false
  }
}
```

## Deactivate a Named VBAN

`PUT /named-virtual-ibans/deactivations` requests the deactivation, `PUT /named-virtual-ibans/deactivations/approvals`
approves it. Both carry `vban` and `endCustomerId`, and both verify the link.

An `ACTIVE` Named VBAN moves to `DEACTIVATION_REQUESTED` and then to `DEACTIVATED` once the signing rule is
satisfied. A `PREPARED` Named VBAN is deactivated immediately.
The end customer itself is not affected and stays available.

> Request

```shell--test
PUT https://api-test.bankfrick.li/vban/named-virtual-ibans/deactivations
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

```shell--production
PUT https://api.bankfrick.li/vban/named-virtual-ibans/deactivations
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "vban" : "LI1108811V07QJ4M2XB9K",
  "referenceAccountIban" : "LI4408811MAINACCOUNT1",
  "customerNumber" : "1234567",
  "description" : "EUR deposits Nikita Muster",
  "state" : "DEACTIVATION_REQUESTED",
  "endCustomer" : {
    "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
    "type" : "NATURAL_PERSON",
    "customerNumber" : "1234567",
    "externalReference" : "customer-1234abc",
    "matchingName" : "Nikita Muster",
    "firstName" : "Nikita",
    "middleNames" : "Maria",
    "lastName" : "Muster",
    "preferredName" : "Niki",
    "dateOfBirth" : "1984-03-27",
    "countryOfBirth" : "AT",
    "placeOfBirth" : "Innsbruck",
    "address" : {
      "StrtNm" : "Landstrasse",
      "BldgNb" : "14",
      "PstCd" : "9490",
      "TwnNm" : "Vaduz",
      "Ctry" : "LI"
    },
    "nationalities" : [ "AT", "LI" ],
    "taxIdentificationNumber" : "1234567890",
    "state" : "ACTIVE",
    "screeningStatus" : "VERIFIED",
    "activationApprovals" : [
      {
        "contactNumber" : 6789,
        "signatureType" : "INDIVIDUAL",
        "signatureGroup" : 1,
        "createdBy" : "Contact 6789",
        "createdAt" : "2026-08-27T09:20:41.108Z"
      }
    ],
    "createdBy" : "Contact 6789",
    "createdAt" : "2026-08-27T09:14:22.531Z",
    "lastModifiedBy" : "Service",
    "lastModifiedAt" : "2026-08-27T09:20:44.207Z"
  },
  "activationApprovals" : [
    {
      "contactNumber" : 6789,
      "signatureType" : "INDIVIDUAL",
      "signatureGroup" : 1,
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T09:33:12.019Z"
    }
  ],
  "deactivationApprovals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T09:31:05.742Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T10:02:57.610Z"
}
```

## Upgrade a VBAN to a Named VBAN

An existing VBAN can be assigned to an existing end customer and continue to be used as a Named
VBAN: `POST /named-virtual-ibans/upgrades` requests the upgrade and `PUT /named-virtual-ibans/upgrades/approvals`
approves it, both with `vban` and `endCustomerId`.

Until the signing rule is satisfied, the upgrade stays `PENDING` and the VBAN keeps working exactly as
before: it is still served by the VBAN endpoints, which report the request under `pendingUpgrade`.
The end customer must be `ACTIVE` both when the upgrade is requested and when it is approved.

> Request

```shell--test
POST https://api-test.bankfrick.li/vban/named-virtual-ibans/upgrades
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

```shell--production
POST https://api.bankfrick.li/vban/named-virtual-ibans/upgrades
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

> Response

```shell
HTTP/1.1 201 Created
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomer" : {
    "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
    "type" : "NATURAL_PERSON",
    "matchingName" : "Nikita Muster"
  },
  "state" : "PENDING",
  "approvals" : [ ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T10:12:31.204Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T10:12:31.204Z"
}
```

## Approve an upgrade

Once the signing rule is satisfied, the upgrade moves to `COMPLETED` and the VBAN becomes a Named VBAN: it is
served by the Named VBAN endpoints from then on, and the VBAN endpoints reject it. The VBAN's own `name` and
`address` are **replaced** by the end customer's data and are no longer available. The upgrade's approvals stay
readable on the Named VBAN under `upgradeApprovals`.

> Request

```shell--test
PUT https://api-test.bankfrick.li/vban/named-virtual-ibans/upgrades/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

```shell--production
PUT https://api.bankfrick.li/vban/named-virtual-ibans/upgrades/approvals
Content-Type: application/json
Accept: application/json
Authorization: ...
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomerId" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90"
}
```

> Response

```shell
HTTP/1.1 200 OK
Content-Type: application/json
Signature: ...
algorithm: ...


{
  "vban" : "LI3808811V07QJ4M2XC44",
  "endCustomer" : {
    "id" : "0198f3c2-4e5a-7b1d-9c8e-3f5a6b7c8d90",
    "type" : "NATURAL_PERSON",
    "matchingName" : "Nikita Muster"
  },
  "state" : "COMPLETED",
  "approvals" : [
    {
      "contactNumber" : 6789,
      "signatureType" : "INDIVIDUAL",
      "signatureGroup" : 1,
      "createdBy" : "Contact 6789",
      "createdAt" : "2026-08-27T10:17:44.856Z"
    }
  ],
  "createdBy" : "Contact 6789",
  "createdAt" : "2026-08-27T10:12:31.204Z",
  "lastModifiedBy" : "Contact 6789",
  "lastModifiedAt" : "2026-08-27T10:17:44.856Z"
}
```

## Errors

Errors use the same `{ "reason": ..., "status": ... }` body as the VBAN endpoints.

| code | condition                                                                                                                                                                                                                                                         |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 400  | Validation error, can have multiple reasons like a missing, unknown or invalid field, a missing or invalid request signature, a mismatch between `vban` and `endCustomerId`, an end customer that is not `ACTIVE`, or a VBAN of the wrong type for this endpoint. |
| 401  | Missing or invalid JWT.                                                                                                                                                                                                                                           |
| 403  | The request was refused before it reached the service, e.g. due to IP restrictions of the API Key.                                                                                                                                                                |
| 404  | Record does not exist, or the caller has no permission to access it.                                                                                                                                                                                              |
| 409  | The record was modified concurrently. Please retry the request.                                                                                                                                                                                                   |

For your own protection, unauthorised requests that address a record of another Bank Frick customer answer as if the
record did not exist, and it is never disclosed which customer it belongs to.

## Full specifications

- [VBAN OpenAPI JSON](https://raw.githubusercontent.com/bankfrick/webapi-docs/refs/heads/master/source/files/openapi/vban-public-openapi.json)
- [VBAN OpenAPI YAML](https://raw.githubusercontent.com/bankfrick/webapi-docs/refs/heads/master/source/files/openapi/vban-public-openapi.yaml)
