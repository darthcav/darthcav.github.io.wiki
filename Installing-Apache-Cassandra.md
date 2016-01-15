## Dependencies

+ Add Cassandra repository to `/etc/apt/sources.list`
<pre>
# Apache Cassandra
deb http://www.apache.org/dist/cassandra/debian 32x main
deb-src http://www.apache.org/dist/cassandra/debian 32x main
</pre>
+ Add keys to the repository and update registry (as root):
```bash
$ gpg --keyserver pgp.mit.edu --recv-keys 749D6EEC0353B12C
$ gpg --export --armor 749D6EEC0353B12C | apt-key add -
$ apt-get update
$ apt-get upgrade
```
+ Install Cassandra:
```bash
$ apt-get install cassandra
```
+ Start the service, if it is not running:
```bash
$ service cassandra start
```
+ To enable remote access, edit the file `/etc/cassandra/` and modify the
  variable:
<pre>
rpc_address: localhost
</pre>
setting it to the IP address of the server or to 0.0.0.0, to listen to all interfaces.

### Tuning-up Cassandra

+ [Cassandra Documentation](http://www.datastax.com/documentation/cassandra/2.0/)
+ [Cassandra Performance Tuning and Monitoring](http://jonathanhui.com/cassandra-performance-tuning-and-monitoring)
