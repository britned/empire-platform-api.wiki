# Public Endpoints

Several endpoints in the API Specification (under the tags starting with the `public` prefix, e.g `public-auction`, `public-nomination`) do not require [authentication](https://github.com/britned/empire-platform-api#-getting-started) - these are the endpoints serving the publicly facing features of **Empire**.

Participants are **free to use** these endpoints at their convenience, although some of them have authenticated "counterparts", which can offer extended functionality for logged-in users.

Take the endpoints under the [`auction`](https://britned.github.io/empire-platform-api/#/auction) and [`public-auction`](https://britned.github.io/empire-platform-api/#/public-auction) tags as an example:

* the [`getAuctions`](https://britned.github.io/empire-platform-api/#/auction/getAuctions) authenticated endpoint will return the number of bids a Participant has made for the given Auction, which is obviously not possible for the unauthenticated counterpart [`getPublicAuctions`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicAuctions) endpoint
* the [`getLongTermAuctionResults`](https://britned.github.io/empire-platform-api/#/auction/getLongTermAuctionResults) authenticated endpoint will return "provisional" results for logged in users, which will only be published to the general public once they are "finalized" and then can be queried by the [`getPublicLongTermAuctionResults`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicLongTermAuctionResults)

# Handling MTUs

**Empire** is working with _Market Time Units_ (MTUs) when handling the **"time resolution"** of the _Auctions_, _Nominations_, etc. The system is prepared to handle _60 minute_, _30 minute_ and _15 minute_ MTUs for each Platform functionality resulting in a [delivery day](https://github.com/britned/empire-platform-api#-data-formats) being split into 24, 48 or 96 chunks respectively (on a standard, non-[DST](https://en.wikipedia.org/wiki/Daylight_saving_time) day).

> 💡 Although **Empire** is prepared for it, the MTU resolution used in any functionality is **not expected to change without notice** - any change in them will be communicated towards Participants in due time.

The best practice to handle the (possibly dynamic) nature of the MTUs is to do the following general 2-step process:

**1. Rely on the system calculating the right MTUs for you**

- always use the respective "get" endpoint to fetch the list of MTUs to be submitted
- for example first fetch [`getTimescaleNominations`](https://britned.github.io/empire-platform-api/#/nomination/getTimescaleNominations) for your desired delivery day, direction, etc
- be prepared that the list of MTUs **can be of variable length** based on the delivery day being a [long or short day](https://en.wikipedia.org/wiki/Daylight_saving_time)

**2. Make use of the returned list of MTUs**

- when constructing your "submit" request, map the `mtu` values from _Step #1_ to always match what is expected by **Empire** to be submitted
- for example send your [`submitTimescaleNominations`](https://britned.github.io/empire-platform-api/#/nomination/submitTimescaleNominations) request with the mapped list of MTUs
- enjoy the benefit of not needing to calculate exact UTC timestamps and handling [long or short days](https://en.wikipedia.org/wiki/Daylight_saving_time)

# Handling Validations

Every endpoint in the specification have their validations and possible error cases thoroughly defined in the non `2xx` error codes. The best practice for handling [Platform Validations](https://github.com/britned/empire-platform-api#-errors-and-validations) is to observe the API specification and try to prepare your integration code to **avoid hitting the validations**.

**1) _User_ authentication**

For authenticated endpoints _User_ authentication will be checked first and will immediately result in a _401 Unauthorized_ HTTP status if the check failed

**Solution:** To avoid hitting these validations make sure you always use a valid [_API Key_](https://github.com/britned/empire-platform-api#-getting-started) when submitting your API requests.

> ⚠️  It is the Participants' responsibility to securely store _API Keys_ and implement a rotation mechanism which changes the _API Keys_ at least every 90 days, **Empire** won't enforce key rotation.

**2) _Permission_ check**

The second step on validating requests is to check for the necessary [_Permissions_](https://github.com/britned/empire-platform-api#-roles-and-permissions) which are required to perform the request. Each _Role_ a _User_ can have in **Empire** has a set of _Permissions_ assigned to them. 

**Solution:** To avoid hitting the _Permission_ validations please make sure you use an _API Key_ that belongs to a _User_ which has the necessary _Role_ (and thus _Permission_) to perform the operation.

> 💡 Changes in the assigned _Permissions_ to a specific role **won't be expected to change on-the-fly**: any change in the permission matrix will be communicated towards the Participants.


**3) Business Validations**

The various business validations are encapsulated under the _400 Bad Request_, _422 Unprocessable Entity_ and _409 Conflict_ HTTP statuses with specific error codes (e.g `MTU_LIST_MISALIGNED`) assigned to each validation. 

**Solution:** When writing your integration code, please study the specification carefully and follow either of the following approaches:

1. write your code to ensure that validations won't be hit with the inputs you specify
   - for example in [`submitTimescaleNominations`](https://britned.github.io/empire-platform-api/#/nomination/submitTimescaleNominations)in order  to avoid hitting the `INVALID_NOMINATION_VALUE` validation, make sure you submit
      - a `value` for each MTU between 0 and the number of your available _Transmission Rights_
      - or between the `flooredValue` and your TRs in case the MTU is in `FLOORED` state
2. prepare for your request being rejected and handle validation errors
   - errors can and should be handled individually using the `code` field returned in the error response (e.g `INVALID_NOMINATION_VALUE`)
