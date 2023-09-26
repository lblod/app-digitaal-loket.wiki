# Local producer-consumer setup

FOR SETUP GUIDE SCROLL DOWN

This guide will explain how to setup the consumer-producer flow locally. It will use app-digitaal-loket and app-subsidiedatabank as an example. In this situation app-digitaal-loket produces subsidie-submissions that app-subsidiedatabank wants to consume. This assumes that the producer already maintains a producer graph with the data that the subsidiedatabank wants to consume. 

## Producer side

### General overview of services

The producer side relies on 2 services. The first one is the `lblod/delta-producer-background-jobs-initiator` and the second one is the `lblod/delta-producer-publication-graph-maintainer-submissions`

### Background job initiator
service: `lblod/delta-producer-background-jobs-initiator`

This services initiates a background "job". This simply means that on an interval basis (e.g. every saterday morning) a certain type of job gets created in the database ( a job is just a triple in the database that triggers a function ). Types of jobs are initialPublicationGraphSyncJobOperation or healingJobOperation. More information in the service readme itself. The main this to remember is that the background job initiator is resposible of starting a sync job and possible a healing job.

```yaml
delta-producer-background-jobs-initiator-subsidies:
    image: lblod/delta-producer-background-jobs-initiator:latest
    environment:
      JOBS_GRAPH: "http://mu.semte.ch/graphs/organizations/141d9d6b-54af-4d17-b313-8d1c30bc3f5b/LoketAdmin" # Graph in which to insert the job triple
      DUMP_FILE_CREATION_JOB_OPERATION: "http://redpencil.data.gift/id/jobs/concept/JobOperation/deltas/deltaDumpFileCreation/subsidies" #  Specifies the dump file task operation
      INITIAL_PUBLICATION_GRAPH_SYNC_JOB_OPERATION: "http://redpencil.data.gift/id/jobs/concept/JobOperation/deltas/initialPublicationGraphSyncing/subsidies" # Specifies the initial sync task operation
      HEALING_JOB_OPERATION: "http://redpencil.data.gift/id/jobs/concept/JobOperation/deltas/healingOperation/subsidies" # Specifies the healing task operation
      CRON_PATTERN_DUMP_JOB: "0 0 5 * * 6" # Start dump job weekly on saturday
      CRON_PATTERN_HEALING_JOB: "0 0 4 * * *" # Starts healing job everyday at 4 AM
      START_INITIAL_SYNC: "false" # This determins if a sync should start right away or not. If not, next sync will be determined by CRON_PATTERN_DUMP_JOB
    labels:
      - "logging=true"
    restart: always
    logging: *default-logging
```

### Publication graph maintainer
service: `lblod/delta-producer-publication-graph-maintainer-submissions`

The publication graph mainter is responsible of mainting the database publication graph. In the case of subsidies, app-digitaal-loket has a publication graph called `http://redpencil.data.gift/id/deltas/producer/loket-subsidies`. 

```
  delta-producer-publication-graph-maintainer-subsidies:
    image: lblod/delta-producer-publication-graph-maintainer:0.15.1
    environment:
      MAX_BODY_SIZE: "50mb"
      JOBS_GRAPH: "http://mu.semte.ch/graphs/organizations/141d9d6b-54af-4d17-b313-8d1c30bc3f5b/LoketAdmin"
      RELATIVE_FILE_PATH: "deltas/subsidies"
      PUBLICATION_GRAPH: "http://redpencil.data.gift/id/deltas/producer/loket-subsidies"
      HEALING_JOB_OPERATION: "http://redpencil.data.gift/id/jobs/concept/JobOperation/deltas/healingOperation/subsidies"
      INITIAL_PUBLICATION_GRAPH_SYNC_JOB_OPERATION: "http://redpencil.data.gift/id/jobs/concept/JobOperation/deltas/initialPublicationGraphSyncing/subsidies"
      QUEUE_POLL_INTERVAL: 3000
      USE_VIRTUOSO_FOR_EXPENSIVE_SELECTS: "true" # some queries are just too expensive
      SKIP_MU_AUTH_INITIAL_SYNC: "true"
      HEALING_PATCH_GRAPH_BATCH_SIZE: 500
      UPDATE_PUBLICATION_GRAPH_SLEEP: 200
      SERVE_DELTA_FILES: "true"
      DELTA_INTERVAL_MS: 10000
      PRETTY_PRINT_DIFF_JSON: "true"
      PUBLICATION_VIRTUOSO_ENDPOINT: "http://publication-triplestore:8890/sparql"
      PUBLICATION_MU_AUTH_ENDPOINT: "http://publication-triplestore:8890/sparql"
      SUDO_QUERY_RETRY_FOR_HTTP_STATUS_CODES: "404"
      PUBLISHER_URI: "http://data.lblod.info/services/delta-producer-publication-graph-maintainer-subsidies"
      FILES_GRAPH: "http://redpencil.data.gift/id/deltas/producer/subsidies-deltas"
      ACCOUNT: "http://data.lblod.info/foaf/account/id/4171b7a5-a4d6-42d0-bf37-f97b135fb885"
```