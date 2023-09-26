# Overview 



## Auction Statuses 
Empire uses the following Auction Statuses that are available for the Public: 
* Preliminary Specification Published
* Final Specification Published
* Bidding Open
* Bidding Closed 
* Provisional Results Published 
* Final Results Published 


## Auction Schedule List

The Auction Schedule is used to list all the Auctions that are between _Preliminary Specification Published_ and _Provisional Results Published_. BritNed scheduled Long Term auctions based on their internal schedule. Day Ahead and Intraday auctions are recurring auctions that are managed automatically. 

Day Ahead and Intraday Auctions get published every single day based on the following schedule automatically: 
![0f853cdc-4a48-c964-7cd1-3aa53e852f9f](https://github.com/britned/empire-platform-api/assets/8511450/ee25e0cb-60da-4e08-b085-b8dc56cd29f7)

Please note that due to the nature of the Auction Schedule Day Ahead and Intraday auctions will only "appear" after their *Preliminary Specification Published* time _(as per image above)_, and once the Auction moves to it's *Final Results Published* it will "disappear" from the Auction Schedule and move to the Auction Results list

To view the _Auction Schedule List_ as a Participant use the [`getAuctions`](https://britned.github.io/empire-platform-api/#/auction/getAuctions) endpoint. The endpoint specification does not outline these as it is for general use so please follow the below additional steps:

* as the screen is paginated, specify the `limit` and the `offset` parameter 
* specify the `sortBy` parameter, on the GUI the default is _BIDDING_PERIOD_START_DESC_
* freely specify the `borderDirection` or `timescale` or `productType` depending on what type and list of Auctions you are wanting to filter

## Auction Results List

The Auction Results endpoint list all Auctions that are in _Final Results Published_. After an Auction moves from _Provisional Results Published_ to _Final Results Published_ it "disappears" from the Auction Schedule List it will "appear" on the Auction Results list  

To view the _Auction Results List_ as a Participant use the [`getPublicAllocatedAuctions `](https://britned.github.io/empire-platform-api/#/public-allocated-auction/getPublicAllocatedAuctions) endpoint. Please note that after the "October Release" will be deployed on Production there will be a new specific endpoint for the Auction Results available only for Participants. The endpoint specification does not outline these as it is for general use so please follow the below additional steps:

* as the screen is paginated, specify the `limit` and the `offset` parameter 
* specify the `sortBy` parameter, on the GUI the default is _BIDDING_PERIOD_START_DESC_
* freely specify the `borderDirection` or `timescale` or `productType` depending on what type and list of Auctions you are wanting to filter

## Auction Details for Day Ahead and Intraday Auctions 

The specific Auction Details endpoint was designed to return the Auction Details of the Day Ahead and Intraday Auctions. 

Depending on the timescale either use the [`getDayAheadAuction `](https://britned.github.io/empire-platform-api/#/auction/getDayAheadAuction) or the [`getIntraDayAuction `](https://britned.github.io/empire-platform-api/#/auction/getIntraDayAuction) endpoints. These endpoints will return the Auction Details including the Available Transfer Capacity (ATC) per MTU., Offered Capacity (OC) per MTU alongside with a breakdown of how much is UIoSI capacity (in case of the Day Ahead auction). For more information please visit the specific endpoint detail in the API Navigator. 

## Auction Results for Day Ahead and Intraday Auctions 

For both Day Ahead and Intraday auctions two different endpoints need to be called in order to fetch different dataset. 
In case these endpoints below are called when an auction is between _Preliminary Specification Published_ to _Bidding Closed_ the API will return a 409 Conflict status code, as the Auction's results are only available after: _Provisional Results Published_ status for logged-in users with the VIEW_PUBLISHED_AUCTIONS permission _Final Results Published_ status for anonymous (not logged in) users.

The generic [`getDayAheadOrIntraDayAuctionResults `](https://britned.github.io/empire-platform-api/#/auction/getDayAheadOrIntraDayAuctionResults) endpoint which shows the generic non participant specific results of the auction - it will return for each MTU the: 
* Total Requested Capacity in `requestedCapacity`
* Total Allocated Capacity in `allocatedTrs`
* Marginal Price in `marginalPrice`
* Number of Participants that placed bids in `participantCount`
* Total bids placed in `bidCount`
* Number of Participants that were awarded bids in `successfulParticipantCount`
The endpoint further returns the `participantId` of every successful Participant that was awarded Allocated Capacity from the Auction. 

The [`getDayAheadOrIntraDayAuctionParticipantResults `](https://britned.github.io/empire-platform-api/#/auction/getDayAheadOrIntraDayAuctionParticipantResults) endpoint returns the detailed Allocated Capacity _(Transmission Rights)_ for the Participant for each MTU. Currently this will return: 
* for the specific Participant the `allocatedTrs` per MTU. 
* please note that prior to the October Release the `requestedCapacity` will always be `NULL` as this currently requires BritNed's internal permission 
* with the October release this endpoint will also be extended to include the `marginalPrice` for each MTU 

## Integration Examples 

In the attached PDF below we have gathered a few illustrative examples on how to execute such examples:
 
[BritNed - Empire - Integration Examples.pdf](https://github.com/britned/empire-platform-api/files/12732096/BritNed.-.Empire.-.Integration.Examples.pdf)
