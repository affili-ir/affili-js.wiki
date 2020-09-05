## Table Of contents
- [Overview](overview)
  - [Version](#version)
  - [Authentication](#authentication)
- [Conversions](#conversions)


A reference guide to the Affili REST API.

The Affili API is based around REST. Our API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by off-the-shelf HTTP clients. We support cross-origin resource sharing, allowing you to interact securely with our API from a client-side web application (though you should never expose your secret API key in any public website’s client-side code). JSON is returned by all API responses, including errors. We keep our customers up to date on new changes on the Affili API through our changelog.

### Version
The current version of the API is V1.0.

### Authentication
Authentication with the Affili API is achieved by sending your `ACCESS ID` along in the header of every request:
```
authorization: Bearer "YOUR_ACCESS_ID"
```
You can find and manage your `Access Id` in your developer's section of your panel.

###Conversions

#### Retrieve a Conversion
`/api/merchants/conversions/eroxr`

***

**id:** Primary initial key

**publisher:** User with publisher role where created conversion

**type**: Type of conversion where can be 'buy_referral' or 'buy_code'

**status**: Status of conversion where can be the following variables.

> pending: 0, approved: 1, rejected: 2, duplicated: 3

**wage:** Amount of Affili's fee

**amount:** Total order amount

**external_id:** Shopping order number

**commissions**: An array of commissions

    name: Commission key
    sub_amount: Amount of category order

**is_closed:** Is conversion editable or not

**checked_out:** Is conversion checked out or not

**client:** Client data

**clicks:** Clicks data

***
