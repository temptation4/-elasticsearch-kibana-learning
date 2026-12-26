# Elasticsearch & Kibana Hands-on Learning

A local Elasticsearch and Kibana environment running with Docker Compose
on macOS (Apple Silicon). This repository documents the setup and
practical exercises completed so far.

## Project goals

-   Run Elasticsearch and Kibana locally using Docker Compose.
-   Explore Elasticsearch through Kibana Dev Tools.
-   Learn indexes, documents, mappings, and basic REST APIs.
-   Build toward searching application data and, later, integrating
    Spring Boot logs.

## Architecture

``` text
                http://localhost:5601
                         |
                    Kibana 8.17.5
                         |
              Docker Compose network
                         |
                Elasticsearch 8.17.5
                http://localhost:9200
                         |
                  Persistent volume
                      es_data
```

-   **Elasticsearch** stores, indexes, and searches JSON documents.
-   **Kibana** provides a web UI for exploring and visualizing
    Elasticsearch data.
-   **Dev Tools Console** (inside Kibana) sends Elasticsearch REST API
    requests.

## Prerequisites

-   Docker Desktop installed and running.
-   Docker Compose v2.
-   A terminal on macOS.

Check the installation:

``` bash
docker --version
docker compose version
docker info
```

`docker info` should display Server information. If it says it cannot
connect to the Docker daemon, start Docker Desktop and try again.

## Start the stack

Create a project directory and enter it:

``` bash
mkdir -p ~/elk-stack
cd ~/elk-stack
```

Create `docker-compose.yml` with the following configuration:

``` yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.17.5
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms1g -Xmx1g
    ports:
      - "9200:9200"
    volumes:
      - es_data:/usr/share/elasticsearch/data
    networks:
      - elk

  kibana:
    image: docker.elastic.co/kibana/kibana:8.17.5
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    networks:
      - elk

volumes:
  es_data:

networks:
  elk:
    driver: bridge
```

Validate and start:

``` bash
docker compose config
docker compose up -d
```

Check container status:

``` bash
docker compose ps
```

Both services should be running, with these host port mappings:

-   Elasticsearch: `localhost:9200`
-   Kibana: `localhost:5601`

Check Elasticsearch:

``` bash
curl http://localhost:9200
```

Open Kibana in a browser:

``` text
http://localhost:5601
```

Choose **Explore on my own**, then open **Dev Tools**.

> **Local-learning security note:** This Compose configuration disables
> Elasticsearch security to keep the local exercise simple. Do not
> expose this setup to the internet or use it as-is in production.
> Production deployments should enable authentication, TLS, appropriate
> network controls, and secure secret management.

## Concepts covered

### Elasticsearch and Kibana

  Component       Responsibility
  --------------- -----------------------------------------------------
  Elasticsearch   Search and analytics engine; stores JSON documents
  Kibana          UI for exploring and visualizing Elasticsearch data
  Dev Tools       Console for sending REST requests to Elasticsearch

### Index, document, and field

-   **Index:** A logical collection of related documents.
-   **Document:** A JSON record stored in an index.
-   **Field:** A property inside a document.

A useful starting comparison is that an Elasticsearch index is similar
to a relational database table, and a document is similar to a row. They
are not identical internally.

### Index created

``` http
PUT /employees
```

### Employee document inserted

``` http
POST /employees/_doc/1
{
  "name": "Rahul",
  "department": "IT",
  "salary": 75000,
  "experience": 5,
  "city": "Noida"
}
```

Retrieve by document ID:

``` http
GET /employees/_doc/1
```

Search documents in the index:

``` http
GET /employees/_search
```

### Mapping

Mapping defines the field types in an index. The `employees_v2` index
was created with explicit mappings:

``` http
PUT /employees_v2
{
  "mappings": {
    "properties": {
      "name": {
        "type": "text"
      },
      "department": {
        "type": "keyword"
      },
      "salary": {
        "type": "integer"
      },
      "experience": {
        "type": "integer"
      },
      "joining_date": {
        "type": "date"
      }
    }
  }
}
```

Verify the mapping:

``` http
GET /employees_v2/_mapping
```

Insert a document:

``` http
POST /employees_v2/_doc/1
{
  "name": "Rahul Sharma",
  "department": "IT",
  "salary": 85000,
  "experience": 7,
  "joining_date": "2022-05-10"
}
```

### Common field types

  Type        Typical use
  ----------- -------------------------------------------
  `text`      Analyzed full-text search
  `keyword`   Exact values, filtering, and aggregations
  `integer`   Whole-number values
  `date`      Dates and timestamps
  `boolean`   `true` / `false`

Elasticsearch also supports dynamic mapping, where it infers field types
when documents are indexed into an index without an explicit mapping for
those fields.

### Cluster health

Check cluster health in Dev Tools:

``` http
GET /_cluster/health
```

The cluster used in this exercise reported `green`, with one node. A
green status means all primary and replica shards are allocated. Cluster
health can change as indexes and shard settings change.

## Useful Docker commands

``` bash
# Start services
docker compose up -d

# View service status
docker compose ps

# Follow Elasticsearch logs
docker compose logs -f elasticsearch

# Follow Kibana logs
docker compose logs -f kibana

# Stop and remove containers and the Compose network
docker compose down

# Stop containers and also delete the named data volume (destructive)
docker compose down -v
```

The named volume `es_data` preserves Elasticsearch data when containers
are removed with `docker compose down`. **Do not run
`docker compose down -v` unless you intend to delete that stored data.**

## Next learning steps

-   Insert more documents and search them.
-   Learn `match`, `term`, `range`, and `bool` queries.
-   Learn sorting, pagination, and aggregations.
-   Understand primary shards and replica shards.
-   Integrate a Spring Boot application and explore application-log
    ingestion.
-   Learn production security, monitoring, backups, and deployment
    practices.

## Repository contents

A simple starting layout:

``` text
elk-stack/
├── docker-compose.yml
└── README.md
```

# -elasticsearch-kibana-learning
