# Auction Statuses 

**Empire** uses the following _Auction Statuses_ that are available for the Participants. 

> 💡 This is the "happy path" of _Auction_ process steps and they always happens in the specified order. Thus the terms "before", "after", "between" etc. referring to statuses can and will be used throughout the documentation (e.g "bidding is possible **between** the `BIDDING_OPEN` and the `BIDDING_CLOSE` statuses").

* the _Schedule List / Results List_ column describes if the Auction in a given state is visible under either in the [Auction Schedule List](#auction-schedule-list) or the [Auction Results List](#auction-results-list) functions as it depends on the status
* _Auction Details_ are always available in any status describing the ATC, OC and so on
* the _Auction Results_ is available for logged-in Participants "one step before" it is getting released for the general public

| Status | Schedule List / Results List | Details Available | Results Available<br/>for Participants | Results Available<br/>for Public |
|-|:-:|:-:|:-:|:-:|
| `PRELIMINARY_SPEC_PUBLISHED` | Schedule | ✅ | ❌ | ❌ |
| `FINAL_SPEC_PUBLISHED` | Schedule | ✅ | ❌ | ❌ |
| `BIDDING_OPEN` | Schedule | ✅ | ❌ | ❌ |
| `BIDDING_CLOSED` | Schedule | ✅ | ❌ | ❌ | 
| `PROVISIONAL_RESULTS_PUBLISHED` | Schedule | ✅ | ✅ | ❌ |
| `FINAL_RESULTS_PUBLISHED` | Results | ✅ | ✅ | ✅ |

# Auction Schedule List

The _Auction Schedule_ is used to list all the Auctions that are between `PRELIMINARY_SPEC_PUBLISHED` and `PROVISIONAL_RESULTS_PUBLISHED` statuses. BritNed schedules _Long Term_ auctions based on their internal schedule. _Day Ahead_ and _Intraday_ auctions are recurring Auctions that are managed automatically.

_Day Ahead_ and _Intraday Auctions_ get published every single day based on the following schedule automatically: 
![0f853cdc-4a48-c964-7cd1-3aa53e852f9f](https://github.com/britned/empire-platform-api/assets/8511450/ee25e0cb-60da-4e08-b085-b8dc56cd29f7)

Please note that due to the nature of the _Auction Schedule_ the _Day Ahead_ and _Intraday_ auctions will only "appear" after they are stepped into `PRELIMINARY_SPEC_PUBLISHED` status _(as per image above)_, and once the _Auction_ moves to the `FINAL_RESULTS_PUBLISHED` status it will "disappear" from the _Auction Schedule_ and will turn up in the [Auction Results List](#auction-results-list).

To view the _Auction Schedule List_ as a Participant use the [`getAuctions`](https://britned.github.io/empire-platform-api/#/auction/getAuctions) endpoint. The endpoint specification does not outline these as it is for general use so please follow the below additional steps:

* as the screen is paginated, specify the `limit` and the `offset` parameter 
* specify the `sortBy` parameter, on the GUI the default is `BIDDING_PERIOD_START_DESC`
* freely specify the `borderDirection` or `timescale` or `productType` depending on what type and list of _Auctions_ you are wanting to filter

# Auction Results List

The **Auction Results** function list all _Auctions_ that reached the `FINAL_RESULTS_PUBLISHED` status. After an Auction moves from _Provisional Results Published_ to _Final Results Published_ it "disappears" from the Auction Schedule List it will "appear" on the Auction Results list  

To access the _Auction Results List_ as a Participant, use the [`getPublicAllocatedAuctions`](https://britned.github.io/empire-platform-api/#/public-allocated-auction/getPublicAllocatedAuctions) endpoint.

> ❗ Please note that with the coming **1.1.0 release** of the API there will be new endpoints for the Auction Results available only for logged-in Participants.

The endpoint specification does not outline these as it is for general use so please follow the below additional steps:

* as the screen is paginated, specify the `limit` and the `offset` parameter 
* specify the `sortBy` parameter, on the GUI the default is `BIDDING_PERIOD_START_DESC`
* freely specify the `borderDirection` or `timescale` or `productType` depending on what type and list of _Auctions_ you are wanting to filter

# Auction Details

There are timescale-specific _Auction Details_ endpoints available that are designed to return the _Auction Details_ - basically the "configuration" of an given _Auction_ - for the _Long Term_, _Day Ahead_ and _Intraday_ timescales.

## Details for _Day Ahead_ and _Intraday_ Auctions

Depending on the timescale either use the [`getDayAheadAuction`](https://britned.github.io/empire-platform-api/#/auction/getDayAheadAuction) or the [`getIntraDayAuction`](https://britned.github.io/empire-platform-api/#/auction/getIntraDayAuction) endpoints.

These endpoints will return the _Auction Details_ including the Available Transfer Capacity (ATC) per MTU, Offered Capacity (OC) per MTU alongside with a breakdown of how much is UIoSI capacity (in case of the Day Ahead auction).

For more information please visit the specific endpoint detail in the [🧭 API Navigator](https://britned.github.io/empire-platform-api). 

# Auction Results

In case these endpoints below are called when an Auction is between `PRELIMINARY_SPEC_PUBLISHED` and `BIDDING_CLOSED` statuses, **Empire** will return a _409 Conflict_ HTTP status with the `AUCTION_RESULTS_NOT_AVAILABLE` error code, as the Auction's results are only available after:

* `PROVISIONAL_RESULTS_PUBLISHED` status for logged-in users with the `VIEW_PUBLISHED_AUCTIONS` permission (effectively all Participant Users)
* `FINAL_RESULTS_PUBLISHED` status for anonymous (not logged in) Users

## Results for _Day Ahead_ and _Intraday_ Auctions

For both _Day Ahead_ and _Intraday_ auctions two different endpoints need to be called in order to fetch different dataset. 

The generic [`getDayAheadOrIntraDayAuctionResults`](https://britned.github.io/empire-platform-api/#/auction/getDayAheadOrIntraDayAuctionResults) endpoint which shows the generic non participant specific results of the auction - it will return for each MTU the: 

* Total Requested Capacity in `requestedCapacity`
* Total Allocated Capacity in `allocatedTrs`
* Marginal Price in `marginalPrice`
* Number of Participants that placed bids in `participantCount`
* Total bids placed in `bidCount`
* Number of Participants that were awarded bids in `successfulParticipantCount`

The endpoint further returns the `participantId` of every successful Participant that was awarded Allocated Capacity from the Auction. 

The [`getDayAheadOrIntraDayAuctionParticipantResults`](https://britned.github.io/empire-platform-api/#/auction/getDayAheadOrIntraDayAuctionParticipantResults) endpoint returns the detailed Allocated Capacity _(Transmission Rights)_ for the Participant for each MTU. Currently this will return: 

* for the specific Participant the `allocatedTrs` per MTU.

> ❗ Please note that prior to the **1.1.0 release** of the API being live the `requestedCapacity` will always be `NULL` even when the Participant's own results are requested. With the release above this endpoint will also be extended to include the `marginalPrice` for each MTU 

# Integration Examples 

In the attached PDF below we have gathered a few illustrative examples on how to execute such requests:
 
[BritNed - Empire - Integration Examples.pdf](https://github.com/britned/empire-platform-api/files/12732096/BritNed.-.Empire.-.Integration.Examples.pdf)
