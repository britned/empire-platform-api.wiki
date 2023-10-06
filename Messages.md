Empire uses various messages to communicate system-wide or participant-specific updates to its users.
On the UI, the messages are available under [here](https://empire.britned.com/messages). They are split into a `General System Messages` and an `Organisation Inbox` part. Both are also available via the API, so that the messages can be pulled by your external system to ensure that relevant notifications are received by your organisation in a timely and customised manner.

It is recommended to poll the endpoints no more frequently than every 5 seconds - as this should be sufficient to be up to date and also not risk the exceeding of any API rate limits.

# General Messages #
General Messages contains system-wide announcements that might be relevant to all participants. Such messages can be about:
* Auctions being published and moving statuses
* Nomination windows opening and closing
* Buy-Now offers being published
* Nomination window overrides

The General Messages can be accessed via the [getSystemMessages](https://britned.github.io/empire-platform-api/#/messages/getSystemMessages) endpoint.
When querying this endpoint, please ensure to have all mandatory query parameters correctly selected.

# Participant Inbox #
The Participant Inbox contains messages related to your organisation specifically, including:
* Changes in auction statuses that your organisation has participated in
* Bids submitted by someone in your organisation
* Nominations submitted by someone in your organisation
* Curtailment action taken on your Transmission Rights and / or nominations

The Participant Inbox can be queried via the [getParticipantMessages](https://britned.github.io/empire-platform-api/#/messages/getParticipantMessages) endpoint. This will fetch all messages fitting the search criteria.

***

The [getParticipantUnreadMessages](https://britned.github.io/empire-platform-api/#/messages/getParticipantUnreadMessages) fetches the number of your unread messages.
Keep in mind, that if you poll the above, `getParticipantMessages` endpoint frequently, this number will always stay 0 (or a low number) as each poll to the `getParticipantMessages` endpoint zeroes this number!