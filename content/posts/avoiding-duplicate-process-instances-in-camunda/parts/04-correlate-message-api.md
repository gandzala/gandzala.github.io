<!-- Stage: Outlining -->
<!-- Purpose: Discuss pros and cons of using Correlate message API.
    Show different options and their effect. 
-->

## Correlate message API

The Correlate message  
[REST](TODO)
or 
[gRPC](TODO)
API starts the process instance from its
[Message start event](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-start-events):

TODO: reuse figure from the previous chapter
{{< figure src="../ExampleVacationApprovalProcess.png" alt="Example vacation approval process." width="968" align="center" >}}

The Correlate message API offers similar capabilities to the Publish message API.
The main difference is that the Correlate message API does not allow you to set `timeToLive`
and acts as if it is zero. That has two implications:
1) You cannot set `messageId` (since using `messageId` with `timeToLive = 0` does not make sense).
2) If correlation is successful, it will return the first process instance key the message correlated with.

Note that the operation is longer fire-and-forget, but it is blocking.
TODO: Can its blocking nature be used to achieve deduplication?

If you want to achieve the same effect as Create process instance API using Correlate message API,
set `businessId` as if you were using the Create process instance API,
and leave `correlationKey` empty.
The only difference is then that you won't get the 409 status code for the duplicate.
Publish message API is fire-and-forget.

If you would like the same behavior but without needing to turn the uniqueness enforcement on,
set `businessId` and `correlationKey` to the same deduplication key.

TODO: This also returns process instance ID, publish message not!
