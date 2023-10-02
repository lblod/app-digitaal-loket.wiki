# Local producer-consumer setup

This guide will explain how to setup the consumer-producer flow locally. It will use app-digitaal-loket and app-subsidiedatabank as an example. In this situation app-digitaal-loket produces subsidie-submissions that app-subsidiedatabank wants to consume. This assumes that the producer already maintains a producer graph with the data that the subsidiedatabank wants to consume. We will be using docker-compose.override.yml to get things working. 

## Producer side

1. Checkout master or development
2. Recommended: Rsync data from DEV or QA server so that you have subsidies in your database. If no subsidie-submissions are present in your database when the initial sync happens then your publication graph will logically also not contain any subsidie-submissions. 

This is not a problem. You can manually create subsidy submission through the frontend of loket. Just make sure to trigger a healing job so that that subsidy submission get detected and put in the PUBLICATION_GRAPH

Triggering a healing-job:
```bash
# Dont forget to replace the container name if needed! (in this case ...-subsidies)
docker-compose exec delta-producer-background-jobs-initiator-subsidies wget --post-data="" http://localhost/healing-jobs
```

tip: app-digitaal-loket has the dashboard app running on port 85. There you can see if the healing job was successfull or not. Make sure to login as ABB! http://localhost:85/jobs?operationValue=healing. 

3. Add the following `docker-compose.override.yml` file
```yml
services:
  delta-producer-background-jobs-initiator-subsidies:
    environment:
      START_INITIAL_SYNC: 'true' # We want to start a sync job as soon as the app starts
      # KEY: "subsidy-key" Optional if you want to protect the PUBLICATION_GRAPH

```

4. run `docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.override.yml up -d`
5. Check the logs: `docker-compose logs --tail=100 -f delta-producer-publication-graph-maintainer-subsidies` 
 
   If you see the logs moving very fast then the task is still running and you will have to wait for it to finish. The task is finished when their are no remaining tasks in the queue. You should see the following line:
  `default-processing-queue: Remaining number of tasks 0`

6. Check for data inside the PUBLICATION_GRAPH.
   !important: your stack might be running a seperate publication-database!
   ```sparql
   SELECT (COUNT(*) AS ?tripleCount)
   WHERE {
     GRAPH <http://redpencil.data.gift/id/deltas/producer/subsidies-deltas> {
       ?subject ?predicate ?object
     }
   }
   ```
## Consumer side

1. Checkout master or development
2. Add the following `docker-compose.override.yml` file
```yml
services:
  subsidies-consumer:
    environment:
      DCR_SYNC_BASE_URL: 'http://my-ip:90/' # replace my-ip by your machines ip (hostname -I | awk '{print $1}')
      DCR_DISABLE_DELTA_INGEST: "true"
      DCR_DISABLE_INITIAL_SYNC: "false"
      DCR_WAIT_FOR_INITIAL_SYNC: 'false'
      # KEY: "subsidy-key" Optional if the producer is protected
      # DCR_SYNC_LOGIN_ENDPOINT: http://my-ip:90/sync/subsidies/login' # replace ip and endpoint
      # DCR_START_FROM_DELTA_TIMESTAMP: "2020-01-01T16:26:00.596Z" #optional, also consume data in the past as early as 2020. 

```

   


