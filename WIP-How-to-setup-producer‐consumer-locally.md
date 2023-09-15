# Local producer-consumer setup

When wanting to consume data from one app into another one you will need different services.

## Producer side

Let's start with the setup on the producer side. There are 2 essential services that you must have to make the consumer-producer flow work. The first one is the `lblod/delta-producer-background-jobs-initiator` and the second one is the `delta-producer-publication-graph-maintainer-submissions`

### Background job initiator
service: `lblod/delta-producer-background-jobs-initiator`

This service, as the title might suggest, initiates a background "job". This simply means that on an interval basis (e.g. every saterday morning)

### Publication graph maintainer