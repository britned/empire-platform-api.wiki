# Publicly available information 

Several endpoints in the API Specification (under the tags starting with the `public` prefix, e.g `public-auction`, `public-nomination`) do not require [authentication](https://github.com/britned/empire-platform-api#-getting-started) - these are the endpoints serving the publicly facing features of **Empire**.

> 💡  Users that are not registered with BritNed are able to use the **public** endpoints without an _API Key_ for fetching publicly available data from Empire.

Participants are **free to use** these endpoints at their convenience, although some of them have authenticated "counterparts", which can offer extended functionality for logged-in users.

* [Aggregated Nominations Overview](https://empire.britned.com/public/aggregated-nominations-overview) - publishing the NTC in both Border Directions, alongside with the Aggregated Nominations in both Border Directions and the Netted Nominations _(Flow)_ of the Interconnector 
* [Auction Schedule](https://empire.britned.com/public/auctions) - list of Auctions that are between `PRELIMINARY_SPEC_PUBLISHED` to `PROVISIONAL_RESULTS_PUBLISHED` state 
* [Auction Results](https://empire.britned.com/public/auction-results) - list of Auctions that are in `FINAL_RESULTS_PUBLISHED` state
* Auction Details - the Auction Detail screen for all Long Term, Day Ahead and Intraday auctions contain information of the Details of the Auction and the Auction Results information - _(accessible from the Auction Schedule or Auction Results when using the GUI)_


# Fetching publicly available Auction Data 

Please study first the [🔨 Auctions](https://github.com/britned/empire-platform-api/wiki/Auctions) Wiki page for general information on how **Empire** works with [Auction Statuses](https://github.com/britned/empire-platform-api/wiki/Auctions#auction-statuses), the difference between the [Auction Schedule List](https://github.com/britned/empire-platform-api/wiki/Auctions#auction-schedule-list) and the [Auction Results List](https://github.com/britned/empire-platform-api/wiki/Auctions#auction-results-list) and how to fetch [Auction Results](https://github.com/britned/empire-platform-api/wiki/Auctions#auction-results) for _Long Term_, _Day Ahead_ and _Intraday_ auctions.

Within the [🧭 API Navigator](https://britned.github.io/empire-platform-api) please refer to the [`public-auction`](https://britned.github.io/empire-platform-api/#/public-auction) endpoints to fetch publicly available Auction information: 

* [`getPublicAuctions`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicAuctions) - public Auction Schedule 
* [`getPublicAllocatedAuctions`](https://britned.github.io/empire-platform-api/#/public-allocated-auction/getPublicAllocatedAuctions) - public Auction Results 
* [`getPublicLongTermAuction`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicLongTermAuction), [`getPublicDayAheadAuction`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicDayAheadAuction), [`getPublicIntraDayAuction`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicIntraDayAuction) - Auction Detail information for each Auction within different Timescales 
* [`getPublicLongTermAuctionResults`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicLongTermAuctionResults) - Auction Results for any Long Term Auction 
* [`getPublicDayAheadOrIntraDayAuctionResults`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicDayAheadOrIntraDayAuctionResults) - Auction Results for any Day Ahead or Intraday Auction

> 💡 For internal business logic on specific parameters please also refer to the [🔨 Auctions](https://github.com/britned/empire-platform-api/wiki/Auctions) Wiki page

# Aggregated Nomination Overview

Empire publishes the following data

* NTC in both Border Directions
* Aggregated Nominations in both Border Directions
* Netted Nominations _(Flow)_ alongside with the Border Direction of the Flow of the Interconnector 

Use the [`getPublicAggregatedNominationsOverview`](https://britned.github.io/empire-platform-api/#/public-nominations/getPublicAggregatedNominationsOverview) endpoint to fetch the above information. Parameters that can be set are: 

* `deliveryDay` - the selected [delivery day](https://github.com/britned/empire-platform-api#-data-formats) in `YYYY-MM-DD` format
* `timescales` - array of the Timescales with the following values: `LONG_TERM`, `DAY_AHEAD`, `INTRA_DAY`

> ⚠️  Make sure to include all three Timescales if you want to query the Interconnector's _Netted Nominations_ for determining the _Flow_ of BritNed
> 
> Use the following syntax in query parameters: `?deliveryDay=XXXX-XX-XX&timescales=LONG_TERM&timescales=DAY_AHEAD&timescales=INTRA_DAY`