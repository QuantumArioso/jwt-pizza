# Incident: 2026-12-02 19:41

## Summary

Between 19:40 and 19:49 UTC on December 2nd, one user (the only user purchasing pizzas at the time) encountered the inability to purchase pizzas. The event was triggered by a 3rd-party failure at 19:40 that day. The failure meant that pizzas could not be retrieved, so orders were not able to be fulfilled.

The event was detected by the Grafana metrics and logs system in place. The team started working on the event by reading the result message sent back from the pizza factory. This potentailly catastrophic incident affected 33% of users.

## Detection

This incident was detected when the 500 error alert was triggered and the developer was contacted. The developer was able to respond within a few minutes and resolve the issue. Another developer will be added to the team to also be on-call for future incidents and be able to help out.

## Impact

For 9 minutes between 19:40 UTC and 19:49 UTC on 12/02/26, our users experienced this incident.

This incident affected 1 customer (33% OF JWT Pizza USERS), who experienced an inability to purchase pizzas.

0 support tickets were submitted.

## Response

After receiving an email at 19:40 UTC, the developer came online at 19:45 UTC in Grafana. The developer traced the alerts to locate the error and quickly resolved it.

## Root cause

The 3rd-party pizza factory had an issue preventing pizzas from being ordered. We need to prevent future 3rd-party failures or develop our own system so this will not happen again.

## Resolution

The failure sent a message with a link to fix the factory. The developer identified that message in the Grafana alerts and quickly followed the link. The alerts then resolved and the users are able to purchase pizzas again.

## Prevention

This is the first incident that can be identified as having this root cause.

## Action items

1. Hire another developer to the team
2. Conduct chaos testing and the response to it. Use this information to add more alerts and/or a more robust response process
3. Consider building our own Pizza Factory instead of using a 3rd-party system
