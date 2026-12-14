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
* the [uniqueness enforcement](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#uniqueness-control)
  is enabled and
* a [root process instance](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#uniqueness-control)
  with the same `businessId`, process definition, and tenant is still active.

The `businessId` parameter serves here as a deduplication key
and is available since Camunda 8.9.

If there is a duplicate process instance still active,
the caller gets a handy `409` HTTP status code or `GRPC_STATUS_ALREADY_EXISTS`.

But the length of the deduplication window is, therefore, 
fully dependent on the execution of the process instance 
or when it is canceled.
As an example, imagine the process above gets optimized like this:

{{< figure src="ExampleVacationApprovalProcess_v2.png" alt="Example vacation approval process with auto-rejection." width="845" align="center" >}}

It is a valid improvement of the initial process
since there was no indication that we expect the process to run "a bit longer".
But in this version, if the automatic rejection path 
can finish before the duplicate call arrives,
a duplicate process instance is created.

Note that process instance is considered active even if
it is waiting for something (like a user task, timer or message)
or it is stuck with an unresolved 
[incident](https://docs.camunda.io/docs/components/concepts/incidents/).
But a process instance that has been
[canceled](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/cancel-process-instance/)
is no longer considered active.
Therefore, an admin operation can cut your deduplication window
short as well.

### Summary

The most feature rich API for starting a new process instance.

Unfortunately, there are only two mechanism we can achieve any deduplication.
Either by enabling the uniqueness enforcement 
and using `businessId` as a deduplication key.
Or TODO: Describe self-killing the process instance. Mention it has a license implications.

