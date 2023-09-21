# Public vs Authenticated endpoints

Several endpoints in the API Specification (under the tags starting with the `public` prefix, e.g `public-auction`, `public-nomination`) do not require [authentication](https://github.com/britned/empire-platform-api#-getting-started) - these are the endpoints serving the publicly facing features of **Empire**.

Participants are **free to use** these endpoints at their convenience, although some of them have authenticated "counterparts", which can offer extended functionality for logged-in users.

Take the endpoints under the [`auction`](https://britned.github.io/empire-platform-api/#/auction) and [`public-auction`](https://britned.github.io/empire-platform-api/#/public-auction) tags as an example:

* the [`getAuctions`](https://britned.github.io/empire-platform-api/#/auction/getAuctions) authenticated endpoint will return the number of bids a Participant has made for the given Auction, which is obviously not possible for the unauthenticated counterpart [`getPublicAuctions`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicAuctions) endpoint
* the [`getLongTermAuctionResults`](https://britned.github.io/empire-platform-api/#/auction/getLongTermAuctionResults) authenticated endpoint will return "provisional" results for logged in users, which will only be published to the general public once they are "finalized" and then can be queried by the [`getPublicLongTermAuctionResults`](https://britned.github.io/empire-platform-api/#/public-auction/getPublicLongTermAuctionResults)