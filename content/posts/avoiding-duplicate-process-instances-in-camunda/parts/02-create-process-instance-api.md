<!-- Stage: Drafting -->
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
* the [uniqueness control](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#uniqueness-control)
  is enabled and
* a [root process instance](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#uniqueness-control)
  with the same `businessId`, process definition, and tenant is still active.

The `businessId` parameter serves here as a deduplication key
and is available since Camunda 8.9.

If there is a duplicate process instance still active,
the caller gets a handy `409` HTTP status code or `GRPC_STATUS_ALREADY_EXISTS`.

### Business ID as deduplication key

If you want to use `businessId` for deduplication,
you have to enable uniqueness control.
But that has other implications:
* The configuration is shared by the entire cluster (SaaS) or a physical tenant (Self-Managed).
* It is applied retroactively.
* It disables [late Business ID assignment](https://docs.camunda.io/docs/components/concepts/process-instance-creation/#late-business-id-assignment).
* The partition for the new process instance is determined deterministically
  by hashing the business ID and may result in uneven distribution of
  instances across partitions if business IDs are not well distributed.

### Variable deduplication window

Also, the length of the deduplication window is 
fully dependent on the execution of the process instance 
or when it is canceled.
As an example, imagine the process above gets optimized like this:

{{< figure src="ExampleVacationApprovalProcess_v2.png" alt="Example vacation approval process with auto-rejection." width="845" align="center" >}}

It is a valid improvement of the initial process
since there was no indication that we expect the process to run "a bit longer".
But in this version, if the automatic rejection path 
can finish before the duplicate call arrives,
a duplicate process instance is created.

Note that a process instance is considered active even if
it is waiting for something (like a user task, timer or message)
or it is stuck with an unresolved 
[incident](https://docs.camunda.io/docs/components/concepts/incidents/).
But a process instance that has been
[canceled](https://docs.camunda.io/docs/apis-tools/orchestration-cluster-api-rest/specifications/cancel-process-instance/)
is no longer considered active.
Therefore, an admin operation can cut your deduplication window
short as well.

### Self-termination

If you cannot or do not want to use `businessId` for deduplication 
and still want to use the API,
you have to deal with the duplicates during the process execution.

This is an example of a process that detects if it is a duplicate
and discards itself if needed:

{{< figure src="ExampleVacationApprovalProcess_discardDuplicates.png" alt="Example vacation approval process self-discarding duplicates." width="475" align="center" >}}

Note that the business logic is neatly tucked in the sub-process
because we have to make sure no other parallel logic (like an event subprocess)
gets executed before the process instance claims its deduplication key
in an external database.

When designing the claim operation, 
keep in mind that it must be:
* atomic because duplicate process instances 
  might execute it in parallel
* idempotent (for the given process instance) because a job
  might be 
  [executed more than once](https://docs.camunda.io/docs/components/best-practices/development/writing-good-workers/#write-idempotent-workers).

Just be aware that even these automatically discarded process instances count
towards the
[usage metrics](https://docs.camunda.io/docs/reference/data-collection/usage-metrics/)
that impact pricing.

On the bright side, you are in full control of the length of the deduplication window.
And it can be forever.

### Summary

The most feature rich API for starting a new process instance.
Unfortunately, deduplication may or may not be one of them.
You either have to use
[business ID as a deduplication key](#business-id-as-deduplication-key)
(with its many limitations and side effects)
or implement a
[self-termination](#self-termination)
logic to your process that requires an external database.
