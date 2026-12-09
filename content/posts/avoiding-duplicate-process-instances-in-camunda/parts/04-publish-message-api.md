<!-- Stage: Outlining -->
<!-- Purpose: Discuss pros and cons of using Publish message API.
    Show different options and their effect. 
-->

## Publish message API

The Publish message  
[REST](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/publish-message/)
or 
[gRPC](https://docs.camunda.io/docs/apis-tools/zeebe-api/gateway-service/#publishmessage-rpc)
API starts the process instance from its
[Message start event](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-start-events):

{{< figure src="ExampleVacationApprovalProcess_messageStartEvent.png" alt="Example vacation approval process started by a message." width="968" align="center" >}}

The Correlate message API is blocking. You will not get a response until either
at least one process instance correlates or 
all Zeebe partitions confirm there is nothing to correlate with.

Publish message API is fire-and-forget.
All the caller gets is a confirmation the message had been received, persisted 
and will be acted upon by Zeebe engine.
But the API offers two more parameters: `timeToLive` and `messageId`.
All messages published using this API will be stored in Zeebe's message buffer
for a period defined by `timeToLive` before they expire.

### Message ID
If a message has a `messageId` set,
a duplicate message will be ignored
if the previous message (with the same `messageId`, `name` and `tenantId`)
is still in the buffer.

It does not matter if the previous message already started a process instance,
or it was correlated to an intermediate or boundary message event.
If a message has `timeToLive > 0`,
it will stick in the buffer until it expires.
During that time, any other message with the same `messageId`, `name` and `tenantId`
will be simply ignored.
TODO: Mention https://github.com/camunda/camunda/issues/25509 ?
TODO: Note that REST API default is not the same as Camunda SDK default.

Note that it does not make sense to set `messageId` unless you also set `timeToLive > 0`.

### Zero time to live
If we set `timeToLive = 0`, it does not make sense to also set the `messageId`.
The API allows it, but it changes nothing.

Also, the behavior of `businessId` and `correlationKey` is almost the same as for
the Correlate message API.
Since the Publish message API is fire and forget, it is faster,
but you will not get `processInstanceKey` in the response.

### Instance started by a buffered message
If `timeToLive > 0`, we can use `messageId` to deduplicate messages
within a predictable deduplication window set by `timeToLive`.

But there is an interesting edge case when combined with `businessId` or `correlationKey`
that might surprise some.

Imagine the following sequence of events:
1) A message with a `businessId`, `correlationKey`, or both starts a new process instance.
2) A duplicate message arrives such that:
    1) The duplicate message is not ignored.
       Either because `messageId` is not set or because 
       the previous message already expired from the buffer.
    2) The process instance started by the previous message is still active.
3) Consequently, the duplicate message is put into the buffer for `timeToLive`.
4) The process instance started by the previous message completes (or is canceled)
   before the duplicate message expires from the buffer.
5) As a result, the duplicate message starts a new process instance.

Note that the duplicate process instance is not started when the duplicate message is published.
Under these circumstances, 
it is started the moment the previous process instance completes or is canceled.

Note that we can reduce the probability of this happening by also setting `messageId`.
For example to the same value as `correlationKey`.
It will, nevertheless, not fix the issue.

If the messages do not contain `correlationKey` or `businessId`,
then messages are deduplicated only for `timeToLive` since the first message of its kind arrived.
Then any duplicate will immediately create a new process instance and start a new deduplication window.
Not ideal but much more predictable and easier to explain.

The same is true for messages with `businessId` but with uniqueness enforcement turned off.
But be careful when your application's behavior relies on the server configuration too much.

### Summary

The Publish message API offers yet another optional mechanism for deduplication
on top of what the Correlate message API or Create process instance API offer.

If you set `timeToLive = 0`,
you get similar deduplication behavior as for the Correlate message API.

If you want a predictable deduplication window,
publish messages such that the deduplication window size is set to `timeToLive`
and a deduplication key is set to `messageId`.

But be careful when using `timeToLive > 0` and also setting
* `correlationKey` or
* `businessId` with uniqueness enforcement on.

Since you might get an [Instance started by a buffered message](#instance-started-by-a-buffered-message).

---

TODO: Reference https://docs.camunda.io/docs/components/concepts/messages/ somewhere, too.
TODO: Mention not only prod but also test might cause issues. There is no way to delete buffered messages. Start a new tenant?

