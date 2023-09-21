# Fetching _Aggregated Nominations_

To view your _Aggregated Nominations_ as a Participant user using the [`getAggregatedNominations`](https://britned.github.io/empire-platform-api/#/nomination/getAggregatedNominations) endpoint, it is required to supply the following parameters to the request. The endpoint specification does not outline these as it is for general use so please follow the below additional steps:

* specify a "Delivery Day" which fits your query in the `deliveryDay` query parameter
* always use the `TIMESCALE` option for the `type` query parameter
* always include the `timescaleTypes` query parameter, with at least one timescale
  - use the parameter 3 times for aggregated all 3 timescales
* always include the `X-Participant-Ids` header parameter, with your [Participant ID](https://github.com/britned/empire-platform-api#-what-is-participant-id) as its single value

An example request by a Participant would look like this:

```bash
curl -X 'GET' \
  'https://<api_base_url>/v1/nominations/aggregated?deliveryDay=2022-01-04&type=TIMESCALE&timescaleTypes=LONG_TERM_NOMINATION&timescaleTypes=DAY_AHEAD_NOMINATION&timescaleTypes=INTRA_DAY_NOMINATION' \
  -H 'accept: application/json' \
  -H 'X-API-Key: <your_api_key>' \
  -H 'X-Participant-Ids: <your_participant_id>'
```

and result in the `AggregatedNominations` schema to be returned with a 200 OK response code

> 💡 Please do keep in mind that this will only return your Participant organisation's _Aggregated Nominations_. In case you need to see what is BritNed's overall _Aggregated Netted Nominations_, please use the [`getPublicAggregatedNominationsOverview`](https://britned.github.io/empire-platform-api/#/public-nominations/getPublicAggregatedNominationsOverview) endpoint.






