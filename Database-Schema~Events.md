# /model/getEvents
## Description
Gets a list of events.
## Inputs
* @param {number} count (optional) the number of events to return
* @param {boolean} upcoming (optional) tells method to get future events
* @param {boolean} ongoing (optional) tells method to get current events
* @param {boolean} continuous (optional) tells method to get events that will always be active
## Returns
Events ordered by their descriptions.
`await db("event").select("*").orderBy(order_by, "desc");`
# /model/createEvent
## Description
Creates an event and stores it.
## Inputs
* @param {Event} e (mandatory) The Event object being created