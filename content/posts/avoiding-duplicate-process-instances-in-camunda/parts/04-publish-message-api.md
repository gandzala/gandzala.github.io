<!-- Stage: Drafting -->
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

The Publish message API is similar to
the Correlate message API,
but it is fire-and-forget.
All the caller gets is a confirmation the message had been received, 
persisted, and will be acted upon by Zeebe engine.
On the other hand, the API offers two more parameters: `timeToLive` and `messageId`.
All messages published using this API will be stored in Zeebe's message buffer
for a period defined by `timeToLive` before they expire.

The API is therefore used by many connectors like for example:
[Kafka connector](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/kafka/),
[RabbitMQ connector](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/rabbitmq/),
[Amazon SQS inbound connector](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/amazon-sqs-inbound/),
[Amazon SNS inbound connector](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/amazon-sns-inbound/),
[HTTP Webhook connector](https://docs.camunda.io/docs/components/connectors/protocol/http-webhook/)
(in asynchronous response mode).

### Message ID
If a message has a `messageId` set,
a duplicate message will be rejected with a `409` HTTP status code
(or `GRPC_STATUS_ALREADY_EXISTS`)
if the previous message (with 
the same `messageId`, `name`, `correlationKey`, and `tenantId`)
is still in the buffer.

It does not matter if the previous message already started a process instance,
or it was correlated to an intermediate or boundary message event.
If a message has `timeToLive > 0`,
it will stick in the buffer until it expires.
During that time, any other message with 
the same `messageId`, `name`, `correlationKey`, and `tenantId`
will be rejected.

Note that REST and gRPC APIs use `timeToLive = 0` as default.
But 
[Camunda Spring Boot Starter](https://docs.camunda.io/docs/apis-tools/camunda-spring-boot-starter/getting-started/)
and [Connectors runtime](https://docs.camunda.io/docs/components/connectors/custom-built-connectors/connector-sdk/#runtime-environments)
that builds on it,
use `1h` as the default, see 
[`camunda.client.message-time-to-live`](https://docs.camunda.io/docs/apis-tools/camunda-spring-boot-starter/properties-reference/#camundaclientmessagetimetolive).
That affects the inbound connectors mentioned above, too.

### Zero time to live
If we set `timeToLive = 0`, 
it usually does not make sense to also set the `messageId`.
If the previous occurrence of the message and the duplicate
both use `timeToLive = 0`, the `messageId` has no effect.
You would have to send the message with `timeToLive > 0`
before sending it again with `timeToLive = 0`
for the `messageId` to have an impact.

The behavior of `businessId` and `correlationKey` is then similar as for
the Correlate message API.
Since the Publish message API is fire and forget, it returns quicker.
But the response will never contain extra information like `processInstanceKey`
or `409`/`GRPC_STATUS_ALREADY_EXISTS`.

### Instance started by a buffered message
If `timeToLive > 0`, we can use `messageId` to deduplicate messages
within a deduplication window set by `timeToLive`.

But there is an interesting edge case that might surprise some
when the buffered message also contains 
a `businessId` and the uniqueness control is enabled
or the message contains a `correlationKey`.

Imagine the following sequence of events:
1) The message starts a new process instance.
2) A duplicate message arrives such that:
    1) The duplicate message is not ignored.
       Either because `messageId` is not set or because 
       the previous message already expired from the buffer.
    2) The process instance started by the previous message is still active.
3) Consequently, the duplicate message is put into the buffer for `timeToLive`.
4) The process instance started by the previous message completes (or is canceled)
   before the duplicate message expires from the buffer.
5) As a result, the duplicate message starts a new process instance. 
   See
   [message-start buffering](https://docs.camunda.io/docs/components/concepts/messages/#message-start-buffering-with-uniqueness)
   and
   [message correlation](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-correlation).

Note that under these circumstances,
the duplicate process instance is not started when the duplicate message is published. 
It is started the moment the previous process instance completes or is canceled.

We can reduce the probability of this happening by setting `messageId`.
For example to the same value as `correlationKey`.
It will not, nevertheless, remove the threat completely.

TODO: Time diagram showcasing a process instance started by a buffered duplicate message.

On the other hand, if the messages that start a process instance:
* have `timeToLive > 0`,
* `messageId` set,
* do not contain a `correlationKey`, and
* either do not contain a `businessId` or the uniqueness control is disabled (default),

then messages are deduplicated only for `timeToLive` since the first message of its kind arrived.
Then any duplicate will immediately create a new process instance 
and start a new deduplication window.
Not ideal but much easier to explain, document and debug.

TODO: Is it possible to consume the duplicates with a non-interrupting event subprocess in the process?
      See: ExampleVacationApprovalProcess_consumeDuplicateMessages

### Summary

The Publish message API offers yet another optional mechanism for deduplication
on top of what the Correlate message API or Create process instance API offer.

If you set `timeToLive = 0`,
you get similar deduplication behavior as for the Correlate message API.

If you want a configurable deduplication window,
publish messages with `timeToLive` set to desired length of the deduplication window 
and `messageId` set to the deduplication key.

But be aware that you might get an
[instance started by a buffered message](#instance-started-by-a-buffered-message)
if you use `timeToLive > 0` and also set
* `correlationKey` or
* `businessId` with uniqueness control enabled.
