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

CREATE TABLE ezcook17.user (
    id int,
    lastname text,
    firstname text,
    username text,
    password text,
    admin boolean,
    favorite set<uuid>,
    ingredients map<text, float>,
    PRIMARY KEY(id, username));

CREATE TABLE ezcook17.recipe (
    id int,
    pk int,
    title text,
    content text,
    owner text,
    ingredients map<uuid, float>,
    post_time timestamp,
    PRIMARY KEY (id, pk)
)WITH CLUSTERING ORDER BY (pk DESC);

CREATE TABLE ezcook17.ingredient (
    id uuid PRIMARY KEY,
    name text,
    category text,
    for list<uuid>);

```
