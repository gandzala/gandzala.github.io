<!-- Stage: Outlining -->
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
Since Camunda 8.10, it also offers `businessId` with the same prerequisites and limitations. 
But there are some notable differences.

### Parameters missing from Message API
Both Correlate and Publish message APIs do not let you specify (nor they return) any of these parameters: 
`processDefinitionKey`, `processDefinitionId`, `processDefinitionVersion`, or `processDefinitionVersionTag`.
Instead, the APIs target all process definitions with
a message start event with the same message `name` 
in the given tenant.
If multiple versions of the process definition are deployed, the latest one is used.

You can work around this by making sure
each process definition (or even process definition version) within a tenant
gets a unique message `name`.
And I would refrain from mixing message `name`s for message start events with intermediate and boundary message events
unless you know what you are doing, see: [aggregator pattern](https://docs.camunda.io/docs/components/concepts/message-aggregation/).

Some other less used parameters like
`operationReference`, `startInstructions` and `runtimeInstructions`
are missing, too.

Last but not least, Create process instance API is the only way to set
[tags](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#tags)
to the process instance (and its children).

### Business ID
Since Camunda 8.10, we can send `businessId` with the message over the Correlate message API.
If the uniqueness enforcement is on, active process instances with the same `businessId`s are not allowed.

The behavior mimics
[Create process instance API](#create-process-instance-api)
except you do not get a handy 409 HTTP status code (or GRPC_STATUS_ALREADY_EXISTS) in case of a duplicate.
Instead, you get `404` and you have to read `detail` attribute in the response 
to make sure the reason is a duplicate message.

### Correlation key
A duplicate message with `correlationKey` set will not start another process instance
if the process instance started by the previous message is still active.

The behavior is similar to using `businessId` except the deduplication
works regardless of whether the uniqueness enforcement is on.
If you do not want multiple (root) process instances with the same business ID
to be active at the same time, set `correlationKey` to the same value as `businessId`
and you do not have to rely on server configuration anymore.

### Summary

The only advantages the Correlate message API has over Create process instance API are:
* `correlationKey` parameter enables us to get a similar effect
  to using `businessId` with the uniqueness control without having to turn it on.
* A single message can target multiple process definitions at once.
  This being a feature and your worst nightmare depending on how you use it.

Otherwise, the API offers fewer parameters in the request and response and
requires the user to know more about message correlation.

---

TODO: Mention the API is blocking?
TODO: This also returns process instance ID, publish message not!
