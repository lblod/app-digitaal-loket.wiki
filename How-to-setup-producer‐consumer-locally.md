# Local producer-consumer setup

FOR SETUP GUIDE SCROLL DOWN

This guide will explain how to setup the consumer-producer flow locally. It will use app-digitaal-loket and app-subsidiedatabank as an example. In this situation app-digitaal-loket produces subsidie-submissions that app-subsidiedatabank wants to consume. This assumes that the producer already maintains a producer graph with the data that the subsidiedatabank wants to consume. We will be using docker-compose.override.yml to get things working. 

## Producer side

1. Checkout master or development
2. Recommended: Rsync data from DEV or QA server so that you have subsidies in your database. If no subsidie-submissions are present in your database when the initial sync happens then your publication graph will logically also not contain any subsidie-submissions. 

This is not a problem. You can manually create subsidy submission through the frontend of loket. Just make sure to trigger a healing job so that that subsidy submission gets put in the PUBLICATION_GRAPH

Triggering a healing-job:
```bash
# Dont forget to replace the container name if needed! (in this case ...-subsidies)
docker-compose exec delta-producer-background-jobs-initiator-subsidies wget --post-data "" http://localhost/healing-jobs
```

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

6. Check for data inside the PUBLICATION_GRAPH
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
2. 


