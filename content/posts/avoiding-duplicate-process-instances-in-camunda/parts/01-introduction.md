<!-- Status: Outlining -->
<!-- Purpose: Quick intro -->

In real life deployments, users might press a button more than once,
acknowledgement might get lost, a request might be retried.
One of the worst spots it can happen is when you start a new process instance.
Beside doing the same thing twice (e.g. processing an order, sending a notification),
duplicate instances can write over a single entity or lock each other out. 

Camunda 8.10 does not offer a truly
[idempotent](https://en.wikipedia.org/wiki/Idempotence)
way of starting a process instance
(nor I think it should).
It offers multiple APIs capable of starting a process instance with
varying degrees of protection against duplicate requests.
I will do my best to explain the differences,
what are the implications of using one over the other
and help you to choose the right one for you.


--- 
### TODO: Terminology
I will refer to idempotency as it is usually described in computer science:
[mathematicians](https://en.wikipedia.org/wiki/Idempotence):
> Idempotent operation can be applied multiple times
> without changing the result beyond the initial application.

If an operation is "idempotent" only for a limited time,
I will refer to it a deduplication and deduplication window.

Note that Camundna's documentation use idempotency to describe deduplication as well.

TODO: Note that different API require different permissions. I do not talk about that. Or will I?

TODO: Consider defining idempotent, deduplication window, deduplication key


TODO: There are other ways a process instance can be created. For example, call activity or timer. We ignore those.