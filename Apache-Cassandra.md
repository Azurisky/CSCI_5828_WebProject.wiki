# Cassandra

### Installation

MAC OS

```
$ brew install cassandra
```
Files location: /usr/local/Cellar/cassandra


### Start the Server

```
$ <cassandra folder>/bin/cassandra
```

### Stop the Server

```
$ ps -ax | grep cassandra
$ kill <pid>
```

### Show Cassandra status
```
$ <cassandra folder>/bin/nodetool status
```


### CQL

//update later

ref: https://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlReferenceTOC.html


### EzCOOK17 data modules

```sql
CREATE KEYSPACE EZCOOK17 with REPLICATION={'class': 'SimpleStrategy', 'replication_factor': 1};

CREATE TABLE ezcook17.user_model (
    id uuid PRIMARY KEY,
    admin boolean,
    favorite set<uuid>,
    firstname text,
    lastname text,
    password text,
    stock map<text, float>,
    username text
)

CREATE TABLE ezcook17.recipe_model (
    id uuid PRIMARY KEY,
    content text,
    ingredients map<text, float>,
    owner text,
    post_time timestamp,
    title text
) 

CREATE TABLE ezcook17.ingredient_model (
    id uuid,
    name text,
    category text,
    usedby list<uuid>,
    PRIMARY KEY (id, name)
)
```
