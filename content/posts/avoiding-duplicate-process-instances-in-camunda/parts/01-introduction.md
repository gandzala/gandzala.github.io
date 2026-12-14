<!-- Status: Outlining -->
<!-- Purpose: Introduction to the problem, terminology and reader expectations. -->

## Introduction
TODO: Is there a better way to name this chapter?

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

### Terminology
In computer science,
[idempotency](https://en.wikipedia.org/wiki/Idempotence)
usually refers to operations that
> can be applied multiple times
> without changing the result beyond the initial application.

In practice, this is often too strong (and expensive) requirement.

We will consider two calls to be *duplicates* if they carry
the same *idempotency* or *deduplication* key.
The calls do not have to be exact copies.

If an operation is *idempotent* only for a limited time,
I will refer to such property as *deduplication* and the time window
as the *deduplication* window.

Note that Camunda's documentation use idempotency to describe deduplication as well.
