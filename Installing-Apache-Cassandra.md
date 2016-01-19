## Introduction

This document shows a short introduction on how to install Apache Cassandra into a Debian system. These instructions refer to **version 3.2** of [Apache Cassandra](http://cassandra.apache.org/). Other versions may differ from this one.

## Dependencies

+ Add Cassandra repository to `/etc/apt/sources.list`:

    ```bash
    # Apache Cassandra
    deb http://www.apache.org/dist/cassandra/debian 32x main
    deb-src http://www.apache.org/dist/cassandra/debian 32x main
    ```

+ Add the corresponding sign keys to the APT repository and update registry (as **root**):

    ```console
    # gpg --keyserver pgp.mit.edu --recv-keys 749D6EEC0353B12C
    # gpg --export --armor 749D6EEC0353B12C | apt-key add -
    # aptitude update
    # aptitude upgrade
    ```

+ Install Cassandra as **root**:

    ```console
    # aptitude install cassandra
    ```

+ Start the service, if it is not running:

    ```console
    $ service cassandra start
    ```

With the instructions above, you enable only access to the database
from the `localhost`. To enable remote access, edit the file
`/etc/cassandra/cassandra.yaml` and change the variables `rpc_address`
and `broadcast_rpc_address` to the values:

```bash
rpc_address: 0.0.0.0
broadcast_rpc_address: 192.168.1.120
```

where `broadcast_rpc_address` is the IP address of the Cassandra server.

## Tuning-up your Cassandra server

In the following URLs you can find additional information on how to
tune up your server:

+ [Apache Cassandra™ 3.0.1](http://docs.datastax.com/en/cassandra/3.0/cassandra/cassandraAbout.html)
