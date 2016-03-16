# Web Service Overview
[list of all(?) services](https://ws.parlament.ch/odata.svc/)

## Output Types
* XML (default) example: https://ws.parlament.ch/odata.svc/Party
* JSON example: https://ws.parlament.ch/odata.svc/Party?$format=json

## Data Description
* [DataModel](https://ws.parlament.ch/odata.svc/$metadata)

## Filters
Parameter `$filter=<expression>` can be used to pass the service a filter expression.
### Filter Syntax
A list containing a description of all operators can be found on [http://www.odata.org/](
http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398301) (I don't know the version used by the web service, link points to the latest one (4.0))

## Sort Order
Parameter `$orderby=<expression>` can be used to sort the result. Example: `$orderby=VoteEnd%20desc`