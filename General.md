Please make sure to also familiarise yourselves with the [🎓 General Concepts](https://github.com/britned/empire-platform-api#-general-concepts) regarding technical topics including:

* [❓ What is Participant ID](https://github.com/britned/empire-platform-api#-what-is-participant-id)
* [👥 Roles and Permissions](https://github.com/britned/empire-platform-api#-roles-and-permissions)
* [⛔ Errors and Validations](https://github.com/britned/empire-platform-api#-errors-and-validations)
* [📊 Data Formats](https://github.com/britned/empire-platform-api#-data-formats)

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

# Rate Limiting 

In order to prevent DDoS attacks or any third party overloading the system, **Empire** has two levels of Rate Limiting for API requests:

| Request Type | Rate Limit |
| ------------ | ---------- |
| non-authenticated a.k.a [public](https://github.com/britned/empire-platform-api/wiki/Public-Data) API calls | 250 requests / 5 minutes / IP address |
| authenticated API calls using an [_API Key_](https://github.com/britned/empire-platform-api#-getting-started) | 500 requests / 5 minutes / _API Key_ |


# Role / Permission Matrix

You can find the current configuration of [Roles and Permissions](https://github.com/britned/empire-platform-api#-roles-and-permissions) that are available for Participants. Any other _Permission_ that can be found throughout the [specification](https://github.com/britned/empire-platform-api/blob/main/openapi.yaml) are reserved for _Interconnector Operators_ and cannot be added to any Participant _Role_.

| Permission / Role                                  | `PART_ADMIN` | `PART_TRADER` | `PART_NOMINATOR` | `PART_NOM_TRADER` | `PART_VIEW` |
|----------------------------------------------------|:-:|:-:|:-:|:-:|:-:|
| _Auction Management_                               |
| `VIEW_PUBLISHED_AUCTIONS`                          | ✓ | ✓ | ✓ | ✓ | ✓ |
| `MANAGE_LT_AUCTION_BIDS`                           | ✓ | ✓ |   | ✓ |   |
| `MANAGE_DA_ID_AUCTION_BIDS`                        | ✓ | ✓ |   | ✓ |   |
| _TRs & Nominations_                                |
| `VIEW_OWN_TRANSMISSION_RIGHTS`                     | ✓ | ✓ | ✓ | ✓ | ✓ |
| `VIEW_OWN_TIMESCALE_NOMINATIONS`                   | ✓ |   | ✓ | ✓ | ✓ |
| `MANAGE_OWN_TIMESCALE_NOMINATIONS`                 | ✓ |   | ✓ | ✓ |   |
| _Aggregated Nominations_                           |
| `VIEW_OWN_TIMESCALE_OR_BPP_AGGREGATED_NOMINATIONS` | ✓ |   | ✓ | ✓ | ✓ |
| _Default Bids_                                     |
| `VIEW_OWN_DEFAULT_BIDS`                            | ✓ | ✓ |   | ✓ | ✓ |
| `MANAGE_OWN_DEFAULT_BIDS`                          | ✓ | ✓ |   | ✓ |   |
| _Default Nominations_                              |
| `VIEW_OWN_DEFAULT_NOMINATIONS`                     | ✓ |   | ✓ | ✓ | ✓ |
| `MANAGE_OWN_DEFAULT_NOMINATIONS`                   | ✓ |   | ✓ | ✓ |   |
| _Organisations & Users_                            |
| `VIEW_OWN_ORGANISATIONS`                           | ✓ | ✓ | ✓ | ✓ | ✓ |
| `VIEW_OWN_USERS`                                   | ✓ | ✓ | ✓ | ✓ | ✓ |
| `MANAGE_OWN_USERS`                                 | ✓ |   |   |   |   |
| _Dashboards_                                       |
| `VIEW_PARTICIPANT_DASHBOARD`                       | ✓ | ✓ | ✓ | ✓ | ✓ |
| _Messages_                                         |
| `VIEW_GENERAL_SYSTEM_MESSAGES`                     | ✓ | ✓ | ✓ | ✓ | ✓ |
| `VIEW_PARTICIPANT_MESSAGES`                        | ✓ | ✓ | ✓ | ✓ | ✓ |
| _Bidding Configuration_                            |
| `VIEW_OWN_BIDDING_CONFIGURATION`                   | ✓ | ✓ |   | ✓ | ✓ |
| `MANAGE_OWN_BIDDING_CONFIGURATION`                 | ✓ | ✓ |   | ✓ |   |
| _Organisation Documents_                           |
| `VIEW_OWN_ORGANISATION_DOCUMENTS`                  | ✓ | ✓ | ✓ | ✓ | ✓ |
| `MANAGE_OWN_ORGANISATION_DOCUMENTS`                | ✓ |   |   |   |   |
| _Secondary Market_                                 |
| `VIEW_OWN_SECONDARY_MARKET_RETURNS`                | ✓ | ✓ |   | ✓ | ✓ |
| `MANAGE_SECONDARY_MARKET_RETURNS`                  | ✓ | ✓ |   | ✓ |   |
| `VIEW_OWN_SECONDARY_MARKET_TRANSFERS`              | ✓ | ✓ |   | ✓ | ✓ |
| `MANAGE_SECONDARY_MARKET_LT_TRANSFERS`             | ✓ | ✓ |   | ✓ |   |
| `MANAGE_SECONDARY_MARKET_DA_ID_TRANSFERS`          | ✓ | ✓ |   | ✓ |   |
| _Manual File Upload_                               |
| `MANAGE_OWN_MANUAL_FILE_UPLOAD_BIDS`               | ✓ | ✓ |   | ✓ |   |
| `MANAGE_OWN_MANUAL_FILE_UPLOAD_NOMINATIONS`        | ✓ |   | ✓ | ✓ |   |
| _Audit Logs_                                       |
| `VIEW_OWN_AUDIT_LOGS`                              | ✓ |   |   |   |   |
| _Finance_                                          |
| `VIEW_OWN_SETTLEMENT`                              | ✓ | ✓ |   | ✓ | ✓ |
| `VIEW_OWN_INVOICES`                                | ✓ | ✓ |   | ✓ | ✓ |
| `VIEW_OWN_UIOSI`                                   | ✓ | ✓ |   | ✓ | ✓ |
| _Buy Now Offers_                                   |
| `VIEW_OWN_BUY_NOW_OFFERS`                          | ✓ | ✓ |   | ✓ | ✓ |
| `PURCHASE_BUY_NOW_OFFERS`                          | ✓ | ✓ |   | ✓ |   |
| _Reporting_                                        |
| `VIEW_OWN_FINANCE_REPORTS`                         | ✓ | ✓ | ✓ | ✓ | ✓ |
| _Webhooks_                                         |
| `VIEW_OWN_WEBHOOKS`                                | ✓ |   |   |   |   |
| `MANAGE_OWN_WEBHOOKS`                              | ✓ |   |   |   |   | 
| _Help / FAQ_                                       |
| `VIEW_HELP_FAQ`                                    | ✓ | ✓ | ✓ | ✓ | ✓ |