<!-- Status: Outlining -->
<!-- Purpose: Quick intro -->

In real life deployments, users might press a button more than once,
acknowledgement might get lost, a request might be retried.
One of the worst spots it can happen is when you start a new process instance.
Beside doing the same thing twice (e.g. processing an order, sending a notification),
duplicate instances can even lock each other out or cause confusion. 

In this article, I will list and compare different ways we can start
a process instance in Camunda 8.10 and what protection against duplicates
these methods offer.

Camunda 8.10 does not offer a truly idempotent way of starting a process instance
(nor it should).
In this article, I will list and compare all ways we can start
a process instance and what protection against duplicates these methods offer.
Especially how to a deduplication window differ under different circumstances. 

TODO: differ* used too many times.

TODO: Consider defining idempotent, deduplication window,
what active process instance means:
* executing,
* waiting at a user task, service task, timer or message catch event,
* stuck on an incident,
* banned after an internal engine error
In other words not completed or terminanted (canceled)