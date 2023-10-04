# Local producer-consumer setup

This guide will explain how to setup the consumer-producer flow locally. It will use app-digitaal-loket and app-subsidiedatabank as an example. In this situation app-digitaal-loket produces subsidie-submissions that app-subsidiedatabank wants to consume. This assumes that the producer already maintains a producer graph with the data that the subsidiedatabank wants to consume. We will be using docker-compose.override.yml to get things working. 

## Producer side

1. Checkout master or development
2. Create a new docker bridge network: `docker network create deltas-sync`
3. Add the following docker-compose.override.yml file:
```yml
services:
  # You want to add the identifier to the deltas-sync network 
  # In the delta-sync network this will alias the identifier as: "producer-identifier"
  identifier:
    networks:
      deltas-sync:
        aliases:
          - producer-identifier 
      default:
        aliases:
          - identifier

  delta-producer-publication-graph-maintainer-subsidies:
    environment:
      WAIT_FOR_INITIAL_SYNC: 'false' # dont preform an initial sync, just start ingesting data from now()
      KEY: "subsidy-key" # the key that protects the publication endpoint from unauthorized access

  # OPTIONAL: allows you to access the frontend on port 99
  loket:
    ports: 
      - "99:80"

  # OPTIONAL: allows you to inspect healing/dump jobs on port 85
  dashboard:
    ports: 
      - "85:80"
```

4. `docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.override.yml up -d`
5. Create a resource in the frontend that you want to publish. In our case a new subsidy submission. As soon as you do this, deltas get triggered and a new delta.json file gets created in `data/files/deltas/subsidies` that is timestampt. This file will later be used by the producer to know which new resources it should consume. 

6. You can also verify the publication database to know if your resource is being published. 
!important: publication-triplestore != database. They might be running on different ports!

Check for data in publication triplestore. Endpoint for loket is http://localhost:8891/sparql (instead of 8890)
```sparql
SELECT (COUNT(*) AS ?tripleCount)
WHERE {
  GRAPH ?g {
    ?subject ?predicate ?object
  }
}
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
      BATCH_SIZE: "500"
      DCR_SYNC_BASE_URL: 'http://producer-identifier/'
      DCR_DISABLE_INITIAL_SYNC: "true" # We dont want to ingest all data from the start. Just future data. 
      DCR_WAIT_FOR_INITIAL_SYNC: "false" # by default, the service will not start ingesting until the initial sync is done. We dont want to wait.
      DCR_SECRET_KEY: "subsidy-key" # This has to match the one one the producer side!!
      DCR_SYNC_LOGIN_ENDPOINT: "http://producer-identifier/sync/subsidies/login" # login endpoint. Check the dispatcher of loket
      DCR_START_FROM_DELTA_TIMESTAMP: "2023-01-01" # set to todays date
    networks:
      - default
      - deltas-sync

networks:
  deltas-sync:
    external:
      name: deltas-sync

```
3. `docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.override.yml up -d`
4. The best way to know if this are working is by checking the delta-consumer logs `docker-compose logs --tail=500 -f subsidies-consumer`
   Its important to look through them thoroughly. Normally if there are delta-files on the producer side:
   example: `delta-2023-01-01T12:21:01.404Z-0.json`
   and you have set the timestamp to to today: `DCR_START_FROM_DELTA_TIMESTAMP: "2023-01-01"`. It should pick those up and start ingesting data from that day and onward (future data too). 

By default the delta-consumer syncs every minute but you can change that by changing the following env
`DCR_CRON_PATTERN_DELTA_SYNC (default: 0 * * * * *)`

5. Verify the data has been consumed. Either through the frontend or sparql query.

If you find any issues in this guide, please feel free to either update it or open an issue.
