<!-- Stage: Outlining -->
<!-- Purpose: Discuss pros and cons of using Create Process Instance API.
    Show different options and their effect. 
-->

## Create process instance API

The Create process instance 
[REST](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/create-process-instance/)
or 
[gRPC](https://docs.camunda.io/docs/apis-tools/zeebe-api/gateway-service/#createprocessinstance-rpc)
API starts the process instance from its
[None event](https://docs.camunda.io/docs/components/modeler/bpmn/none-events/):

{{< figure src="ExampleVacationApprovalProcess.png" alt="Example vacation approval process." width="645" align="center" >}}

For each invocation of the API, a new process instance is created
unless:
* The [uniqueness enforcement](TODO link)
  is enabled,
* you use `businessId` parameter as a deduplication key, and
* the process instance is still active.

If there is a duplicate process instance still active,
the caller gets a nice 409 HTTP status code or GRPC_STATUS_ALREADY_EXISTS.

But there is no lower limit on how short the deduplication window could get.
As an example, imagine the initial process gets optimized like this:

{{< figure src="ExampleVacationApprovalProcess_v2.png" alt="Example vacation approval process with auto-rejection when there are no vacation days left." width="845" align="center" >}}

It is a valid improvement of the initial process
since there was no indication that we expect the process to run "a bit longer".
But in this version, if the time difference between the two duplicate calls is less than
it would take to run three job workers, you risk creating a duplicate process instance.

---

TODO: Mention that if uniqueness enforcement is off, you can get the same effect using Publish Message ID with correlationKey = businessId and TTL = 0. 
TODO: how about REST+awaitCompletion or https://docs.camunda.io/docs/8.9/apis-tools/zeebe-api/gateway-service/#createprocessinstancewithresult-rpc

TODO: Truly idempotent start - transactional inbox?
TODO: Honorable mention: adding timers to make sure process instance stays alive long enough. Issue, you have to add the timers everywhewre, because there might be multiple process ends, annd you have to also cover BPMN errors thrown from the inside…

