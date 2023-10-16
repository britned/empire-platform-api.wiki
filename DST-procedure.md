# Daylight Saving Overview 

The DST period starts on the last Sunday of March and ends on the last Sunday of October. The exact date will change each year but the day and month stay constant.

* On the last Sunday of March at 02:00, clocks will move 1 hour forward to 03:00
* On the last Sunday of October at 02:00, clocks will move 1 hour back to 01:00

In Empire, DST impacts all Day Ahead and Intraday auctions and nominations for all three Timescales. DST is managed within Empire as follows:

* On the last Sunday of March:
   - There will be one less MTU than usual because 02:00 to 03:00 will be skipped
   - This will impact Day Ahead and Intraday 1 auctions 
   - This will impact Long Term, Day Ahead and Intraday Nominations
* On the last Sunday in October:
   - There will be one more MTU than usual because 02:00 to 03:00 will be duplicated
   - This will impact Day Ahead and Intraday 1 auctions 
   - This will impact Long Term, Day Ahead and Intraday Nominations

# Daylight saving Testing Procedures 

> 💡 Make sure to follow the [Auction Schedule](https://training.empire.britned.com/auctions) to see the published Day Ahead and Intraday 1 auctions for the "long" and "short" days that are impacted by Daylight saving

Prior to last Sunday of March and the last Sunday of October, BritNed will run certain test scenarios on the [Training Environment](https://training.empire.britned.com/) of Empire. All registered Participants can freely take part of the different Testing Scenarios through either the GUI or the dedicated API endpoints as described in the [[Auctions]] and [[Nominations]] sections. BritNed will notify all Market Participants prior to conducting the DST Testing Scenarios. The generic testing regime is as follows: 
* **publish & open the Day Ahead and Intraday 1 auction** for the "long" or "short" day impacted by the Daylight Saving weeks ahead
* Market Participants are able to **place bids for the Day Ahead or Intraday 1 auctions** through the GUI or the API 
* BritNed will **allocate the Day Ahead and Intraday 1 auctions** well ahead of time, to ensure that every Market Participant that submitted bids get their Transmission Rights allocated 
* following the successful allocations of the Day Ahead and the Intraday Transmission Rights, Market Participants will be able to **submit either Day Ahead or Intraday Nominations** to the "long" or "short" day as long as Transmission Rights were allocated using either the GUI or the API

> ❗️ **Market Participants can freely use the GUI for submitting bids for Day Ahead and the Intraday 1 auction, alongside with submitting Long Term, Day Ahead, Intraday Nominations as well as long as there are respective Transmission Rights allocated for the relevant Timescales MTU for the given Delivery Day**

# Using the API for submitting bids & nominations 

## _Day-Ahead_ and _Intraday_ bidding

You need to use the [`submitDayAheadOrIntraDayAuctionBids`](https://britned.github.io/empire-platform-api/#/auction/submitDayAheadOrIntraDayAuctionBids) endpoint to submit _Day Ahead_ or _Intraday_ bids.

DA / ID bids are grouped in so-called _Bid Groups_, encompassing a set of bid prices and requested capacities for the auction's MTUs. You can add an arbitrary number of _Bid Groups_, as long as the requested capacity and/or the bid price differs between them, for the same MTU.

As the Backend works in `UTC` _(which is not impacted by DST)_ it is required that: 
* on a "short" day _(last Sunday of March)_ the API request includes 
   - 23 MTUs for Day Ahead auction 
   - 7 MTUs for the Intraday 1 auction
* on a "long" day _(last Sunday of October)_ the API request includes 
   - 25 MTUs for Day Ahead auction 
   - 9 MTUs for the Intraday 1 auction

The following sample payload illustrated submitting Intraday bids for the 29th of October 2023 _("long day")_ for the first 5 MTUs between 00:00 to 04:00 _(as 02:00 to 03:00 is duplicated_):

```json
{
  "bidGroups": [
    {
      "bids": [
        {
          "mtu": "2023-10-28T22:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2023-10-28T23:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2023-10-29T00:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2023-10-29T01:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2023-10-29T02:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        }
      ]
    }
  ]
}
```

The above payload creates 1 _Bid Group_ for the specified MTUs, including the additional MTU for the 29th of October 2023: 

| MTU           | Bid capacity (MW) | Bid Price (EUR) |
| ------------- | ----------------: | --------------: |
| 00:00 - 01:00 | 5                 | 0.1               |
| 01:00 - 02:00 | 5                 | 0.1               |
| A 02:00 - 03:00 | 5                 | 0.1               |
| B 02:00 - 03:00 | 5                  | 0.1                |
| 03:00 - 04:00 | 5                 | 0.1               |

> ❗ Remember that when **submitting a DA / ID bid request for an auction will always overwrite any existing bids with the new payload!**

> ❗ Read [Day-Ahead and Intraday bidding](https://github.com/britned/empire-platform-api/wiki/Auctions#day-ahead-and-intraday-bidding) for more details and information about bidding

## Submitting _Long Term_ or _Day Ahead_ or _Intraday_ nominations 

### Synchronising your system with Empire
To ensure that you submit a valid body, it is recommended to first GET the current nomination options for the desired delivery day, timescale and border direction. Use the [getTimescaleNominations](https://britned.github.io/empire-platform-api/#/nomination/getTimescaleNominations) endpoint for this.

As the Backend works in `UTC` _(which is not impacted by DST)_ will return the correct number of MTU for each Delivery Day: 
* on a "short" day _(last Sunday of March)_ the API return will include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API return will include 
   - 25 MTUs for all Timescales 

> ❗ Read [Synchronising your system with Empire](https://github.com/britned/empire-platform-api/wiki/Nominations#synchronising-your-system-with-empire) for more details and information about this step

### Submit Nominations through the JSON API
The [submitTimescaleNominations](https://britned.github.io/empire-platform-api/#/nomination/submitTimescaleNominations) endpoint provides a straightforward way to submit your organisation's nominations via Empire's REST API.

As the Backend works in `UTC` _(which is not impacted by DST)_ will return the correct number of MTU for each Delivery Day: 
* on a "short" day _(last Sunday of March)_ the API request must include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API request must include 
   - 25 MTUs for all Timescales 

> ❗ Read [Submit Nominations through the JSON API](https://github.com/britned/empire-platform-api/wiki/Nominations#submit-nominations-through-the-json-api) for more details and information about this step
