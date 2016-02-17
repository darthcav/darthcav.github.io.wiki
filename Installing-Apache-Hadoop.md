deb http://bigtop-repos.s3.amazonaws.com/releases/1.0.0/debian/8/x86_64	bigtop contrib

# wget -O /etc/apt/sources.list.d/bigtop.list http://www.apache.org/dist/bigtop/stable/repos/debian8/bigtop.list

# wget -O- http://www.apache.org/dist/bigtop/stable/repos/GPG-KEY-bigtop | apt-key add -

# apt-cache search hadoop

```bash
apt-get install hadoop hadoop-doc hadoop-c\* hadoop-hdfs\* hadoop-yarn\*
```

# apt-get install hadoop\* flume-* mahout\* oozie\* (NO!)

$ sudo /etc/init.d/hadoop-hdfs-namenode init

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

```bash
# hadoop fs -ls -R /
# sudo -u hdfs hadoop jar /usr/lib/hadoop-mapreduce/hadoop-mapreduce-examples.jar pi 10 1000
```


***

NO for i in hadoop-hdfs-datanode hadoop-hdfs-jornalnode hadoop-hdfs-namenode hadoop-hdfs-secondarynamenode hadoop-hdfs-zkfc ; do sudo service $i start ; done

NO for x in `cd /etc/init.d ; ls hadoop-*` ; do sudo service $x stop ; done

sudo rm -rf /var/log/*hadoop*/*

```

```