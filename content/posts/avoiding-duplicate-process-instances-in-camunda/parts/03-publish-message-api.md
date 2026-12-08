<!-- Stage: Outlining -->
<!-- Purpose: Discuss pros and cons of using Publish message API.
    Show different options and their effect. 
-->

## Publish message API

The Publish message  
[REST](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/publish-message/)
or 
[gRPC](TODO)
API starts the process instance from its
[Message start event](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-start-events):

TODO: new figure with message start event
{{< figure src="../ExampleVacationApprovalProcess.png" alt="Example vacation approval process." width="968" align="center" >}}

TODO: Mention publish message API can be used to trigger intermediate message events as well,
      but we are interested only in Message start events.
      Also, we assume if the first message was sent with some combination of parameters `timeToLive`, `messageId`, `correlationKey`, and `businessId`,
      each duplicate would use the same combination. (Unless stated otherwise?)
      Also, note that only messages with the same `name` and targeting the same tenant are deduplicated.

If we use publish message API, there are actually three mechanisms
that can be used to ignore duplicate calls.

### Business ID
Since Camunda 8.10, we can send `businessId` with the message.

If the uniqueness enforcement is off (the default), duplicate `businessId`s are allowed.
Therefore, whenever I will be talking about `businessId`, I will assume uniqueness enforcement is on.
TODO: is the previous sentence necessary?

If `timeToLive` of the message we publish equals to zero (the default value),
the behavior mimics
[Create process instance API](#create-process-instance-api)
except you do not get HTTP 409 or GRPC_STATUS_ALREADY_EXISTS in case of a duplicate.
TODO: How to write TTL = 0? Zero, 0, PT0S, `timeToLive = 0` other? What the docs use?

I will discuss the impact of setting `timeToLive > 0` later.

### Correlation key
A duplicate message with `correlationKey` set and `timeToLive = 0`
will not start another process instance
if the process instance started by the previous message is still active.

The behavior is similar to using `businessId` except the deduplication
works regardless of whether the uniqueness enforcement is on.
For that reason, if you want to start a process instance with a business ID set
and you also want to make sure a duplicate instance is not running at the same time,
I suggest sending a message with both `correlationKey` and `businessId` set to the same value.
Regardless your uniqueness enforcement setting.
TODO: Reword. Shorten sentences.

### Message stays buffered for longer than the process instance is active
TODO: We need shorter heading

If `timeToLive` is greater than zero, 
there is an interesting edge case that might surprise some.

Assume the following sequence of events:
1) A message with a `businessId`, `correlationKey`, or both starts a new process instance.
2) A duplicate message arrives such that:
   1) The duplicate message is not ignored.
      Either because `messageId` is not set or because the previous message already expired from the buffer.
   2) The process instance started by the previous message is still active.
3) Consequently, the duplicate message is put into the buffer for `timeToLive`.
4) The process instance started by the previous message completes (or is canceled) 
   before the duplicate message expires from the buffer.
5) As a result, the duplicate message starts a new process instance.

Note that the duplicate process instance is not started when the duplicate message is published.
Under these circumstances, it is started the moment the previous process instance completes (or is canceled).

### Message ID
A message with `messageId` set will be ignored
if another message with the same `messageId` is found in the buffer.

It does not matter if the previous message already started a process instance, 
or it was correlated to an intermediate message event.
If the previous message has `messageId` set,
it will stick in the buffer until it expires (i.e. `timeToLive` is reached).
During that time, any other message with the same `messageId` (and `name` and targeting the same tenant, TODO: move this note elsewhere?)
will be simply ignored.
TODO: Mention https://github.com/camunda/camunda/issues/25509 ?
TODO: If mentioned, move to the top?

The first interesting implication is that
it does not make sense to set `messageId` unless you also set `timeToLive > 0`. 

The second implication is that setting `messageId` with `timeToLive > 0` makes the case described in
[todo](#message-stays-buffered-for-longer-than-the-process-instance-is-active)
less likely to happen.
You can set `messageId` to the same value as `correlationKey`, for example.

### Summary

If you want to achieve the same effect as Create process instance API using Publish message API,
set `businessId` as if you were using the Create process instance API, 
set `timeToLive` to zero and leave `correlationKey` and `messageId` empty.
The only difference is then that you won't get the 409 status code for the duplicate.
Publish message API is fire-and-forget.

If you would like the same behavior but without needing to turn the uniqueness enforcement on,
set `businessId` and `correlationKey` to the same deduplication key,
set `timeToLive` to zero and leave `messageId` empty.

If you want to set a predictable deduplication window,
use Publish message API with `messageId` set to the deduplication key
and `timeToLive` set to the size of the deduplication window.
Do not rely on `correlationKey` or `businessId` for deduplication after the first message expire,
because you might run into that weird edge case described in
[todo](#message-stays-buffered-for-longer-than-the-process-instance-is-active)

---

TODO: Correlate message vs publish message.
