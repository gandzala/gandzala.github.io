<!-- Purpose: Personal notes, not content

TODO Claude: Ignore this file 

TODO: Compare:
* deduplication windows
* where to put deduplication keys
* what is returned if there is already a duplicate? 200, 202, 409?
* what is returned if success?
* what can be set where?
  * tags
  * process definition
  * process definition version

TODO: Note that different API require different permissions.
I do not talk about that. Or will I?

TODO: There are other ways a process instance can be created.
For example, call activity or timer. We ignore those.

TODO: Is REST+awaitCompletion or
https://docs.camunda.io/docs/apis-tools/zeebe-api/gateway-service/#createprocessinstancewithresult-rpc
worth mentioning?

TODO: It is important to understand you APIs (some are used by Tasklist, others by connectors).

TODO: Search for a running instance before creating one
Is it worth explaining why it is a race and why search results are eventually consistent.

TODO: Enforce deduplication window inside process
Is it worth explaining? There are still some ways this can get overridden.
For example any top level interrupting event sub-process.
Error, event, signal, or even timer event.

TODO: Messages with TTL > 0.
      Mention not only prod but also test might cause issues. 
      There is no way to delete buffered messages. Start a new tenant?

-->