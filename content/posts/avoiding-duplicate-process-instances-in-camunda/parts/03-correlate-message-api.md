<!-- Stage: Drafting -->
<!-- Purpose: Discuss pros and cons of using Correlate message API.
    Show different options and their effect. 
-->

## Correlate message API

The Correlate message  
[REST](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/correlate-message/)
API starts the process instance from its
[Message start event](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-start-events):

{{< figure src="ExampleVacationApprovalProcess_messageStartEvent.png" alt="Example vacation approval process started by a message." width="968" align="center" >}}

When it comes to starting a new process instance, 
the Correlate message API works similarly to
[Create process instance API](#create-process-instance-api).
Both APIs are blocking.
They will not return a response until either a process instance is created or 
the request is rejected.
The Correlate message API will also return the key of
the process instance it started (with some exceptions mentioned below).
Since Camunda 8.10, it also offers `businessId` with the same prerequisites and limitations. 
But there are some notable differences.

### Parameters missing from Message API
Both Correlate and Publish message APIs do not let you specify 
(nor they return) any of these parameters: 
`processDefinitionKey`, `processDefinitionId`, `processDefinitionVersion`, or `processDefinitionVersionTag`.
Instead, the APIs target all process definitions with
a message start event with the same message `name` 
in the given tenant.
A single message could, therefore, start multiple process instances, see
[Message cardinality](https://docs.camunda.io/docs/components/concepts/messages/#message-cardinality).
If multiple versions of the process definition are deployed, the latest one is used.

You can work around this by making sure
each process definition (or even process definition version) within a tenant
uses a unique message `name`.
With some exceptions (e.g.
[message aggregation](https://docs.camunda.io/docs/components/concepts/message-aggregation/))
I would also refrain from mixing message `name`s for message start events 
with intermediate and boundary message events.
If a message correlates with other subscriptions,
the API will report success and return
the key of the first process instance the message correlated with.
Even if it did not start a new process instance.

Otherwise, a message that was unable to start a new process instance
might still get correlated elsewhere.

Some other less used parameters like
`operationReference`, `startInstructions` and `runtimeInstructions`
are missing, too.

Last but not least, Create process instance API is the only way to set
[tags](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#tags)
to the process instance (and its children).

### Business ID
Since Camunda 8.10, we can send `businessId` with the message over the Correlate message API.
If the uniqueness control is enabled, 
an attempt to create another process instances with the same
`businessId`, process definition and tenant will be rejected.
Even if the process instance was created using a different API or
[migrated from a different process definition](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#process-instance-migration).

The behavior mimics
[Create process instance API](#create-process-instance-api)
except you do not get a handy `409` HTTP status code 
(or `GRPC_STATUS_ALREADY_EXISTS`) in case of a duplicate.
Instead, you get `404` and you have to read `detail` attribute in the response 
to make sure the reason is a duplicate message.
If it does not make sense to you,
note that the API does not know
whether your intention was to target a Message start event
or a different type of message event.
It has to work universally.

### Correlation key
A duplicate message with `correlationKey` set will not start another process instance
if the process instance started by the previous message is still active.

The behavior is similar to using `businessId`.
But the deduplication
works even if the uniqueness control is disabled (the default).
Similarly, it does not matter which API sent the message that started the process instance,
it will check only for `correlationKey`, process definition and tenant.
(Or at least it [should](https://github.com/camunda/camunda/issues/25509).)

### Summary

The only advantages the Correlate message API has over Create process instance API are:
* `correlationKey` parameter enables us to get a similar effect
  to using `businessId` with the uniqueness control without having to turn it on.
* A single message can target multiple process definitions at once.
  This being a feature or your worst nightmare depending on how you use it.

Otherwise, the API offers fewer parameters in the request and response and
requires the user to know more about
[messages](https://docs.camunda.io/docs/components/concepts/messages/)
and
[message correlation](https://docs.camunda.io/docs/components/modeler/bpmn/message-events/#message-correlation).
