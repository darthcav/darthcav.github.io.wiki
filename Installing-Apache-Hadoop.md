deb http://bigtop-repos.s3.amazonaws.com/releases/1.0.0/debian/8/x86_64	bigtop contrib

# wget -O /etc/apt/sources.list.d/bigtop.list http://www.apache.org/dist/bigtop/stable/repos/debian8/bigtop.list

# wget -O- http://www.apache.org/dist/bigtop/stable/repos/GPG-KEY-bigtop | apt-key add -

# apt-cache search hadoop

```console
apt-get install hadoop hadoop-client hadoop-conf-pseudo hadoop-doc hadoop-hdfs\* hadoop-mapred\*
```

```console
sudo su hdfs -c "hadoop namenode -format"
```
for i in hadoop-hdfs-namenode hadoop-hdfs-datanode ; do sudo service $i start ; done

 Create a sub-directory structure in HDFS:

        sudo /usr/lib/hadoop/libexec/init-hdfs.sh

    Format the NameNode:

        sudo /etc/init.d/hadoop-hdfs-namenode init

    Start the Hadoop services for your pseudodistributed cluster:

        for i in hadoop-hdfs-namenode hadoop-hdfs-datanode ; \    do sudo service $i start ; done

    Create a sub-directory structure in HDFS:

        sudo /usr/lib/hadoop/libexec/init-hdfs.sh

Start the YARN daemons:

````bash
# service hadoop-yarn-resourcemanager start
# service hadoop-yarn-nodemanager start
```
Examples:

```console
# hadoop fs -ls -R /
# sudo -u hdfs hadoop jar /usr/lib/hadoop-mapreduce/hadoop-mapreduce-examples.jar pi 10 1000
```


***


```console
# sudo rm -rf /var/log/*hadoop*/*
```
```console
http://spark:8088/cluster
http://spark:8080/
```


```console
sudo usermod -a -G hadoop webcc
sudo usermod -a -G supergroup webcc
sudo -u hdfs hadoop fs -mkdir -p /user/webcc
sudo -u hdfs hadoop fs -chown -R webcc:hadoop /user/webcc
hadoop fs -ls -R /user/webcc/data
```