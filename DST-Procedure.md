# Daylight Saving Time Overview 

The [Daylight Saving Time](https://en.wikipedia.org/wiki/Daylight_saving_time) (DST) period in starts on the _last Sunday of March_ and ends on the _last Sunday of October_. The exact date will change each year but the day and month stay constant.

* On the _last Sunday of March_ at 02:00, clocks will move 1 hour forward to 03:00 - "spring forward", resulting in a **short day**
* On the _last Sunday of October_ at 02:00, clocks will move 1 hour back to 01:00 - "fall back", resulting in a **long day**

As **Empire** [follows](https://github.com/britned/empire-platform-api#-data-formats) the `Europe/Amsterdam` time, DST impacts all _Day Ahead_ and _Intraday_ Auctions, and Nominations for all three timescales. DST is managed within **Empire** as follows:

* On the _last Sunday of March_:
   - There will be **one less MTU** than usual because 02:00 to 03:00 will be skipped ("short day")
   - This will impact _Day Ahead_ and _Intraday 1_ Auctions 
   - This will impact _Long Term_, _Day Ahead_ and _Intraday_ Nominations
* On the _last Sunday of October_:
   - There will be **one more MTU** than usual because 02:00 to 03:00 will be duplicated ("long day")
   - This will impact _Day Ahead_ and _Intraday 1_ Auctions 
   - This will impact _Long Term_, _Day Ahead_ and _Intraday_ Nominations

# DST Testing Procedures 

> 💡 Make sure to follow the [Auction Schedule](https://training.empire.britned.com/auctions) to see the published _Day Ahead_ and _Intraday 1_ auctions for the "long" and "short" days that are impacted by DST!

Prior to _last Sunday of March_ and the _last Sunday of October_, BritNed will run certain test scenarios on the [TRAINING Environment](https://training.empire.britned.com/) of **Empire**. All registered Participants can freely take part of the different Testing Scenarios through either the GUI or the dedicated API endpoints as described in the [[Auctions]] and [[Nominations]] sections. BritNed will notify all Market Participants prior to conducting the DST Testing Scenarios. The generic testing regime is as follows:

* **publish & open the _Day Ahead_ and _Intraday 1_ Auction** for the "long" or "short" day impacted by the DST change
* Market Participants are able to **place bids for the _Day Ahead_ or _Intraday 1_ Auctions** through the GUI or the API 
* BritNed will **allocate the _Day Ahead_ and _Intraday 1_ Auctions** well ahead of time, to ensure that every Market Participant that submitted bids get their Transmission Rights allocated 
* following the successful allocations of the _Day Ahead_ and the _Intraday_ Transmission Rights, Market Participants will be able to **submit either _Day Ahead_ or _Intraday_ Nominations** to the "long" or "short" day as long as Transmission Rights were allocated using either the GUI or the API

Market Participants can freely use the GUI for submitting bids for the _Day Ahead_ and the _Intraday 1_ auction, alongside with submitting _Long Term_, _Day Ahead_, _Intraday_ Nominations as well as long as there are respective Transmission Rights allocated for the relevant Timescales MTU for the given Delivery Day

# Submitting _Day Ahead_ and _Intraday_ Bids

You need to use the [`submitDayAheadOrIntraDayAuctionBids`](https://britned.github.io/empire-platform-api/#/auction/submitDayAheadOrIntraDayAuctionBids) endpoint to submit _Day Ahead_ or _Intraday_ bids.

DA / ID bids are grouped in so-called _Bid Groups_, encompassing a set of bid prices and requested capacities for the auction's MTUs. You can add an arbitrary number of _Bid Groups_, as long as the requested capacity and/or the bid price differs between them for the same MTU.

> 💡 Read the article on [_Day Ahead_ and _Intraday_ bidding](https://github.com/britned/empire-platform-api/wiki/Auctions#day-ahead-and-intraday-bidding) for more details and information about the Bidding process

As the Backend works in `UTC` _(which is not impacted by DST)_ it is required that: 

* on a "short" day _(last Sunday of March)_ the API request includes 
   - 23 MTUs for the _Day Ahead_ Auction 
   - 7 MTUs for the _Intraday 1_ Auction
* on a "long" day _(last Sunday of October)_ the API request includes 
   - 25 MTUs for _Day Ahead_ auction 
   - 9 MTUs for the _Intraday 1_ auction

The following sample payload illustrates submitting _Intraday_ bids for the 29th of October 2023 _("long day")_ for the first 5 MTUs between 00:00 to 04:00 _(as 02:00 to 03:00 is duplicated_):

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

| UTC   | MTU             | Bid capacity (MW) | Bid Price (EUR) |
| ----- | --------------- | ----------------: | --------------: |
| 22:00 | 00:00 - 01:00   | 5                 | 0.1             |
| 23:00 | 01:00 - 02:00   | 5                 | 0.1             |
| 00:00 | A 02:00 - 03:00 | 5                 | 0.1             |
| 01:00 | B 02:00 - 03:00 | 5                 | 0.1             |
| 02:00 | 03:00 - 04:00   | 5                 | 0.1             |

> ❗ Remember that when submitting a DA / ID bid request for an auction will always **overwrite any existing bids with the new payload!**

***
The following sample payload illustrates submitting _Intraday_ bids for the 31st of March 2024 _("short day")_ for the first 7 MTUs between 00:00 to 07:00 _(as 02:00 to 03:00 doesn't exist)_:

```json
{
  "bidGroups": [
    {
      "bids": [
        {
          "mtu": "2024-03-30T23:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T00:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T01:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T02:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T03:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T04:00:00.000Z",
          "value": {
            "price": 0.1,
            "capacity": 5000
          }
        },
        {
          "mtu": "2024-03-31T05:00:00.000Z",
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

The above payload creates 1 _Bid Group_ for the specified MTUs. Because of the clock going forward, the 02:00-03:00 MTU will be skipped: 

| UTC   | MTU             | Bid capacity (MW) | Bid Price (EUR) |
| ----- | --------------- | ----------------: | --------------: |
| 23:00 | 00:00 - 01:00   | 5                 | 0.1             |
| 00:00 | 01:00 - 02:00   | 5                 | 0.1             |
| 01:00 | 03:00 - 04:00   | 5                 | 0.1             |
| 02:00 | 04:00 - 05:00   | 5                 | 0.1             |
| 03:00 | 05:00 - 06:00   | 5                 | 0.1             |
| 04:00 | 06:00 - 07:00   | 5                 | 0.1             |
| 05:00 | 07:00 - 08:00   | 5                 | 0.1             |

> ❗ Remember that when submitting a DA / ID bid request for an auction will always **overwrite any existing bids with the new payload!**


# Submitting _Long Term_, _Day Ahead_ or _Intraday_ Nominations 

## Synchronising your system with **Empire**

To ensure that you submit valid nominations, it is recommended to first get the current Nominations for the desired Delivery Day, Timescale and Border Direction in order to [synchronise your system with Empire](https://github.com/britned/empire-platform-api/wiki/Nominations#synchronising-your-system-with-empire). Use the [`getTimescaleNominations`](https://britned.github.io/empire-platform-api/#/nomination/getTimescaleNominations) endpoint for this.

As the Backend works in `UTC` _(which is not impacted by DST)_ will return the **correct number of MTUs** for each Delivery Day, and these exact MTUs are required to be "sent back" when submitting Nominations for the respective Delivery Days.

* on a "short" day _(last Sunday of March)_ the API return will include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API return will include 
   - 25 MTUs for all Timescales 

## Submit Nominations through the JSON API

The [`submitTimescaleNominations`](https://britned.github.io/empire-platform-api/#/nomination/submitTimescaleNominations) endpoint provides a straightforward way to [submit your Organisation's Nominations](https://github.com/britned/empire-platform-api/wiki/Nominations#submit-nominations-through-the-json-api) via **Empire's** REST API.

As the Backend works in `UTC` _(which is not impacted by DST)_ you will need to send the **correct number of MTUs** for the respective Delivery Days: 

* on a "short" day _(last Sunday of March)_ the API request must include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API request must include 
   - 25 MTUs for all Timescales 
